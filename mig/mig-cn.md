# NVIDIA GPU Operator 与 MIG

本文介绍如何在 **DOKS** 集群上部署带有 **MIG（Multi-Instance GPU，多实例 GPU）** 的 **NVIDIA GPU Operator**，然后在两个 GPU 节点上运行四个相互独立的 Qwen3-8B vLLM 推理服务——每块 H100 上两个。

内容包括：创建集群、禁用 DOKS 内置的 device plugin、通过 Helm 安装 GPU Operator、将每块 H100 切分为两个 `3g.40gb` 实例、在硬件层面验证 GPU 隔离，以及部署由 4 个副本组成的 Qwen3-8B vLLM StatefulSet（每个 Pod 分配一个独立的 MIG 实例）。文中还附有 MIG 概览，涵盖其架构、与多进程共享的取舍对比、支持的硬件以及适用场景。


## MIG 概览

### 什么是 MIG？

NVIDIA Multi-Instance GPU（MIG）是一种硬件级 GPU 分区技术，它将一块 GPU 切分为多个相互独立的实例，每个实例都有各自有保证的显存、计算单元（SM）和专用引擎。从工作负载的角度看，每个 MIG 实例就像一块独立的 GPU：拥有自己的设备节点、自己的 CUDA 上下文和自己的内存空间。MIG 是在单块 GPU 上提供**真正隔离**的唯一机制——不只是显存限制，而是硬性的硬件边界。

### 技术架构

MIG 将 GPU 分为两级分区：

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

- **GPU Instance（GI，GPU 实例）** 是主要分区。每个 GI 获得固定大小的显存、SM 以及专用硬件引擎。GI 之间完全隔离：一个 GI 崩溃不会影响其他 GI。
- **Compute Instance（CI，计算实例）** 是 GI 内部可选的二级分区，只切分 SM。大多数部署场景不使用 CI——一个 GI 搭配一个默认 CI 即可。

H100 上 `3g.40gb` profile 的划分如下：

```
H100 (80GB, 132 SMs)
  ├── GI 0: 40GB memory, 60 SMs, 3 CE, 3 DEC, 3 JPEG
  └── GI 1: 40GB memory, 60 SMs, 3 CE, 3 DEC, 3 JPEG
```

### MIG 与单 GPU 多进程的对比

| 维度 | MIG（硬件分区） | 多进程 / MPS（软件共享） |
|---|---|---|
| **显存** | 硬隔离；每个 GI 获得固定切片，不可超出 | 软限制；进程共享全部显存，可能 OOM 并挤占其他进程 |
| **计算（SM）** | 独占；无论其他 GI 状态如何，每个 GI 都以其分配的全部 SM 运行 | 分时共享；所有进程争抢全部 SM，一个繁忙进程会饿死其他进程 |
| **故障隔离** | 完全隔离——一个 GI 崩溃不影响其他 GI | 无隔离——一次 OOM 或一个有问题的 kernel 可能影响 GPU 上的所有进程 |
| **调度** | 每个 MIG 实例在 K8s 中表现为独立的 `nvidia.com/gpu=1` | K8s 只看到一块 GPU；多 Pod 调度需要 MPS/mGPU 插件 |
| **NVLink / P2P** | MIG 实例之间不可用 | 同一 GPU 上的进程之间可用 |
| **开销** | 部分 SM 和显存用于分区而被保留（例如 132 → 60+60 = 120 可用） | 几乎无开销；全部 132 个 SM 对所有进程可用 |
| **适用场景** | 多租户、有 SLA 要求的服务、隔离的工作负载 | 单租户、批处理任务、使用 NVLink 的训练、追求最大利用率 |

### 支持的 GPU 与驱动版本

| GPU | MIG 支持 | 说明 |
|---|---|---|
| **A100 / A800**（仅 SXM） | 支持 | 最多 7 个实例；PCIe 版本**不支持** MIG |
| **H100 / H800**（仅 SXM） | 支持 | 最多 14 个实例；PCIe 版本**不支持** MIG |
| L40S | 支持 | profile 有限（最多 7 个实例） |
| A100 / H100（PCIe） | **不支持** | 硬件限制；PCIe 版本没有 MIG 电路 |
| A10 / L4 / T4 / RTX 4090 | **不支持** | 消费级和入门级 GPU 不支持 MIG |

最低驱动版本：**≥ 535**（为稳定起见推荐 **≥ 550**）。GPU 还必须运行在支持 PCIe SR-IOV 或原生 MIG 的主机环境中——大多数 Linux 云环境和裸金属环境都满足。

### 不同视角下的 MIG

**工作负载作者视角：** 无需任何改动。你的应用看到的是 `CUDA_VISIBLE_DEVICES=0`、一块 GPU 以及属于自己的显存。vLLM、PyTorch 或 TensorFlow 工作负载在 MIG 实例上的运行方式与在整卡上完全相同——只是显存更少、SM 更少。

**Kubernetes 调度器视角：** 每个 MIG 实例都注册为一个独立的 `nvidia.com/gpu` 资源。调度器并不知道（也不关心）两个"GPU"共享同一块物理卡。它根据可分配资源数量来调度 Pod（例如使用 `3g.40gb` 时每个节点 `nvidia.com/gpu: 2`）。

**集群运维视角：** 你只需通过一个节点标签（`nvidia.com/mig.config=all-3g.40gb`）配置一次 MIG，其余由 MIG Manager 完成：GPU 重置、实例创建、CDI spec 生成、device plugin 注册以及节点标签更新。切换 MIG profile 需要重置 GPU（每个节点约 2-3 分钟）。

**监控视角：** 每个 MIG 实例通过 DCGM 暴露各自的指标（显存使用、SM 利用率、功耗），因此可以独立监控每个实例的健康状况。MIG 实例在 `nvidia-smi` 中显示为单独的行，便于追踪哪个工作负载在使用哪个切片。

### 何时使用 MIG

| 场景 | 是否使用 MIG？ |
|---|---|
| 一块 GPU 上运行多个独立的推理服务 | 是——硬隔离，延迟稳定 |
| 多租户 GPU 共享（不同团队/客户） | 是——故障隔离和显存隔离 |
| 多 GPU 张量并行训练 | 否——MIG 实例之间没有 NVLink |
| 单个大模型需要全部 80GB | 否——使用 `all-disabled` 以使用整卡 |
| 开发 / CI / 测试，最大化利用率 | 是——`1g.10gb` 可在一张卡上得到 7 个实例 |
| 训练与推理混部 | 是——在多 GPU 节点上为不同 GPU 使用不同 profile |


## 创建 DOKS 集群

``` bash
$ doctl kubernetes cluster create rs-nyc2-operator \
  --region nyc2 \
  --version 1.36.3-do.0 \
  --node-pool "name=rs-cpu-pool;size=s-4vcpu-16gb-320gb-intel;count=1" \
  --node-pool "name=rs-h100-pool;size=gpu-h100x1-80gb;count=2" \
  --tag "rs-test"
```


### 集群检查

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


### 操作系统检查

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


## 禁用 k8s-nvidia-device-plugin

> **注意：这里有两个名字相近、但互不相同的 device plugin。**
>
> | | DOKS 自带的 plugin（本节禁用） | GPU Operator 的 plugin（下一节启用） |
> |---|---|---|
> | 名称 | `k8s-nvidia-device-plugin` | `nvidia-device-plugin-daemonset` |
> | 命名空间 | `kube-system` | `gpu-operator` |
> | 管理方 | DOKS 平台 | GPU Operator（Helm 安装） |
> | 对 MIG 的支持 | 只把整块 GPU 当作 1 个资源上报，不认识 MIG 切片 | 把每个 MIG 实例上报为一个 `nvidia.com/gpu` |
>
> 两个插件如果同时运行，都会向 Kubelet 注册 `nvidia.com/gpu`，造成冲突。因此流程是：**先禁用 DOKS 自带的，再安装 GPU Operator 并启用它自己的**。下面禁用前后的 `kubectl get all -A` 输出也能对应上：`kube-system` 中的 `k8s-nvidia-device-plugin` 消失了。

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


## 安装带 MIG Manager 的 GPU Operator

``` bash
# 添加 NVIDIA Helm chart 仓库。
$ helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
$ helm repo list

# 拉取最新的 chart 索引。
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


### 参数说明

| 参数 | 说明 |
|---|---|
| `driver.enabled=false` | 跳过驱动安装——DOKS 主机上已通过 DKMS 安装了 `nvidia/580.173.02`，无需 Operator 管理 |
| `toolkit.enabled=false` | 跳过 Container Toolkit 安装——DOKS 已为 containerd 配置好 NVIDIA runtime 支持 |
| `devicePlugin.enabled=true` | **NVIDIA Device Plugin**：将 `nvidia.com/gpu` 注册为可调度的 K8s 资源，使 Pod 能够申请 GPU |
| `migManager.enabled=true` | **MIG Manager**：管理 Multi-Instance GPU，将 H100 分区为相互独立的 MIG 实例 |
| `migManager.mig.enabled=true` | 启用 MIG 模式 |
| `migManager.mig.strategy=single` | 对所有 GPU 应用统一的 MIG 配置（例如每块 7× `1g.5gb`），而不是按卡指定 profile |
| `gfd.enabled=true` | **GPU Feature Discovery**：探测 GPU 能力（MIG 支持、切片 profile），并写出拓扑数据供调度器使用 |
| `nfd.enabled=true` | **Node Feature Discovery**：探测硬件属性并自动为节点打标签（例如 `nvidia.com/gpu.product=NVIDIA-H100-80GB-HBM3`） |
| `dcgmExporter.enabled=true` | **DCGM Exporter**：以 Prometheus 格式在 `:9400` 上暴露 GPU 指标（温度、功耗、显存、SM 利用率） |
| `daemonsets.tolerations[0].operator=Exists` | 所有 DaemonSet 容忍所有 taint，确保能调度到带 GPU taint 的节点上 |

### 已部署的组件

| 组件 | 作用 |
|---|---|
| **Device Plugin** | 向 K8s 调度器暴露 GPU 资源（这里指 GPU Operator 部署的 `nvidia-device-plugin-daemonset`，不是前面已禁用的 DOKS 自带 `k8s-nvidia-device-plugin`） |
| **MIG Manager** | 将 H100 分区为相互独立的 MIG 实例 |
| **GFD** | 探测 GPU 能力并写出拓扑信息 |
| **NFD** | 为节点打上与 GPU 相关的属性标签 |
| **DCGM Exporter** | 向 Prometheus 暴露 GPU 指标 |

> **设计思路**：DOKS 管理驱动和容器运行时；GPU Operator 管理设备发现、MIG 分区和监控——两者职责不重叠。

### 安装后验证

```bash
$ kubectl get all -n gpu-operator
```

安装成功后，`gpu-operator` 命名空间中会部署以下组件：

| Pod | 部署类型 | 副本数 | 作用 |
|---|---|---|---|
| `gpu-operator` | Deployment (1) | 1 | 主控制器；通过 CRD 编排 GPU 软件栈的生命周期 |
| `gpu-operator-node-feature-discovery-master` | Deployment (1) | 1 | NFD master；收集 worker 上报的节点特征并生成汇总的标签规则 |
| `gpu-operator-node-feature-discovery-gc` | Deployment (1) | 1 | NFD 垃圾回收器；清理已离开集群的节点上遗留的标签 |
| `gpu-operator-node-feature-discovery-worker` | DaemonSet (3) | 每节点 1 个 | NFD worker；探测每个节点上的 CPU/GPU/网络硬件属性并上报给 master |
| `nvidia-device-plugin-daemonset` | DaemonSet (2) | 每个 GPU 节点 1 个 | 向 Kubelet 注册 `nvidia.com/gpu` 为可调度资源 |
| `nvidia-device-plugin-mps-control-daemon` | DaemonSet (0) | 0 | MPS（Multi-Process Service）控制器；目前没有符合条件的节点（要求 `nvidia.com/mps.capable=true`） |
| `nvidia-mig-manager` | DaemonSet (2) | 每个 GPU 节点 1 个 | 按配置的策略将 H100 分区为 MIG 实例；重置 GPU 以应用配置 |
| `gpu-feature-discovery` | DaemonSet (2) | 每个 GPU 节点 1 个 | 探测 GPU 能力（MIG profile、显存、SM 数量）并写出供调度器使用的拓扑文件 |
| `nvidia-dcgm-exporter` | DaemonSet (2) | 每个 GPU 节点 1 个 | 通过 DCGM hostengine 采集 GPU 指标；在 `:9400` 上暴露 Prometheus 指标 |
| `nvidia-operator-validator` | DaemonSet (2) | 每个 GPU 节点 1 个 | 持续校验 GPU 组件（驱动、device plugin、GFD）是否健康；出现故障时重启它们 |
| `nvidia-cuda-validator` | Job (Completed) | — | 一次性校验；在每个 GPU 节点上运行 CUDA 示例以确认 GPU 可用，然后退出 |

**关键 Service：**

| Service | 端口 | 作用 |
|---|---|---|
| `gpu-operator` | `8080` | Operator 控制器指标端点 |
| `nvidia-dcgm-exporter` | `9400` | GPU 指标的 Prometheus 抓取端点 |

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


## 工作原理

上述组件构成四个协作的子系统：**控制**、**发现与打标签**、**分区管理**和**资源暴露**。它们共同将每个节点上的 H100 GPU 变成 Kubernetes 可以调度工作负载的 MIG 实例。

### 1. 控制平面：gpu-operator

**gpu-operator** Deployment（单个 Pod）是编排者。它读取你传入的 Helm values（`--set devicePlugin.enabled=true`、`--set migManager.enabled=true` 等），并据此创建相应的 DaemonSet、Deployment 和 CRD，管理它们的生命周期：滚动更新、故障重启和健康监控。你声明期望状态，Operator 负责落实。

### 2. 发现与打标签：NFD（Node Feature Discovery）

```
gpu-operator-node-feature-discovery-master   (Deployment, 1)  ← collects rules
gpu-operator-node-feature-discovery-gc       (Deployment, 1)  ← removes stale labels
gpu-operator-node-feature-discovery-worker   (DaemonSet, 3)   ← probes hardware per node
```

**流程：**

1. **Worker**（每节点一个）扫描 CPU 标志（AVX512、AESNI 等）、PCI 设备（`10de` = NVIDIA）、内核配置和操作系统发行版信息。
2. 结果上报给 **Master**（单个 Deployment）。
3. Master 应用标签规则，并通过 K8s API 写入节点标签，例如 `nvidia.com/gpu.product=NVIDIA-H100-80GB-HBM3`、`nvidia.com/mig.capable=true` 以及 `nvidia.com/gpu.deploy.*=true`。
4. **GC** 在节点离开集群时清除其标签。

这些标签是下游所有环节的**调度基础**：MIG Manager 的 DaemonSet 只针对带有 `nvidia.com/gpu.deploy.mig-manager=true` 标签的节点，Device Plugin 同理，依此类推。

### 3. 分区管理：MIG Manager + GFD

```
nvidia-mig-manager                 (DaemonSet, 2)   ← creates MIG instances
gpu-feature-discovery              (DaemonSet, 2)   ← describes post-partition capabilities
```


**MIG Manager 工作流程：**

1. 监听节点标签 `nvidia.com/mig.config`。当你执行 `kubectl label node … nvidia.com/mig.config=all-3g.40gb` 时，它会检测到变化。
2. 作为**特权**容器并挂载主机根目录（`/` → `/host`），它调用 `nvidia-smi` 和 MIG 管理 API 来：将 GPU 切换到 MIG 模式，创建 2 个 GPU 实例（`3g.40gb` × 2，每个具有 40 GB 显存 + 60 个 SM + 3 CE + 3 DEC + 3 JPEG），并将 CDI（Container Device Interface）spec 生成到 `/var/run/cdi`。
3. 重置 GPU（约 2–3 分钟）。成功后，将 `nvidia.com/mig.config.state=success` 写入节点标签。

**GFD（GPU Feature Discovery）工作流程：**

1. 读取 MIG Manager 创建的 CDI spec，并探测每个 MIG 实例。
2. 写入能力标签——`nvidia.com/gpu.count=2`、`nvidia.com/gpu.memory=40448`、`nvidia.com/gpu.multiprocessors=60`、`nvidia.com/gpu.product=NVIDIA-H100-80GB-HBM3-MIG-3g.40gb`——以及供调度器使用的拓扑文件。

**两者关系：** MIG Manager 负责**分区**；GFD 负责**描述**分区之后的状态。

**MIG Manager Pod 如何访问 GPU：** 它以 `privileged: true` 运行，并挂载主机根文件系统（`/` → `/host`），因此可直接访问设备节点（`/dev/nvidia*`）、`nvidia-smi`、驱动二进制文件以及 CDI spec 目录（`/var/run/cdi`）。这就是为什么对该 Pod 执行 `kubectl exec` 就能在硬件层面重新配置 GPU，也是 MIG 变更需要重置 GPU 的原因。

### 4. 资源暴露：Device Plugin

```
nvidia-device-plugin-daemonset       (DaemonSet, 2)   ← registers GPU resources with Kubelet
nvidia-device-plugin-mps-control     (DaemonSet, 0)   ← MPS controller (no qualifying nodes)
```


**流程：**

1. 读取 GFD 拓扑文件和 `/var/run/cdi` 设备 spec。
2. 调用 **Kubelet Device Plugin API**，将每个 MIG 实例注册为 `nvidia.com/gpu: 1`。有 2 个实例的节点会通告 `nvidia.com/gpu: 2`。
3. Kubelet 向 API Server 上报 `Allocatable: nvidia.com/gpu: 2`。
4. 你的 qwen3-8b Pod 申请 `resources.limits.nvidia.com/gpu: 1`。调度器选择 `Allocatable ≥ 1` 的节点。
5. Pod 被放置后，kubelet 调用插件的 `Allocate()` 接口。插件返回 CDI 设备 ID（例如 `nvidia.com/mig-3g.40gb-gi=1`），containerd 只把该 MIG 设备节点挂载进容器。
6. 在容器内，`nvidia-smi` 只显示分配给它的 MIG 实例——另一个实例不可见。

### 监控与校验

```
nvidia-dcgm-exporter               (DaemonSet, 2)   ← per-instance GPU metrics
nvidia-operator-validator          (DaemonSet, 2)   ← component health checks
nvidia-cuda-validator              (Job, Completed) ← one-time CUDA smoke test
```

- **DCGM Exporter** 连接 DCGM hostengine（`localhost:5555`），采集每个 MIG 实例的指标（温度、功耗、显存、SM 利用率），并在 `:9400` 上暴露给 Prometheus。（DOKS 自带的 exporter 运行在 `:8772`——互不冲突。）
- **Operator Validator** 持续检查驱动是否已加载、Device Plugin 是否在注册、GFD 拓扑是否是最新的。会重启不健康的组件。
- **CUDA Validator** 在安装时每个节点运行一次，执行 CUDA 示例（`deviceQuery`），确认 GPU 能在容器内正常工作，然后以 `Completed` 状态退出。

### 端到端时间线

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


**一句话总结：** NFD 发现硬件并给节点打标签 → MIG Manager 根据标签对 GPU 分区 → GFD 描述分区后的状态 → Device Plugin 将其暴露给 Kubelet → 你的 Pod 被调度到相互隔离的 MIG 实例上 → Exporter 和 Validator 监控健康状况。整条链路由 gpu-operator 统一编排。

---

## DOKS 自带的 dcgm-exporter 配置

```bash
$ kubectl get pod -n kube-system do-node-agent-nvidia-dcgm-exporter-h5zbs -o yaml
```

DOKS 会在每个 NVIDIA GPU 节点上自动部署 `do-node-agent-nvidia-dcgm-exporter` Pod。其核心容器 `nvidia-dcgm-container` 使用镜像 `ghcr.io/digitalocean-packages/nvidia-dcgm-exporter:4.5.3-4.8.2-distroless`，在 hostPort `8772` 上暴露指标，连接 `localhost:5555` 上的 DCGM hostengine，并从 ConfigMap `do-node-agent-nvidia-dcgm-exporter-metrics-config-map`（挂载为 `/etc/dcgm-exporter/default-counters.csv`）读取指标计数器列表。健康检查通过 `httpGet :8772/health` 提供（initialDelay 45s，period 5s/10s），资源限制为 1 个 CPU 核 / 1Gi 内存。该容器以 root（`runAsUser: 0`）运行，并带有 `SYS_ADMIN` capability。

在 Pod 层面，启用了 `hostNetwork: true`。调度由 `nodeAffinity`（绑定到特定节点）、`nodeSelector`（`doks.digitalocean.com/gpu-brand=nvidia` + `doks.digitalocean.com/nvidia-dcgm-enabled=true`，定位 GPU 节点）、优先级类 `system-node-critical`（2000001000）以及 `operator: Exists` 的 toleration（容忍所有 taint）共同控制。sidecar `do-node-agent` 从 `http://127.0.0.1:8772/metrics` 获取 GPU 指标并上报到 DOKS 控制台，而 `nrr-status-patcher` 检查同一端点，并将 GPU 就绪状态写入 Node condition `doks.kubernetes.io/NvidiaGpuReady`。

没有端口冲突——DOKS 使用 `8772`，GPU Operator 默认使用 `9400`。两个 exporter 采集的是同一块 GPU 的指标，因此功能上有重叠。`do-node-agent` 和 `nrr-status-patcher` 依赖 `:8772` 端点——**不要删除 DOKS 的 exporter**，否则 DOKS 控制台中的 GPU 监控和 Node 就绪状态会失效。有两种选择：

1. 设置 `dcgmExporter.enabled=false`，仅依赖 DOKS 的 exporter——如果你只需要 DOKS 控制台监控，这就足够了。
2. 两个 exporter 都保留（8772 与 9400）——GPU Operator 的 exporter 为集群内的 Prometheus/Grafana 提供数据，DOKS 的 exporter 为 DOKS 控制台提供数据。两者共存、互不干扰。

## 配置 MIG

### 列出支持的 MIG Profile

此 DOKS 集群上的 H100 支持以下 MIG GPU 实例 profile：

| Profile | 实例数 | 每个 GI 显存 | 每个 GI 的 SM 数 | 使用场景 |
|---|---|---|---|---|
| `1g.10gb` | 7 | 10 GB | 16 | 高并发小模型 |
| `1g.20gb` | 4 | 20 GB | 26 | 中小模型 |
| `2g.20gb` | 3 | 20 GB | 32 | 中等并发 |
| **`3g.40gb`** | **2** | **40 GB** | **60** | **大模型 × 2** |
| `4g.40gb` | 1 | 40 GB | 64 | 单实例（半卡） |
| `7g.80gb` | 1 | 80 GB | 132 | 接近整卡 |

### MIG 配置中的 `all` 前缀

MIG 配置通过**节点标签**（`nvidia.com/mig.config`）设置。`all` 前缀的含义是：

> **对该节点上的所有 GPU 应用相同的 MIG 配置。**

| 标签值 | 含义 |
|---|---|
| `all-disabled` | 所有 GPU 为**整卡模式**（禁用 MIG） |
| `all-3g.40gb` | 所有 GPU 均切分为 2 个实例（每个 40 GB） |
| `all-1g.10gb` | 所有 GPU 均切分为 7 个实例（每个 10 GB） |

不带 `all` 时，可以在**多 GPU 节点**上针对单块 GPU 配置：

| 标签值 | 含义 |
|---|---|
| `0-3g.40gb` | 仅 GPU 0 使用 `3g.40gb`；其他 GPU 保持 `disabled` |
| `0-3g.40gb,1-1g.10gb` | GPU 0 使用 `3g.40gb`，GPU 1 使用 `1g.10gb` |

你的 DOKS 节点每个只有**一块 H100**，因此 `all-3g.40gb` 和 `0-3g.40gb` 效果相同——但这种格式是通用的，在多 GPU 节点上很重要。

### 应用 `all-3g.40gb` 配置

每块 H100 被切分为 **2 个 MIG 实例**，每个实例 **40 GB 显存 + 60 个 SM**。

```bash
# 检查当前 MIG 配置（应为 "all-disabled"）
$ kubectl get nodes -l nvidia.com/gpu.product -o custom-columns='NAME:.metadata.name,MIG-CONFIG:.metadata.labels.nvidia\.com/mig\.config,MIG-STATE:.metadata.labels.nvidia\.com/mig\.config\.state,GPU-COUNT:.metadata.labels.nvidia\.com/gpu\.count'
NAME                     MIG-CONFIG    MIG-STATE   GPU-COUNT
rs-h100-pool-3ym715     all-disabled  success     1
rs-h100-pool-3ymudi     all-disabled  success     1

# 通过节点标签应用 MIG 配置（MIG Manager 监听标签变化）
$ kubectl label node rs-h100-pool-3ym715 rs-h100-pool-3ymudi nvidia.com/mig.config=all-3g.40gb --overwrite
node/rs-h100-pool-3ym715 labeled
node/rs-h100-pool-3ymudi labeled

# 观察 MIG Manager 应用配置（需要重置 GPU，每个节点约 2-3 分钟）
$ kubectl logs -f -n gpu-operator -l app=nvidia-mig-manager -c nvidia-mig-manager
```

MIG Manager 监听的是 `nvidia.com/mig.config` **标签**（而不是 annotation）的变化。一旦检测到变化，它会重新配置 GPU、重启依赖的服务（kubelet、dcgm、nvidia-dcgm），并重置 GPU。整个过程每个节点大约需要 2–3 分钟。

### 验证

MIG Manager 完成后：

```bash
# 检查节点标签已更新为 "all-3g.40gb"
$ kubectl get nodes -l nvidia.com/gpu.product -o custom-columns='NAME:.metadata.name,MIG-CONFIG:.metadata.labels.nvidia\.com/mig\.config,MIG-STATE:.metadata.labels.nvidia\.com/mig\.config\.state,GPU-COUNT:.metadata.labels.nvidia\.com/gpu\.count'
NAME                  MIG-CONFIG    MIG-STATE   GPU-COUNT
rs-h100-pool-3ym715   all-3g.40gb   success     1
rs-h100-pool-3ymudi   all-3g.40gb   success     1

# 检查可分配的 GPU 资源（每个节点现在暴露 2 个 GPU 资源）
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

# 通过 nvidia-smi 检查 MIG 实例（MIG 模式：Enabled，2 个 GPU 实例）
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

每个 GPU 节点现在暴露 **2** 个 `nvidia.com/gpu=1` 资源。集群可以并行调度 **4 个 Pod**（2 个节点 × 每节点 2 个 MIG 实例），每个 Pod 拥有 **40 GB** GPU 显存和 **60 个 SM**。

## 部署 Qwen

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

# 运行 qwen3-8b-0 和 qwen3-8b-3 的节点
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

四个 qwen3-8b Pod 都运行在两个 H100 节点上，每个都分配到一个独立的 `3g.40gb` MIG 实例。在 rs-h100-pool-3ymudi 节点上，qwen3-8b-0 和 qwen3-8b-3 分别落在不同的 MIG 实例上（分别是 GI 2 和 GI 1）。每个 MIG 实例提供 60 个 SM 和约 40 GB GPU 显存；每个 Pod 中的 vLLM EngineCore 占用约 37.2 GB。

在每个 Pod 内运行 `nvidia-smi` 可以确认它只能看到并使用分配给它的 MIG 实例——另一个实例不可见。这验证了 Kubernetes + MIG 能够提供硬件级的 GPU 隔离，同时允许两个 Qwen3-8B 实例在同一块物理 H100 上并发运行。

### 推理测试

通过兼容 OpenAI 的 API，用一个简单的 completion 请求测试每个 Pod：

```bash
$ curl -s -X POST http://<pod-ip>:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"Qwen/Qwen3-8B","prompt":"Why is the sky blue? Answer in one sentence.","max_tokens":64,"temperature":0}'
```

| Pod | 节点 | MIG 实例 | 响应 |
|---|---|---|---|
| `qwen3-8b-0` | rs-h100-pool-3ymudi | GI 2 | `The sky appears blue because the Earth's atmosphere scatters sunlight in all directions, and blue light, which has a shorter wavelength, is scattered more than other colors, making the sky look blue to our eyes.` |
| `qwen3-8b-1` | rs-h100-pool-3ym715 | GI 1 | 相同——模型加载正确 |
| `qwen3-8b-2` | rs-h100-pool-3ym715 | GI 2 | 相同——模型加载正确 |
| `qwen3-8b-3` | rs-h100-pool-3ymudi | GI 1 | 相同——模型加载正确 |

4 个 Pod 全部返回了连贯、正确的响应，确认每个 MIG 实例都通过 vLLM `v0.21.0`（构建指纹：`vllm-0.21.0-efb955b4`）独立运行 Qwen3-8B。
