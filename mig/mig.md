# NVIDIA GPU Operator and MIG

This document walks through deploying a **NVIDIA GPU Operator with MIG (Multi-Instance GPU)** on a **DOKS** cluster, then running four independent Qwen3-8B vLLM inference services — two per H100 GPU — across two GPU nodes.

It covers: creating the cluster, disabling DOKS's built-in device plugin, installing the GPU Operator via Helm, configuring MIG to split each H100 into two `3g.40gb` instances, verifying GPU isolation at the hardware level, and deploying a 4-replica StatefulSet of Qwen3-8B with vLLM where each pod is assigned to an independent MIG instance. An overview of MIG — its architecture, trade-offs vs multi-process sharing, supported hardware, and when to use it — is included for context.


## MIG Overview

### What is MIG?

NVIDIA Multi-Instance GPU (MIG) is a hardware-level GPU partitioning technology that splits a single GPU into multiple independent instances, each with its own guaranteed memory, compute units (SMs), and dedicated engines. Each MIG instance behaves like a standalone GPU from the perspective of the workload: it has its own device node, its own CUDA context, and its own memory space. MIG is the only mechanism that provides **true isolation** on a single GPU — not just memory limits, but hard hardware boundaries.

### Technical Architecture

MIG partitions the GPU in two tiers:

```
Physical GPU (H100: 80GB, 132 SMs, 7 CE, 3 DEC)
  ├── GPU Instance (GI) — Tier 1 partition
  │     ├── Guaranteed memory slice (e.g., 40 GB)
  │     ├── Dedicated SMs (e.g., 60)
  │     ├── Copy Engines (CE), Decoders, JPEG engines
  │     └── Compute Instance (CI) — Tier 2 partition (optional)
  │           └── Further splits SMs within a GI
  └── GPU Instance 2
        └── ... (same structure)
```

- **GPU Instance (GI)** is the primary partition. Each GI gets a fixed amount of memory, SMs, and dedicated hardware engines. GIs are completely isolated: a crash in one GI never affects another.
- **Compute Instance (CI)** is an optional secondary partition within a GI, splitting only SMs. Most deployment scenarios do not use CIs — one GI with one default CI is sufficient.

For the `3g.40gb` profile on H100:

```
H100 (80GB, 132 SMs)
  ├── GI 0: 40GB memory, 60 SMs, 3 CE, 3 DEC, 3 JPEG
  └── GI 1: 40GB memory, 60 SMs, 3 CE, 3 DEC, 3 JPEG
```

### MIG vs Multi-Process on a Single GPU

| Dimension | MIG (hardware partition) | Multi-process / MPS (software sharing) |
|---|---|---|
| **Memory** | Hard-isolated; each GI gets a fixed slice that cannot be exceeded | Soft-limited; processes share full memory, can OOM and evict others |
| **Compute (SMs)** | Dedicated; each GI runs at full allocated SM count regardless of other GIs | Time-shared; all processes compete for all SMs; one busy process starves others |
| **Fault isolation** | Full — crash in one GI does not affect others | None — one OOM or bad kernel can impact all processes on the GPU |
| **Scheduling** | Each MIG instance appears as an independent `nvidia.com/gpu=1` to K8s | K8s sees one GPU; multi-pod scheduling requires MPS/mGPU plugins |
| **NVLink / P2P** | Not available between MIG instances | Available between processes on the same GPU |
| **Overhead** | Some SM and memory capacity reserved for partitioning (e.g., 132 → 60+60 = 120 used) | Near-zero overhead; full 132 SMs are available to all processes |
| **Use case** | Multi-tenant, SLA-bound services, isolated workloads | Single-tenant, batch jobs, training with NVLink, maximizing utilization |

### Supported GPUs and Driver Versions

| GPU | MIG Support | Notes |
|---|---|---|
| **A100 / A800** (SXM only) | Yes | Up to 7 instances; PCIe variants **do not** support MIG |
| **H100 / H800** (SXM only) | Yes | Up to 14 instances; PCIe variants **do not** support MIG |
| L40S | Yes | Limited profiles (up to 7 instances) |
| A100 / H100 (PCIe) | **No** | Hardware limitation; PCIe variants lack MIG circuitry |
| A10 / L4 / T4 / RTX 4090 | **No** | Consumer and entry-level GPUs do not support MIG |

Minimum driver version: **≥ 535** (recommended **≥ 550** for stability). The GPU must also run in a host environment that supports PCIe SR-IOV or native MIG — most Linux cloud and bare-metal setups do.

### User Perspectives

**From the workload author:** No changes are required. Your application sees `CUDA_VISIBLE_DEVICES=0`, one GPU, and its own memory. A vLLM, PyTorch, or TensorFlow workload runs identically on a MIG instance as on a full GPU — it just has less memory and fewer SMs.

**From the Kubernetes scheduler:** Each MIG instance is registered as an independent `nvidia.com/gpu` resource. The scheduler does not know — or care — that two "GPUs" share a physical card. It schedules pods based on the allocatable resource count (e.g., `nvidia.com/gpu: 2` per node with `3g.40gb`).

**From the cluster operator:** You configure MIG once via a node label (`nvidia.com/mig.config=all-3g.40gb`), and the MIG Manager handles the rest: GPU reboot, instance creation, CDI spec generation, device plugin registration, and node label updates. Switching between MIG profiles requires a GPU reboot (~2-3 minutes per node).

**From the monitoring perspective:** Each MIG instance exposes its own metrics (memory usage, SM utilization, power) via DCGM, so you can monitor per-instance health independently. MIG instances appear as separate rows in `nvidia-smi`, making it easy to track which workload is using which slice.

### When to Use MIG

| Scenario | MIG? |
|---|---|
| Multiple independent inference services on one GPU | Yes — hard isolation, stable latency |
| Multi-tenant GPU sharing (different teams/customers) | Yes — fault and memory isolation |
| Multi-GPU Tensor Parallelism training | No — NVLink not available between MIG instances |
| Single large model that needs all 80GB | No — use `all-disabled` for full card |
| Development / CI / testing, maximize utilization | Yes — `1g.10gb` gives 7 instances from one card |
| Co-location of training + inference | Yes — different profiles per GPU on multi-GPU nodes |


## Create a DOKS Cluster

``` bash
$ doctl kubernetes cluster create rs-nyc2-operator \
  --region nyc2 \
  --version 1.36.3-do.0 \
  --node-pool "name=rs-cpu-pool;size=s-4vcpu-16gb-320gb-intel;count=1" \
  --node-pool "name=rs-h100-pool;size=gpu-h100x1-80gb;count=2" \
  --tag "rs-test"
```

### Cluster Check

``` bash
$ kubectl get nodes -o wide
NAME                  STATUS   ROLES    AGE   VERSION   INTERNAL-IP   EXTERNAL-IP      OS-IMAGE                       KERNEL-VERSION                CONTAINER-RUNTIME
rs-cpu-pool-3ymudh    Ready    <none>   32m   v1.36.3   10.100.0.4    107.170.31.78    Debian GNU/Linux 13 (trixie)   6.12.96+deb13-amd64 (amd64)   containerd://2.2.3
rs-h100-pool-3ym715   Ready    <none>   13m   v1.36.3   10.100.0.23   107.170.44.187   Debian GNU/Linux 13 (trixie)   6.12.96+deb13-amd64 (amd64)   containerd://2.2.3
rs-h100-pool-3ymudi   Ready    <none>   19m   v1.36.3   10.100.0.5    162.243.91.93    Debian GNU/Linux 13 (trixie)   6.12.96+deb13-amd64 (amd64)   containerd://2.2.3

$ kubectl get all -A
NAMESPACE     NAME                                           READY   STATUS    RESTARTS   AGE
kube-system   pod/cilium-7z7nk                               2/2     Running   0          20m
kube-system   pod/cilium-8zpmt                               2/2     Running   0          8m6s
kube-system   pod/cilium-md44v                               2/2     Running   0          114s
kube-system   pod/coredns-869c9f5ffb-96jw8                   1/1     Running   0          20m
kube-system   pod/coredns-869c9f5ffb-j9jv4                   1/1     Running   0          7m59s
kube-system   pod/csi-do-node-62dg8                          2/2     Running   0          19m
kube-system   pod/csi-do-node-cm59h                          2/2     Running   0          8m6s
kube-system   pod/csi-do-node-lktsl                          2/2     Running   0          114s
kube-system   pod/do-node-agent-bxq6c                        1/1     Running   0          19m
kube-system   pod/do-node-agent-nvidia-dcgm-exporter-h5zbs   3/3     Running   0          8m6s
kube-system   pod/do-node-agent-nvidia-dcgm-exporter-v5swc   3/3     Running   0          114s
kube-system   pod/doks-telemetry-config-reloader-7fk9m       1/1     Running   0          20m
kube-system   pod/doks-telemetry-config-reloader-fgdww       1/1     Running   0          8m6s
kube-system   pod/doks-telemetry-config-reloader-h6g74       1/1     Running   0          114s
kube-system   pod/hubble-relay-64b8659f77-5w7pc              1/1     Running   0          22m
kube-system   pod/hubble-ui-5bb8b9bd74-krs6d                 2/2     Running   0          22m
kube-system   pod/k8s-nvidia-device-plugin-jtxhx             1/1     Running   0          114s
kube-system   pod/k8s-nvidia-device-plugin-l6ggr             1/1     Running   0          8m6s
kube-system   pod/konnectivity-agent-7c7b7845d7-jp5vv        1/1     Running   0          22m
kube-system   pod/konnectivity-agent-7c7b7845d7-ks557        1/1     Running   0          22m

NAMESPACE     NAME                     TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)                  AGE
default       service/kubernetes       ClusterIP   10.100.64.1    <none>        443/TCP                  23m
kube-system   service/cilium-agent     ClusterIP   None           <none>        9964/TCP                 22m
kube-system   service/hubble-metrics   ClusterIP   None           <none>        9965/TCP                 22m
kube-system   service/hubble-peer      ClusterIP   10.100.78.61   <none>        443/TCP                  22m
kube-system   service/hubble-relay     ClusterIP   10.100.78.31   <none>        80/TCP                   22m
kube-system   service/hubble-ui        ClusterIP   10.100.74.0    <none>        80/TCP                   22m
kube-system   service/kube-dns         ClusterIP   10.100.64.10   <none>        53/UDP,53/TCP,9153/TCP   20m

NAMESPACE     NAME                                                       DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR                                                                                                  AGE
kube-system   daemonset.apps/cilium                                      3         3         3       3            3           kubernetes.io/os=linux                                                                                         22m
kube-system   daemonset.apps/csi-do-node                                 3         3         3       3            3           kubernetes.io/os=linux                                                                                         19m
kube-system   daemonset.apps/do-node-agent                               1         1         1       1            1           kubernetes.io/os=linux                                                                                         19m
kube-system   daemonset.apps/do-node-agent-amd-device-metrics-exporter   0         0         0       0            0           doks.digitalocean.com/gpu-brand=amd,kubernetes.io/os=linux                                                     19m
kube-system   daemonset.apps/do-node-agent-nvidia-dcgm-exporter          2         2         2       2            2           doks.digitalocean.com/gpu-brand=nvidia,doks.digitalocean.com/nvidia-dcgm-enabled=true,kubernetes.io/os=linux   19m
kube-system   daemonset.apps/doks-telemetry-config-reloader              3         3         3       3            3           kubernetes.io/os=linux                                                                                         22m
kube-system   daemonset.apps/k8s-nvidia-device-plugin                    2         2         2       2            2           doks.digitalocean.com/gpu-brand=nvidia,kubernetes.io/os=linux                                                  19m

NAMESPACE     NAME                                 READY   UP-TO-DATE   AVAILABLE   AGE
kube-system   deployment.apps/coredns              2/2     2            2           20m
kube-system   deployment.apps/hubble-relay         1/1     1            1           22m
kube-system   deployment.apps/hubble-ui            1/1     1            1           22m
kube-system   deployment.apps/konnectivity-agent   2/2     2            2           22m

NAMESPACE     NAME                                            DESIRED   CURRENT   READY   AGE
kube-system   replicaset.apps/coredns-869c9f5ffb              2         2         2       20m
kube-system   replicaset.apps/hubble-relay-64b8659f77         1         1         1       22m
kube-system   replicaset.apps/hubble-ui-5bb8b9bd74            1         1         1       22m
kube-system   replicaset.apps/konnectivity-agent-7c7b7845d7   2         2         2       22m
```

### OS Check

``` bash
root@rs-h100-pool-3ym715:~# uname -r
6.12.96+deb13-amd64

root@rs-h100-pool-3ym715:~# dkms status
mlnx-ofed-kernel/26.01.OFED.26.01.1.0.0.1, 6.12.96+deb13-amd64, x86_64: installed (Original modules exist)
nvidia/580.173.02, 6.12.96+deb13-amd64, x86_64: installed

root@rs-h100-pool-3ym715:~# nvidia-smi
Fri Sep 18 17:05:28 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 580.173.02             Driver Version: 580.173.02     CUDA Version: 13.0     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA H100 80GB HBM3          On  |   00000000:00:09.0 Off |                    0 |
| N/A   29C    P0             71W /  700W |       0MiB /  81559MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|  No running processes found                                                             |
+-----------------------------------------------------------------------------------------+
```

## Disable the k8s-nvidia-device-plugin

> **Note: there are two similarly named but distinct device plugins.**
>
> | | DOKS built-in plugin (disabled in this section) | GPU Operator plugin (enabled in the next section) |
> |---|---|---|
> | Name | `k8s-nvidia-device-plugin` | `nvidia-device-plugin-daemonset` |
> | Namespace | `kube-system` | `gpu-operator` |
> | Managed by | The DOKS platform | GPU Operator (installed via Helm) |
> | MIG support | Reports the whole GPU as a single resource; unaware of MIG slices | Reports each MIG instance as one `nvidia.com/gpu` |
>
> If both run at the same time, both register `nvidia.com/gpu` with the Kubelet and conflict. So the order is: **disable the DOKS built-in plugin first, then install the GPU Operator and enable its own plugin**. The `kubectl get all -A` output before and after below confirms this: `k8s-nvidia-device-plugin` disappears from `kube-system`.

``` bash
$ doctl kubernetes cluster update rs-nyc2-operator --enable-nvidia-gpu-device-plugin=false

$ kubectl get all -A
NAMESPACE     NAME                                           READY   STATUS    RESTARTS   AGE
kube-system   pod/cilium-7z7nk                               2/2     Running   0          26m
kube-system   pod/cilium-8zpmt                               2/2     Running   0          14m
kube-system   pod/cilium-md44v                               2/2     Running   0          7m59s
kube-system   pod/coredns-869c9f5ffb-96jw8                   1/1     Running   0          26m
kube-system   pod/coredns-869c9f5ffb-j9jv4                   1/1     Running   0          14m
kube-system   pod/csi-do-node-62dg8                          2/2     Running   0          25m
kube-system   pod/csi-do-node-cm59h                          2/2     Running   0          14m
kube-system   pod/csi-do-node-lktsl                          2/2     Running   0          7m59s
kube-system   pod/do-node-agent-bxq6c                        1/1     Running   0          25m
kube-system   pod/do-node-agent-nvidia-dcgm-exporter-h5zbs   3/3     Running   0          14m
kube-system   pod/do-node-agent-nvidia-dcgm-exporter-v5swc   3/3     Running   0          7m59s
kube-system   pod/doks-telemetry-config-reloader-7fk9m       1/1     Running   0          26m
kube-system   pod/doks-telemetry-config-reloader-fgdww       1/1     Running   0          14m
kube-system   pod/doks-telemetry-config-reloader-h6g74       1/1     Running   0          7m59s
kube-system   pod/hubble-relay-64b8659f77-5w7pc              1/1     Running   0          28m
kube-system   pod/hubble-ui-5bb8b9bd74-krs6d                 2/2     Running   0          28m
kube-system   pod/konnectivity-agent-7c7b7845d7-jp5vv        1/1     Running   0          28m
kube-system   pod/konnectivity-agent-7c7b7845d7-ks557        1/1     Running   0          28m

NAMESPACE     NAME                     TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)                  AGE
default       service/kubernetes       ClusterIP   10.100.64.1    <none>        443/TCP                  29m
kube-system   service/cilium-agent     ClusterIP   None           <none>        9964/TCP                 28m
kube-system   service/hubble-metrics   ClusterIP   None           <none>        9965/TCP                 28m
kube-system   service/hubble-peer      ClusterIP   10.100.78.61   <none>        443/TCP                  28m
kube-system   service/hubble-relay     ClusterIP   10.100.78.31   <none>        80/TCP                   28m
kube-system   service/hubble-ui        ClusterIP   10.100.74.0    <none>        80/TCP                   28m
kube-system   service/kube-dns         ClusterIP   10.100.64.10   <none>        53/UDP,53/TCP,9153/TCP   26m

NAMESPACE     NAME                                                       DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR                                                                                                  AGE
kube-system   daemonset.apps/cilium                                      3         3         3       3            3           kubernetes.io/os=linux                                                                                         28m
kube-system   daemonset.apps/csi-do-node                                 3         3         3       3            3           kubernetes.io/os=linux                                                                                         25m
kube-system   daemonset.apps/do-node-agent                               1         1         1       1            1           kubernetes.io/os=linux                                                                                         25m
kube-system   daemonset.apps/do-node-agent-amd-device-metrics-exporter   0         0         0       0            0           doks.digitalocean.com/gpu-brand=amd,kubernetes.io/os=linux                                                     25m
kube-system   daemonset.apps/do-node-agent-nvidia-dcgm-exporter          2         2         2       2            2           doks.digitalocean.com/gpu-brand=nvidia,doks.digitalocean.com/nvidia-dcgm-enabled=true,kubernetes.io/os=linux   25m
kube-system   daemonset.apps/doks-telemetry-config-reloader              3         3         3       3            3           kubernetes.io/os=linux                                                                                         28m

NAMESPACE     NAME                                 READY   UP-TO-DATE   AVAILABLE   AGE
kube-system   deployment.apps/coredns              2/2     2            2           26m
kube-system   deployment.apps/hubble-relay         1/1     1            1           28m
kube-system   deployment.apps/hubble-ui            1/1     1            1           28m
kube-system   deployment.apps/konnectivity-agent   2/2     2            2           28m

NAMESPACE     NAME                                            DESIRED   CURRENT   READY   AGE
kube-system   replicaset.apps/coredns-869c9f5ffb              2         2         2       26m
kube-system   replicaset.apps/hubble-relay-64b8659f77         1         1         1       28m
kube-system   replicaset.apps/hubble-ui-5bb8b9bd74            1         1         1       28m
```

## Install the GPU Operator with the MIG Manager

``` bash
# Add the NVIDIA Helm chart repository.
$ helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
$ helm repo list

# Pull the latest chart index.
$ helm repo update

# helm show values nvidia/gpu-operator > values.yaml
# helm show all nvidia/gpu-operator
# helm pull nvidia/gpu-operator --untar

$ kubectl create namespace gpu-operator

$ helm install gpu-operator nvidia/gpu-operator \
  -n gpu-operator \
  --set driver.enabled=false \
  --set toolkit.enabled=false \
  --set devicePlugin.enabled=true \
  --set migManager.enabled=true \
  --set migManager.mig.enabled=true \
  --set migManager.mig.strategy=single \
  --set gfd.enabled=true \
  --set nfd.enabled=true \
  --set dcgmExporter.enabled=true \
  --set 'daemonsets.tolerations[0].operator=Exists'

NAME: gpu-operator
LAST DEPLOYED: Fri Sep 18 14:31:13 2026
NAMESPACE: gpu-operator
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

### Parameter Reference

| Parameter | Description |
|---|---|
| `driver.enabled=false` | Skip driver installation — DOKS already has `nvidia/580.173.02` installed on the host (via DKMS); no need for the Operator to manage it |
| `toolkit.enabled=false` | Skip Container Toolkit installation — DOKS already configures containerd with NVIDIA runtime support |
| `devicePlugin.enabled=true` | **NVIDIA Device Plugin**: registers `nvidia.com/gpu` as a schedulable K8s resource, enabling pods to request GPUs |
| `migManager.enabled=true` | **MIG Manager**: manages Multi-Instance GPU, partitioning H100 into independent MIG instances |
| `migManager.mig.enabled=true` | Enable MIG mode |
| `migManager.mig.strategy=single` | Apply a uniform MIG configuration across all GPUs (e.g., 7x `1g.5gb` each), rather than per-card profiles |
| `gfd.enabled=true` | **GPU Feature Discovery**: detects GPU capabilities (MIG support, slice profiles) and writes topology data for the scheduler |
| `nfd.enabled=true` | **Node Feature Discovery**: detects hardware attributes and auto-labels nodes (e.g., `nvidia.com/gpu.product=NVIDIA-H100-80GB-HBM3`) |
| `dcgmExporter.enabled=true` | **DCGM Exporter**: exposes GPU metrics (temperature, power, memory, SM utilization) in Prometheus format on `:9400` |
| `daemonsets.tolerations[0].operator=Exists` | All DaemonSets tolerate every taint, ensuring they schedule onto GPU-tainted nodes |

### Deployed Components

| Component | Role |
|---|---|
| **Device Plugin** | Exposes GPU resources to the K8s scheduler (this is the GPU Operator's `nvidia-device-plugin-daemonset`, not the DOKS built-in `k8s-nvidia-device-plugin` disabled earlier) |
| **MIG Manager** | Partitions H100 into independent MIG instances |
| **GFD** | Discovers GPU capabilities and writes topology info |
| **NFD** | Labels nodes with GPU-related attributes |
| **DCGM Exporter** | Exposes GPU metrics to Prometheus |

> **Design**: DOKS manages the driver and container runtime; GPU Operator manages device discovery, MIG partitioning, and monitoring — no overlap.

### Post-Installation Verification

```bash
$ kubectl get all -n gpu-operator
```

After a successful installation, the following components are deployed in the `gpu-operator` namespace:

| Pod | Deployment | Replicas | Role |
|---|---|---|---|
| `gpu-operator` | Deployment (1) | 1 | Main controller; orchestrates the GPU stack lifecycle via CRDs |
| `gpu-operator-node-feature-discovery-master` | Deployment (1) | 1 | NFD master; collects node features from workers and generates consolidated label rules |
| `gpu-operator-node-feature-discovery-gc` | Deployment (1) | 1 | NFD garbage collector; removes stale labels from nodes that have left the cluster |
| `gpu-operator-node-feature-discovery-worker` | DaemonSet (3) | 1 per node | NFD worker; detects CPU/GPU/network hardware attributes on each node and reports to the master |
| `nvidia-device-plugin-daemonset` | DaemonSet (2) | 1 per GPU node | Registers `nvidia.com/gpu` as a schedulable resource with Kubelet |
| `nvidia-device-plugin-mps-control-daemon` | DaemonSet (0) | 0 | MPS (Multi-Process Service) controller; no qualifying nodes yet (requires `nvidia.com/mps.capable=true`) |
| `nvidia-mig-manager` | DaemonSet (2) | 1 per GPU node | Partitions H100 into MIG instances per the configured strategy; reboots the GPU to apply the config |
| `gpu-feature-discovery` | DaemonSet (2) | 1 per GPU node | Detects GPU capabilities (MIG profiles, memory, SM count) and writes topology files for the scheduler |
| `nvidia-dcgm-exporter` | DaemonSet (2) | 1 per GPU node | Collects GPU metrics via the DCGM hostengine; exposes Prometheus metrics on `:9400` |
| `nvidia-operator-validator` | DaemonSet (2) | 1 per GPU node | Continuously validates that GPU components (driver, device plugin, GFD) are healthy; restarts them on failure |
| `nvidia-cuda-validator` | Job (Completed) | — | One-time validation; runs a CUDA sample on each GPU node to confirm GPU availability, then exits |

**Key Services:**

| Service | Port | Role |
|---|---|---|
| `gpu-operator` | `8080` | Operator controller metrics endpoint |
| `nvidia-dcgm-exporter` | `9400` | Prometheus scrape endpoint for GPU metrics |

``` bash
$ kubectl get all  -n gpu-operator
NAME                                                              READY   STATUS      RESTARTS   AGE
pod/gpu-feature-discovery-4kcv7                                   1/1     Running     0          2m3s
pod/gpu-feature-discovery-hsz9k                                   1/1     Running     0          2m3s
pod/gpu-operator-6cd4764cbf-h6dck                                 1/1     Running     0          2m19s
pod/gpu-operator-node-feature-discovery-gc-7d4b864d68-rxlml       1/1     Running     0          2m19s
pod/gpu-operator-node-feature-discovery-master-8649684bd6-84h8d   1/1     Running     0          2m19s
pod/gpu-operator-node-feature-discovery-worker-6qkqx              1/1     Running     0          2m19s
pod/gpu-operator-node-feature-discovery-worker-8bpk9              1/1     Running     0          2m19s
pod/gpu-operator-node-feature-discovery-worker-lhvlp              1/1     Running     0          2m19s
pod/nvidia-cuda-validator-kp48x                                   0/1     Completed   0          115s
pod/nvidia-cuda-validator-sl7jb                                   0/1     Completed   0          115s
pod/nvidia-dcgm-exporter-fmqhk                                    1/1     Running     0          2m3s
pod/nvidia-dcgm-exporter-vs4k7                                    1/1     Running     0          2m3s
pod/nvidia-device-plugin-daemonset-8ldlk                          1/1     Running     0          2m4s
pod/nvidia-device-plugin-daemonset-x6rl6                          1/1     Running     0          2m4s
pod/nvidia-mig-manager-pqwbd                                      1/1     Running     0          107s
pod/nvidia-mig-manager-rkjbv                                      1/1     Running     0          108s
pod/nvidia-operator-validator-jtpwd                               1/1     Running     0          2m4s
pod/nvidia-operator-validator-v6xch                               1/1     Running     0          2m4s

NAME                           TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/gpu-operator           ClusterIP   10.100.79.191   <none>        8080/TCP   2m6s
service/nvidia-dcgm-exporter   ClusterIP   10.100.93.80    <none>        9400/TCP   2m4s

NAME                                                        DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR                                                          AGE
daemonset.apps/gpu-feature-discovery                        2         2         2       2            2           nvidia.com/gpu.deploy.gpu-feature-discovery=true                       2m4s
daemonset.apps/gpu-operator-node-feature-discovery-worker   3         3         3       3            3           <none>                                                                 2m20s
daemonset.apps/nvidia-dcgm-exporter                         2         2         2       2            2           nvidia.com/gpu.deploy.dcgm-exporter=true                               2m4s
daemonset.apps/nvidia-device-plugin-daemonset               2         2         2       2            2           nvidia.com/gpu.deploy.device-plugin=true                               2m5s
daemonset.apps/nvidia-device-plugin-mps-control-daemon      0         0         0       0            0           nvidia.com/gpu.deploy.device-plugin=true,nvidia.com/mps.capable=true   2m5s
daemonset.apps/nvidia-mig-manager                           2         2         2       2            2           nvidia.com/gpu.deploy.mig-manager=true                                 2m3s
daemonset.apps/nvidia-operator-validator                    2         2         2       2            2           nvidia.com/gpu.deploy.operator-validator=true                          2m5s

NAME                                                         READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/gpu-operator                                 1/1     1            1           2m20s
deployment.apps/gpu-operator-node-feature-discovery-gc       1/1     1            1           2m20s
deployment.apps/gpu-operator-node-feature-discovery-master   1/1     1            1           2m20s

NAME                                                                    DESIRED   CURRENT   READY   AGE
replicaset.apps/gpu-operator-6cd4764cbf                                 1         1         1       2m20s
replicaset.apps/gpu-operator-node-feature-discovery-gc-7d4b864d68       1         1         1       2m20s
replicaset.apps/gpu-operator-node-feature-discovery-master-8649684bd6   1         1         1       2m20s
```

## How It Works

The components above form four cooperating subsystems: **control**, **discovery & labeling**, **partition management**, and **resource exposure**. Together they turn each node's H100 GPU into schedulable MIG instances that Kubernetes can place workloads onto.

### 1. Control plane: gpu-operator

The **gpu-operator** Deployment (single pod) is the orchestrator. It reads the Helm values you passed (`--set devicePlugin.enabled=true`, `--set migManager.enabled=true`, …) and creates the corresponding DaemonSets, Deployments, and CRDs. It manages their lifecycles: rolling updates, restarts on failure, and health monitoring. You declare the desired state; the operator enforces it.

### 2. Discovery & labeling: NFD (Node Feature Discovery)

```
gpu-operator-node-feature-discovery-master   (Deployment, 1)  ← collects rules
gpu-operator-node-feature-discovery-gc       (Deployment, 1)  ← removes stale labels
gpu-operator-node-feature-discovery-worker   (DaemonSet, 3)   ← probes hardware per node
```

**Flow:**

1. **Worker** (one per node) scans CPU flags (AVX512, AESNI, …), PCI devices (`10de` = NVIDIA), kernel config, and OS release.
2. Results are reported to the **Master** (single Deployment).
3. Master applies label rules and writes node labels such as `nvidia.com/gpu.product=NVIDIA-H100-80GB-HBM3`, `nvidia.com/mig.capable=true`, and `nvidia.com/gpu.deploy.*=true` via the K8s API.
4. **GC** removes labels when a node leaves the cluster.

These labels are the **scheduling foundation** for everything downstream: MIG Manager's DaemonSet targets only nodes labeled `nvidia.com/gpu.deploy.mig-manager=true`, Device Plugin does the same, and so on.

### 3. Partition management: MIG Manager + GFD

```
nvidia-mig-manager                 (DaemonSet, 2)   ← creates MIG instances
gpu-feature-discovery              (DaemonSet, 2)   ← describes post-partition capabilities
```

**MIG Manager workflow:**

1. Watches the node label `nvidia.com/mig.config`. When you run `kubectl label node … nvidia.com/mig.config=all-3g.40gb`, it detects the change.
2. As a **privileged** container with host-root mount (`/` → `/host`), it calls `nvidia-smi` and the MIG management API to: switch the GPU to MIG mode, create 2 GPU Instances (`3g.40gb` × 2, each with 40 GB + 60 SM + 3 CE + 3 DEC + 3 JPEG), and generate CDI (Container Device Interface) specs into `/var/run/cdi`.
3. Reboots the GPU (~2–3 minutes). On success, updates `nvidia.com/mig.config.state=success`.

**GFD (GPU Feature Discovery) workflow:**

1. Reads the CDI specs created by MIG Manager and probes each MIG instance.
2. Writes capability labels — `nvidia.com/gpu.count=2`, `nvidia.com/gpu.memory=40448`, `nvidia.com/gpu.multiprocessors=60`, `nvidia.com/gpu.product=NVIDIA-H100-80GB-HBM3-MIG-3g.40gb` — and topology files for the scheduler.

**Relationship:** MIG Manager **partitions** the GPU; GFD **describes** the partitioned state.

**How the MIG Manager Pod Accesses the GPU:** it runs with `privileged: true` and mounts the host root filesystem (`/` → `/host`), giving it direct access to device nodes (`/dev/nvidia*`), `nvidia-smi`, driver binaries, and the CDI spec directory (`/var/run/cdi`). That's why `kubectl exec` into the pod can reconfigure the GPU at the hardware level, and why MIG changes require a GPU reboot.

### 4. Resource exposure: Device Plugin

```
nvidia-device-plugin-daemonset       (DaemonSet, 2)   ← registers GPU resources with Kubelet
nvidia-device-plugin-mps-control     (DaemonSet, 0)   ← MPS controller (no qualifying nodes)
```

**Flow:**

1. Reads GFD topology files and `/var/run/cdi` device specs.
2. Calls the **Kubelet Device Plugin API** to register each MIG instance as `nvidia.com/gpu: 1`. A node with 2 instances advertises `nvidia.com/gpu: 2`.
3. Kubelet reports `Allocatable: nvidia.com/gpu: 2` to the API Server.
4. Your qwen3-8b Pod requests `resources.limits.nvidia.com/gpu: 1`. The scheduler picks a node with `Allocatable ≥ 1`.
5. After placement, kubelet calls the plugin's `Allocate()` endpoint. The plugin returns the CDI device ID (e.g., `nvidia.com/mig-3g.40gb-gi=1`), and containerd mounts only that MIG device node into the container.
6. Inside the container, `nvidia-smi` shows only the assigned MIG instance — the sibling is invisible.

### Monitoring & validation

```
nvidia-dcgm-exporter               (DaemonSet, 2)   ← per-instance GPU metrics
nvidia-operator-validator          (DaemonSet, 2)   ← component health checks
nvidia-cuda-validator              (Job, Completed) ← one-time CUDA smoke test
```

- **DCGM Exporter** connects to the DCGM hostengine (`localhost:5555`), collects per-MIG-instance metrics (temperature, power, memory, SM utilization), and exposes them on `:9400` for Prometheus. (DOKS runs its own exporter on `:8772` — no conflict.)
- **Operator Validator** continuously checks that the driver is loaded, Device Plugin is registering, and GFD topology is current. Restarts unhealthy components.
- **CUDA Validator** runs once per node at install time, executes a CUDA sample (`deviceQuery`), confirms the GPU works from inside a container, then exits with `Completed`.

### End-to-end timeline

```
Helm install gpu-operator
        │
        ▼
┌───────────────────────────────────────────────────────┐
│ gpu-operator creates all component DaemonSets         │
└───────────────────────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────────────────────┐
│ NFD worker probes hardware                            │
│ └─→ Master writes labels (nvidia.com/gpu.product=H100)│
└───────────────────────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────────────────────┐
│ CUDA Validator runs on each GPU node (smoke test)     │
└───────────────────────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────────────────────┐
│ You run: kubectl label node … mig.config=all-3g.40gb  │
└───────────────────────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────────────────────┐
│ MIG Manager detects label change                      │
│ ├─ GPU reboot, create 2× MIG instances (3g.40gb)      │
│ └─ Write CDI specs to /var/run/cdi                    │
└───────────────────────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────────────────────┐
│ GFD reads CDI specs, probes MIG capabilities          │
│ └─→ Writes labels (gpu.count=2, gpu.memory=40448, …)  │
└───────────────────────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────────────────────┐
│ Device Plugin reads GFD output                        │
│ └─→ Registers nvidia.com/gpu: 2 with Kubelet          │
└───────────────────────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────────────────────┐
│ Your Pod (qwen3-8b) requests nvidia.com/gpu: 1       │
│ Scheduler → nodeA/GI-1, nodeA/GI-2, nodeB/GI-1, …    │
│ Each Pod sees only its own MIG instance               │
└───────────────────────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────────────────────┐
│ DCGM Exporter monitors each MIG instance              │
│ Validator watches component health                    │
└───────────────────────────────────────────────────────┘
```

**In short:** NFD discovers hardware and labels nodes → MIG Manager partitions GPUs based on labels → GFD describes the partitioned state → Device Plugin exposes it to Kubelet → your Pods are scheduled onto isolated MIG instances → Exporter and Validator monitor health. The gpu-operator orchestrates the entire chain.

---

## DOKS Bundled dcgm-exporter Configuration

```bash
$ kubectl get pod -n kube-system do-node-agent-nvidia-dcgm-exporter-h5zbs -o yaml
```

DOKS auto-deploys the `do-node-agent-nvidia-dcgm-exporter` Pod on each NVIDIA GPU node. The core container `nvidia-dcgm-container` uses the image `ghcr.io/digitalocean-packages/nvidia-dcgm-exporter:4.5.3-4.8.2-distroless`, exposes metrics on hostPort `8772`, connects to the DCGM hostengine at `localhost:5555`, and reads the counter list from ConfigMap `do-node-agent-nvidia-dcgm-exporter-metrics-config-map` (mounted as `/etc/dcgm-exporter/default-counters.csv`). Health checks are served at `httpGet :8772/health` (initialDelay 45s, period 5s/10s), with resource limits of 1 CPU core / 1Gi memory. The container runs as root (`runAsUser: 0`) with `SYS_ADMIN` capability.

At the Pod level, `hostNetwork: true` is enabled. Scheduling is controlled by `nodeAffinity` (binding to a specific node), `nodeSelector` (`doks.digitalocean.com/gpu-brand=nvidia` + `doks.digitalocean.com/nvidia-dcgm-enabled=true`) targeting GPU nodes, priority class `system-node-critical` (2000001000), and toleration `operator: Exists` (tolerates all taints). The sidecar `do-node-agent` fetches GPU metrics from `http://127.0.0.1:8772/metrics` and reports them to the DOKS console, while `nrr-status-patcher` checks the same endpoint and writes GPU readiness to the Node condition `doks.kubernetes.io/NvidiaGpuReady`.

No port conflict — DOKS uses `8772`, GPU Operator defaults to `9400`. Both exporters collect metrics from the same GPU, so there is functional overlap. `do-node-agent` and `nrr-status-patcher` depend on the `:8772` endpoint — **do not remove the DOKS exporter**, or GPU monitoring and Node readiness in the DOKS console will break. Two options:

1. Set `dcgmExporter.enabled=false` and rely solely on the DOKS exporter — sufficient if you only need DOKS console monitoring.
2. Keep both exporters running (8772 vs 9400) — the GPU Operator exporter serves in-cluster Prometheus/Grafana, while the DOKS exporter feeds the DOKS console. They coexist without interference.

## Configure MIG

### List Supported MIG Profiles

The H100 on this DOKS cluster supports the following MIG GPU instance profiles:

| Profile | Instances | Memory/GI | SM/GI | Use Case |
|---|---|---|---|---|
| `1g.10gb` | 7 | 10 GB | 16 | High-concurrency small models |
| `1g.20gb` | 4 | 20 GB | 26 | Small/medium models |
| `2g.20gb` | 3 | 20 GB | 32 | Medium concurrency |
| **`3g.40gb`** | **2** | **40 GB** | **60** | **Large models × 2** |
| `4g.40gb` | 1 | 40 GB | 64 | Single-instance (half-card) |
| `7g.80gb` | 1 | 80 GB | 132 | Near-full card |

### The `all` Prefix in MIG Configuration

The MIG configuration is set as a **node label** (`nvidia.com/mig.config`). The `all` prefix means:

> **Apply the same MIG configuration to all GPUs on this node.**

| Label value | Meaning |
|---|---|
| `all-disabled` | All GPUs are in **full card mode** (MIG disabled) |
| `all-3g.40gb` | All GPUs are split into 2 instances (40 GB each) |
| `all-1g.10gb` | All GPUs are split into 7 instances (10 GB each) |

Without `all`, you can target individual GPUs on **multi-GPU nodes**:

| Label value | Meaning |
|---|---|
| `0-3g.40gb` | Only GPU 0 uses `3g.40gb`; other GPUs stay `disabled` |
| `0-3g.40gb,1-1g.10gb` | GPU 0 uses `3g.40gb`, GPU 1 uses `1g.10gb` |

Your DOKS nodes have a **single H100** per node, so `all-3g.40gb` and `0-3g.40gb` produce the same result — but the format is universal and matters on multi-GPU nodes.

### Apply `all-3g.40gb` Configuration

Each H100 is split into **2 MIG instances**, each with **40 GB memory + 60 SMs**.

```bash
# Check current MIG configuration (should be "all-disabled")
$ kubectl get nodes -l nvidia.com/gpu.product -o custom-columns='NAME:.metadata.name,MIG-CONFIG:.metadata.labels.nvidia\.com/mig\.config,MIG-STATE:.metadata.labels.nvidia\.com/mig\.config\.state,GPU-COUNT:.metadata.labels.nvidia\.com/gpu\.count'
NAME                     MIG-CONFIG    MIG-STATE   GPU-COUNT
rs-h100-pool-3ym715     all-disabled  success     1
rs-h100-pool-3ymudi     all-disabled  success     1

# Apply MIG configuration via node label (MIG Manager watches for label changes)
$ kubectl label node rs-h100-pool-3ym715 rs-h100-pool-3ymudi nvidia.com/mig.config=all-3g.40gb --overwrite
node/rs-h100-pool-3ym715 labeled
node/rs-h100-pool-3ymudi labeled

# Watch MIG Manager apply the configuration (GPU reboot required, ~2-3 minutes per node)
$ kubectl logs -f -n gpu-operator -l app=nvidia-mig-manager -c nvidia-mig-manager
```

The MIG Manager watches for changes to the `nvidia.com/mig.config` **label** (not annotation). Once detected, it reconfigures the GPU, restarts dependent services (kubelet, dcgm, nvidia-dcgm), and reboots the GPU. The entire process takes about 2–3 minutes per node.

### Verify

After the MIG Manager completes:

```bash
# Check node labels updated to "all-3g.40gb"
$ kubectl get nodes -l nvidia.com/gpu.product -o custom-columns='NAME:.metadata.name,MIG-CONFIG:.metadata.labels.nvidia\.com/mig\.config,MIG-STATE:.metadata.labels.nvidia\.com/mig\.config\.state,GPU-COUNT:.metadata.labels.nvidia\.com/gpu\.count'
NAME                  MIG-CONFIG    MIG-STATE   GPU-COUNT
rs-h100-pool-3ym715   all-3g.40gb   success     1
rs-h100-pool-3ymudi   all-3g.40gb   success     1

# Check allocatable GPU resources (each node now exposes 2 GPU resources)
$ kubectl describe node rs-h100-pool-3ym715 | grep -A10 'Allocatable:'
  Allocatable:
    cpu:                19850m
    ephemeral-storage:  684666794899
    memory:             235611940Ki
    nvidia.com/gpu:     2
    pods:               110

$ kubectl describe node rs-h100-pool-3ymudi | grep -A10 'Allocatable:'
  Allocatable:
    cpu:                19850m
    ephemeral-storage:  684666794899
    memory:             235611932Ki
    nvidia.com/gpu:     2
    pods:               110

$ kubectl describe node rs-h100-pool-3ymudi 
Name:               rs-h100-pool-3ymudi
Roles:              <none>
Labels:             beta.kubernetes.io/arch=amd64
                    beta.kubernetes.io/instance-type=gpu-h100x1-80gb
                    beta.kubernetes.io/os=linux
                    doks.digitalocean.com/gpu-brand=nvidia
                    doks.digitalocean.com/gpu-model=h100
                    doks.digitalocean.com/managed=true
                    doks.digitalocean.com/node-id=c942d296-5ed5-4f2f-9e2e-61f9a70a6683
                    doks.digitalocean.com/node-network-type=public
                    doks.digitalocean.com/node-pool=rs-h100-pool
                    doks.digitalocean.com/node-pool-id=ac9eb5ae-ba3f-4f5d-9ec2-6382fb146d15
                    doks.digitalocean.com/nvidia-dcgm-enabled=true
                    doks.digitalocean.com/version=1.36.3-do.0
                    failure-domain.beta.kubernetes.io/region=nyc2
                    feature.node.kubernetes.io/cpu-cpuid.ADX=true
                    feature.node.kubernetes.io/cpu-cpuid.AESNI=true
                    feature.node.kubernetes.io/cpu-cpuid.AMXFP8=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX2=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512BF16=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512BITALG=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512BW=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512CD=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512DQ=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512F=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512FP16=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512IFMA=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512VBMI=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512VBMI2=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512VL=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512VNNI=true
                    feature.node.kubernetes.io/cpu-cpuid.AVX512VPOPCNTDQ=true
                    feature.node.kubernetes.io/cpu-cpuid.AVXVNNI=true
                    feature.node.kubernetes.io/cpu-cpuid.CLDEMOTE=true
                    feature.node.kubernetes.io/cpu-cpuid.CMPXCHG8=true
                    feature.node.kubernetes.io/cpu-cpuid.FMA3=true
                    feature.node.kubernetes.io/cpu-cpuid.FSRM=true
                    feature.node.kubernetes.io/cpu-cpuid.FXSR=true
                    feature.node.kubernetes.io/cpu-cpuid.FXSROPT=true
                    feature.node.kubernetes.io/cpu-cpuid.GFNI=true
                    feature.node.kubernetes.io/cpu-cpuid.HYPERVISOR=true
                    feature.node.kubernetes.io/cpu-cpuid.IA32_ARCH_CAP=true
                    feature.node.kubernetes.io/cpu-cpuid.IBPB=true
                    feature.node.kubernetes.io/cpu-cpuid.IBRS=true
                    feature.node.kubernetes.io/cpu-cpuid.LAHF=true
                    feature.node.kubernetes.io/cpu-cpuid.MD_CLEAR=true
                    feature.node.kubernetes.io/cpu-cpuid.MOVBE=true
                    feature.node.kubernetes.io/cpu-cpuid.MOVDIR64B=true
                    feature.node.kubernetes.io/cpu-cpuid.MOVDIRI=true
                    feature.node.kubernetes.io/cpu-cpuid.OSXSAVE=true
                    feature.node.kubernetes.io/cpu-cpuid.PMU_FIXEDCOUNTER_CYCLES=true
                    feature.node.kubernetes.io/cpu-cpuid.PMU_FIXEDCOUNTER_INSTRUCTIONS=true
                    feature.node.kubernetes.io/cpu-cpuid.PMU_FIXEDCOUNTER_REFCYCLES=true
                    feature.node.kubernetes.io/cpu-cpuid.SERIALIZE=true
                    feature.node.kubernetes.io/cpu-cpuid.SHA=true
                    feature.node.kubernetes.io/cpu-cpuid.SPEC_CTRL_SSBD=true
                    feature.node.kubernetes.io/cpu-cpuid.STIBP=true
                    feature.node.kubernetes.io/cpu-cpuid.SYSCALL=true
                    feature.node.kubernetes.io/cpu-cpuid.SYSEE=true
                    feature.node.kubernetes.io/cpu-cpuid.TSXLDTRK=true
                    feature.node.kubernetes.io/cpu-cpuid.VAES=true
                    feature.node.kubernetes.io/cpu-cpuid.VMX=true
                    feature.node.kubernetes.io/cpu-cpuid.VPCLMULQDQ=true
                    feature.node.kubernetes.io/cpu-cpuid.WAITPKG=true
                    feature.node.kubernetes.io/cpu-cpuid.WBNOINVD=true
                    feature.node.kubernetes.io/cpu-cpuid.X86_64_V1=true
                    feature.node.kubernetes.io/cpu-cpuid.X86_64_V2=true
                    feature.node.kubernetes.io/cpu-cpuid.X86_64_V3=true
                    feature.node.kubernetes.io/cpu-cpuid.X86_64_V4=true
                    feature.node.kubernetes.io/cpu-cpuid.X87=true
                    feature.node.kubernetes.io/cpu-cpuid.XGETBV1=true
                    feature.node.kubernetes.io/cpu-cpuid.XSAVE=true
                    feature.node.kubernetes.io/cpu-cpuid.XSAVEC=true
                    feature.node.kubernetes.io/cpu-cpuid.XSAVEOPT=true
                    feature.node.kubernetes.io/cpu-cpuid.XSAVES=true
                    feature.node.kubernetes.io/cpu-hardware_multithreading=false
                    feature.node.kubernetes.io/cpu-model.family=6
                    feature.node.kubernetes.io/cpu-model.hypervisor=kvm
                    feature.node.kubernetes.io/cpu-model.id=143
                    feature.node.kubernetes.io/cpu-model.vendor_id=Intel
                    feature.node.kubernetes.io/kernel-config.NO_HZ_FULL=true
                    feature.node.kubernetes.io/kernel-version.full=6.12.96_deb13-amd64
                    feature.node.kubernetes.io/pci-10de.present=true
                    feature.node.kubernetes.io/pci-1af4.present=true
                    feature.node.kubernetes.io/rdma.available=true
                    feature.node.kubernetes.io/system-os_release.ID=debian
                    feature.node.kubernetes.io/system-os_release.VERSION_ID=13
                    feature.node.kubernetes.io/system-os_release.VERSION_ID.major=13
                    kubernetes.io/arch=amd64
                    kubernetes.io/hostname=rs-h100-pool-3ymudi
                    kubernetes.io/os=linux
                    node.kubernetes.io/instance-type=gpu-h100x1-80gb
                    nvidia.com/cuda.driver-version.full=580.173.02
                    nvidia.com/cuda.driver-version.major=580
                    nvidia.com/cuda.driver-version.minor=173
                    nvidia.com/cuda.driver-version.revision=02
                    nvidia.com/cuda.driver.major=580
                    nvidia.com/cuda.driver.minor=173
                    nvidia.com/cuda.driver.rev=02
                    nvidia.com/cuda.runtime-version.full=13.0
                    nvidia.com/cuda.runtime-version.major=13
                    nvidia.com/cuda.runtime-version.minor=0
                    nvidia.com/cuda.runtime.major=13
                    nvidia.com/cuda.runtime.minor=0
                    nvidia.com/gfd.timestamp=1789769440
                    nvidia.com/gpu=1
                    nvidia.com/gpu.compute.major=9
                    nvidia.com/gpu.compute.minor=0
                    nvidia.com/gpu.count=2
                    nvidia.com/gpu.deploy.client=true
                    nvidia.com/gpu.deploy.container-toolkit=true
                    nvidia.com/gpu.deploy.dcgm=true
                    nvidia.com/gpu.deploy.dcgm-exporter=true
                    nvidia.com/gpu.deploy.device-plugin=true
                    nvidia.com/gpu.deploy.driver=true
                    nvidia.com/gpu.deploy.gpu-feature-discovery=true
                    nvidia.com/gpu.deploy.mig-manager=true
                    nvidia.com/gpu.deploy.node-status-exporter=true
                    nvidia.com/gpu.deploy.nvsm=true
                    nvidia.com/gpu.deploy.operator-validator=true
                    nvidia.com/gpu.engines.copy=3
                    nvidia.com/gpu.engines.decoder=3
                    nvidia.com/gpu.engines.encoder=0
                    nvidia.com/gpu.engines.jpeg=3
                    nvidia.com/gpu.engines.ofa=0
                    nvidia.com/gpu.family=hopper
                    nvidia.com/gpu.machine=Droplet
                    nvidia.com/gpu.memory=40448
                    nvidia.com/gpu.mode=compute
                    nvidia.com/gpu.multiprocessors=60
                    nvidia.com/gpu.present=true
                    nvidia.com/gpu.product=NVIDIA-H100-80GB-HBM3-MIG-3g.40gb
                    nvidia.com/gpu.replicas=1
                    nvidia.com/gpu.sharing-strategy=none
                    nvidia.com/gpu.slices.ci=3
                    nvidia.com/gpu.slices.gi=3
                    nvidia.com/mig.capable=true
                    nvidia.com/mig.config=all-3g.40gb
                    nvidia.com/mig.config.state=success
                    nvidia.com/mig.strategy=single
                    nvidia.com/mps.capable=false
                    nvidia.com/vgpu.present=false
                    region=nyc2
                    topology.kubernetes.io/region=nyc2
Annotations:        alpha.kubernetes.io/provided-node-ip: 10.100.0.5
                    csi.volume.kubernetes.io/nodeid: {"dobs.csi.digitalocean.com":"601751916"}
                    network.cilium.io/ipv4-Ingress-ip: 10.154.0.245
                    network.cilium.io/ipv4-cilium-host: 10.154.0.222
                    network.cilium.io/ipv4-health-ip: 10.154.0.200
                    network.cilium.io/ipv4-pod-cidr: 10.154.0.128/25
                    nfd.node.kubernetes.io/feature-labels:
                      cpu-cpuid.ADX,cpu-cpuid.AESNI,cpu-cpuid.AMXFP8,cpu-cpuid.AVX,cpu-cpuid.AVX2,cpu-cpuid.AVX512BF16,cpu-cpuid.AVX512BITALG,cpu-cpuid.AVX512BW...
                    node.alpha.kubernetes.io/ttl: 0
                    nvidia.com/mig.config: all-3g.40gb
                    volumes.kubernetes.io/controller-managed-attach-detach: true
CreationTimestamp:  Fri, 18 Sep 2026 09:52:31 -0700
Taints:             nvidia.com/gpu:NoSchedule
Unschedulable:      false
Lease:
  HolderIdentity:  rs-h100-pool-3ymudi
  AcquireTime:     <unset>
  RenewTime:       Fri, 18 Sep 2026 15:31:11 -0700
Conditions:
  Type                                  Status  LastHeartbeatTime                 LastTransitionTime                Reason                       Message
  ----                                  ------  -----------------                 ------------------                ------                       -------
  NetworkUnavailable                    False   Fri, 18 Sep 2026 09:52:57 -0700   Fri, 18 Sep 2026 09:52:57 -0700   CiliumIsUp                   Cilium is running on this node
  MemoryPressure                        False   Fri, 18 Sep 2026 15:31:18 -0700   Fri, 18 Sep 2026 09:52:31 -0700   KubeletHasSufficientMemory   kubelet has sufficient memory available
  DiskPressure                          False   Fri, 18 Sep 2026 15:31:18 -0700   Fri, 18 Sep 2026 09:52:31 -0700   KubeletHasNoDiskPressure     kubelet has no disk pressure
  PIDPressure                           False   Fri, 18 Sep 2026 15:31:18 -0700   Fri, 18 Sep 2026 09:52:31 -0700   KubeletHasSufficientPID      kubelet has sufficient PID available
  Ready                                 True    Fri, 18 Sep 2026 15:31:18 -0700   Fri, 18 Sep 2026 09:52:47 -0700   KubeletReady                 kubelet is posting ready status
  doks.kubernetes.io/NvidiaGpuReady     True    Fri, 18 Sep 2026 15:31:07 -0700   Fri, 18 Sep 2026 15:10:07 -0700   EndpointOK                   Endpointreports ready at http://127.0.0.1:8772/metrics
  doks.kubernetes.io/CiliumAgentReady   True    Fri, 18 Sep 2026 15:31:17 -0700   Fri, 18 Sep 2026 09:53:17 -0700   EndpointOK                   Endpointreports ready at http://127.0.0.1:9879/healthz
Addresses:
  InternalIP:  10.100.0.5
  Hostname:    rs-h100-pool-3ymudi
  ExternalIP:  162.243.91.93
Capacity:
  cpu:                20
  ephemeral-storage:  742911020Ki
  hugepages-1Gi:      0
  hugepages-2Mi:      0
  memory:             247414556Ki
  nvidia.com/gpu:     2
  pods:               110
Allocatable:
  cpu:                19850m
  ephemeral-storage:  684666794899
  hugepages-1Gi:      0
  hugepages-2Mi:      0
  memory:             235611932Ki
  nvidia.com/gpu:     2
  pods:               110
System Info:
  Machine ID:                 635eca42c86a4d52adbeeee570bcc501
  System UUID:                635eca42-c86a-4d52-adbe-eee570bcc501
  Boot ID:                    8481c606-4e57-4085-87c0-d3515ff59069
  Kernel Version:             6.12.96+deb13-amd64
  OS Image:                   Debian GNU/Linux 13 (trixie)
  Operating System:           linux
  Architecture:               amd64
  Container Runtime Version:  containerd://2.2.3
  Kubelet Version:            v1.36.3
ProviderID:                   digitalocean://601751916
Non-terminated Pods:          (11 in total)
  Namespace                   Name                                                CPU Requests  CPU Limits  Memory Requests  Memory Limits  Age
  ---------                   ----                                                ------------  ----------  ---------------  -------------  ---
  default                     qwen3-8b-0                                          4 (20%)       0 (0%)      8Gi (3%)         0 (0%)         98s
  gpu-operator                gpu-feature-discovery-msnrm                         0 (0%)        0 (0%)      0 (0%)           0 (0%)         21m
  gpu-operator                gpu-operator-node-feature-discovery-worker-lhvlp    5m (0%)       0 (0%)      64Mi (0%)        512Mi (0%)     60m
  gpu-operator                nvidia-dcgm-exporter-z5xxk                          0 (0%)        0 (0%)      0 (0%)           0 (0%)         21m
  gpu-operator                nvidia-device-plugin-daemonset-vxrbz                0 (0%)        0 (0%)      0 (0%)           0 (0%)         21m
  gpu-operator                nvidia-mig-manager-pqwbd                            0 (0%)        0 (0%)      0 (0%)           0 (0%)         59m
  gpu-operator                nvidia-operator-validator-57ccd                     0 (0%)        0 (0%)      0 (0%)           0 (0%)         20m
  kube-system                 cilium-8zpmt                                        310m (1%)     1 (5%)      332Mi (0%)       1Gi (0%)       5h38m
  kube-system                 csi-do-node-cm59h                                   0 (0%)        0 (0%)      0 (0%)           0 (0%)         5h38m
  kube-system                 do-node-agent-nvidia-dcgm-exporter-h5zbs            312m (1%)     1050m (5%)  312Mi (0%)       1356Mi (0%)    5h38m
  kube-system                 doks-telemetry-config-reloader-fgdww                0 (0%)        0 (0%)      0 (0%)           0 (0%)         5h38m
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests     Limits
  --------           --------     ------
  cpu                4627m (23%)  2050m (10%)
  memory             8900Mi (3%)  2892Mi (1%)
  ephemeral-storage  5Gi (0%)     5Gi (0%)
  hugepages-1Gi      0 (0%)       0 (0%)
  hugepages-2Mi      0 (0%)       0 (0%)
  nvidia.com/gpu     1            1
Events:              <none>

# Check MIG instances via nvidia-smi (MIG mode: Enabled, 2 GPU instances)
$ kubectl exec -n gpu-operator nvidia-mig-manager-rkjbv -- nvidia-smi
Fri Sep 18 22:11:09 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 580.173.02             Driver Version: 580.173.02     CUDA Version: 13.0     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA H100 80GB HBM3          On  |   00000000:00:09.0 Off |                   On |
| N/A   28C    P0             71W /  700W |      87MiB /  81559MiB |     N/A      Default |
|                                         |                        |              Enabled |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| MIG devices:                                                                            |
+------------------+----------------------------------+-----------+-----------------------+
| GPU  GI  CI  MIG |              Shared Memory-Usage |        Vol|        Shared         |
|      ID  ID  Dev |                Shared BAR1-Usage | SM     Unc| CE ENC  DEC  OFA  JPG |
|                  |                                  |        ECC|                       |
|==================+==================================+===========+=======================|
|  0    1   0   0  |              44MiB / 40448MiB    | 60      0 |  3   0    3    0    3 |
|                  |               0MiB / 24740MiB    |           |                       |
+------------------+----------------------------------+-----------+-----------------------+
|  0    2   0   1  |              44MiB / 40448MiB    | 60      0 |  3   0    3    0    3 |
|                  |               0MiB / 24740MiB    |           |                       |
+------------------+----------------------------------+-----------+-----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|  No running processes found                                                             |
+-----------------------------------------------------------------------------------------+
```

Each GPU node now exposes **2** `nvidia.com/gpu=1` resources. The cluster can schedule **4 pods** (2 nodes × 2 MIG instances) in parallel, each with **40 GB** of GPU memory and **60 SMs**.

## Deploy Qwen

``` bash
$ kubectl apply -f qwen3-8b-4.yaml 
statefulset.apps/qwen3-8b created
service/qwen3-8b created

$ kubectl get pods -o wide
NAME         READY   STATUS    RESTARTS   AGE     IP             NODE                  NOMINATED NODE   READINESS GATES
qwen3-8b-0   1/1     Running   0          6m45s   10.154.0.140   rs-h100-pool-3ymudi   <none>           <none>
qwen3-8b-1   1/1     Running   0          3m32s   10.154.1.123   rs-h100-pool-3ym715   <none>           <none>
qwen3-8b-2   1/1     Running   0          18s     10.154.1.118   rs-h100-pool-3ym715   <none>           <none>
qwen3-8b-3   1/1     Running   0          18s     10.154.0.129   rs-h100-pool-3ymudi   <none>           <none>

# Run qwen3-8b-0 and qwen3-8b-3
root@rs-h100-pool-3ymudi:~# nvidia-smi
Fri Sep 18 22:38:32 2026       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 580.173.02             Driver Version: 580.173.02     CUDA Version: 13.0     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA H100 80GB HBM3          On  |   00000000:00:09.0 Off |                  Off |
| N/A   32C    P0            119W /  700W |   74588MiB /  81559MiB |     N/A      Default |
|                                         |                        |              Enabled |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| MIG devices:                                                                            |
+------------------+----------------------------------+-----------+-----------------------+
| GPU  GI  CI  MIG |              Shared Memory-Usage |        Vol|        Shared         |
|      ID  ID  Dev |                Shared BAR1-Usage | SM     Unc| CE ENC  DEC  OFA  JPG |
|                  |                                  |        ECC|                       |
|==================+==================================+===========+=======================|
|  0    1   0   0  |           37294MiB / 40448MiB    | 60    N/A |  3   0    3    0    3 |
|                  |               0MiB / 24740MiB    |           |                       |
+------------------+----------------------------------+-----------+-----------------------+
|  0    2   0   1  |           37294MiB / 40448MiB    | 60    N/A |  3   0    3    0    3 |
|                  |               0MiB / 24740MiB    |           |                       |
+------------------+----------------------------------+-----------+-----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0    1    0            20581      C   VLLM::EngineCore                      37242MiB |
|    0    2    0            19852      C   VLLM::EngineCore                      37242MiB |
+-----------------------------------------------------------------------------------------+

$ kubectl exec -it qwen3-8b-0  -- /bin/bash
root@qwen3-8b-0:/vllm-workspace# nvidia-smi
Fri Sep 18 22:37:10 2026       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 580.173.02             Driver Version: 580.173.02     CUDA Version: 13.0     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA H100 80GB HBM3          On  |   00000000:00:09.0 Off |                  Off |
| N/A   32C    P0            119W /  700W |                  N/A   |     N/A      Default |
|                                         |                        |              Enabled |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| MIG devices:                                                                            |
+------------------+----------------------------------+-----------+-----------------------+
| GPU  GI  CI  MIG |              Shared Memory-Usage |        Vol|        Shared         |
|      ID  ID  Dev |                Shared BAR1-Usage | SM     Unc| CE ENC  DEC  OFA  JPG |
|                  |                                  |        ECC|                       |
|==================+==================================+===========+=======================|
|  0    2   0   0  |           37294MiB / 40448MiB    | 60    N/A |  3   0    3    0    3 |
|                  |               0MiB / 24740MiB    |           |                       |
+------------------+----------------------------------+-----------+-----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0    2    0              173      C   VLLM::EngineCore                      37242MiB |
+-----------------------------------------------------------------------------------------+

$ kubectl exec -it qwen3-8b-3  -- /bin/bash
root@qwen3-8b-3:/vllm-workspace# nvidia-smi
Fri Sep 18 22:37:26 2026       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 580.173.02             Driver Version: 580.173.02     CUDA Version: 13.0     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA H100 80GB HBM3          On  |   00000000:00:09.0 Off |                  Off |
| N/A   32C    P0            120W /  700W |                  N/A   |     N/A      Default |
|                                         |                        |              Enabled |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| MIG devices:                                                                            |
+------------------+----------------------------------+-----------+-----------------------+
| GPU  GI  CI  MIG |              Shared Memory-Usage |        Vol|        Shared         |
|      ID  ID  Dev |                Shared BAR1-Usage | SM     Unc| CE ENC  DEC  OFA  JPG |
|                  |                                  |        ECC|                       |
|==================+==================================+===========+=======================|
|  0    1   0   0  |           37294MiB / 40448MiB    | 60    N/A |  3   0    3    0    3 |
|                  |               0MiB / 24740MiB    |           |                       |
+------------------+----------------------------------+-----------+-----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0    1    0              143      C   VLLM::EngineCore                      37242MiB |
+-----------------------------------------------------------------------------------------+

```

All four qwen3-8b Pods are running across the two H100 nodes, each assigned to an independent `3g.40gb` MIG instance. On the rs-h100-pool-3ymudi node, qwen3-8b-0 and qwen3-8b-3 land on separate MIG instances (GI 2 and GI 1, respectively). Each MIG instance provides 60 SMs and approximately 40 GB of GPU memory; the vLLM EngineCore in each pod consumes about 37.2 GB.

Running `nvidia-smi` inside each Pod confirms that it can see and use only its assigned MIG instance — the other instance is invisible. This verifies that Kubernetes + MIG delivers hardware-level GPU isolation while allowing two Qwen3-8B instances to run concurrently on the same physical H100.

### Inference Test

Each pod is tested with a simple completion request via the OpenAI-compatible API:

```bash
$ curl -s -X POST http://<pod-ip>:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"Qwen/Qwen3-8B","prompt":"Why is the sky blue? Answer in one sentence.","max_tokens":64,"temperature":0}'
```

| Pod | Node | MIG Instance | Response |
|---|---|---|---|
| `qwen3-8b-0` | rs-h100-pool-3ymudi | GI 2 | `The sky appears blue because the Earth's atmosphere scatters sunlight in all directions, and blue light, which has a shorter wavelength, is scattered more than other colors, making the sky look blue to our eyes.` |
| `qwen3-8b-1` | rs-h100-pool-3ym715 | GI 1 | Same — model loaded correctly |
| `qwen3-8b-2` | rs-h100-pool-3ym715 | GI 2 | Same — model loaded correctly |
| `qwen3-8b-3` | rs-h100-pool-3ymudi | GI 1 | Same — model loaded correctly |

All 4 pods returned coherent, correct responses, confirming that each MIG instance runs Qwen3-8B independently via vLLM `v0.21.0` (build fingerprint: `vllm-0.21.0-efb955b4`).
