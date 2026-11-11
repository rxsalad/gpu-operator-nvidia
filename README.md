# GPU Operator Practice Knowledge Base

This repository is a collection of hands-on GPU infrastructure documentation, organized around two largely independent threads:

1. **GPU virtual machines (Droplets)**: what you actually get when handed a GPU VM, how to verify it, and how to use it (`node/`), plus how to build a GPU image from scratch (`image/`).
2. **GPU Operator on Kubernetes**: the complete process of deploying the NVIDIA GPU Operator on a DigitalOcean Kubernetes (DOKS) cluster using a **self-built driver container image** — single GPU (`basic/`), MIG partitioning (`mig/`), and 8 GPUs + NVSwitch + RDMA (`advance/`).

Every document was executed and verified step by step on a real cluster, with the test date and environment versions recorded; commands are copy-paste ready. Conclusions without evidence are explicitly marked **"unverified"**, and inferences are kept separate from measurements (`advance/` uses a full evidence-marking scheme: measured / source-code / official / ◐ / unverified).

## Table of Contents

- [1. What is the GPU Operator](#1-what-is-the-gpu-operator)
- [2. Core Concepts](#2-core-concepts)
- [3. Repository Layout](#3-repository-layout)
- [4. Reading Guide](#4-reading-guide)
- [5. Environment Versions](#5-environment-versions)

---

<a id="s1"></a>

## 1. What is the GPU Operator

The NVIDIA GPU Operator is a Kubernetes operator that manages the **entire GPU software stack** — drivers, container toolchain, device plugins, monitoring, validation — as a declarative workload, deploying it onto cluster nodes and continuously reconciling it toward the desired state.

The traditional approach is to install NVIDIA drivers by hand on each host. At scale that creates three problems: drivers are coupled to kernel versions, so node scaling or kernel upgrades mean redoing the work on every machine; broken drivers require someone to SSH into the box; and GPU nodes must maintain a separate base image from CPU nodes. The GPU Operator moves all of this to the cluster control plane: **GPU and CPU nodes can share the same base image with zero NVIDIA software**, and what gets installed, when, and how failures are recovered from are all managed by the operator.

This repository uses the **"driver container" model** (the idea behind GPU Operator's Ready mode):

- The driver is not installed on the host. Instead, `nvidia-driver-daemonset` compiles and loads the kernel modules **inside a container**, then publishes the driver's root filesystem to the host at `/run/nvidia/driver`.
- Workloads inside containers see the standard driver paths and `/dev/nvidia*` device nodes via **CDI** (Container Device Interface), with no trace that the driver actually lives in a container.
- The host stays "clean" at all times: no NVIDIA software, no per-node driver installation. Upgrading the driver = changing the driver image tag.

> One key difference from NVIDIA's official `gpu-driver-container`: the official image compiles kernel modules **at runtime** (unbound to a kernel version), while this repository **pre-compiles at build time** (DKMS against a pinned kernel in the Dockerfile). Build-time pre-compilation makes node startup faster, at the cost of coupling the driver image to a kernel version (see the upstream comparison in `advance/advance.md` §6.2).

---

<a id="s2"></a>

## 2. Core Concepts

### 2.1 Component Overview

After deploying the GPU Operator via Helm, the cluster contains these components (the ones actually used in this repository):

| Component | Kind | Role |
|---|---|---|
| **GPU Operator** (controller) | Deployment | Control plane; reads the `ClusterPolicy` CR and drives deployment and reconciliation of all components below |
| **ClusterPolicy** | Custom resource | Declares the desired state of the cluster's GPU software stack; `state=ready` means everything is up |
| **driver** (`nvidia-driver-daemonset`) | DaemonSet (GPU nodes only) | Compiles/loads kernel modules in a container and publishes the driver root filesystem; uses the self-built driver image in this repo |
| **container toolkit** (`nvidia-container-toolkit-daemonset`) | DaemonSet | Generates CDI specs and registers the containerd runtime; the key link in making GPUs visible inside containers |
| **device plugin** (`nvidia-device-plugin-daemonset`) | DaemonSet | Advertises `nvidia.com/gpu` to the kubelet; workloads request it by card count |
| **gpu-feature-discovery** (GFD) | DaemonSet | Detects GPU model/features and labels nodes with `nvidia.com/gpu.*` labels |
| **node-feature-discovery** (NFD) | DaemonSet | Scans node hardware/kernel/OS features and labels them; **the operator derives the driver image's OS suffix from NFD's OS labels**, so it must be enabled |
| **DCGM** (`nvidia-dcgm`) | DaemonSet | Data Center GPU Manager hostengine — GPU telemetry and diagnostics (`dcgmi` lives here) |
| **dcgm-exporter** | DaemonSet | Exposes DCGM metrics in Prometheus format |
| **validator** (`nvidia-operator-validator` / `nvidia-cuda-validator`) | Jobs | Post-deployment self-checks: environment validation + a real CUDA workload run |
| **MIG Manager** (`nvidia-mig-manager`) | DaemonSet (opt-in) | Partitions GPUs into MIG instances per node labels, generates the matching CDI specs, and re-advertises resources (see `mig/`) |

### 2.2 How a GPU Reaches a Pod

```
Driver container compiles/loads kernel modules
        │  publishes root filesystem
        ▼
/run/nvidia/driver (the driver, on the host)
        │  toolkit reads it and generates
        ▼
CDI spec (remaps the non-standard /run/nvidia/driver paths back to standard in-container paths)
        │  containerd injects /dev/nvidia* and driver libraries per CDI
        ▼
Workload Pod (needs only resources.limits.nvidia.com/gpu: N; no privileged container)
```

At the same time, the device plugin advertises the node's GPU count as the `nvidia.com/gpu` resource, and the kubelet schedules against it. **The workload side only declares a resource count — all injection happens automatically** — which is the minimal success criterion for a deployment (the `01-gpu-alloc-*.yaml` smoke-test pods in each directory verify exactly this chain).

### 2.3 Other Frequently Seen Concepts

- **CDI (Container Device Interface)**: an OCI-standard device injection mechanism. In the driver-container model, the CDI spec remaps driver paths published inside the container back to their standard locations, so pods never see non-standard paths like `/run/nvidia/driver`.
- **MIG (Multi-Instance GPU)**: hardware-level GPU partitioning that splits one GPU into fully isolated instances, each with its own guaranteed memory, SMs, and device node. The H100's `3g.40gb` profile splits a single card into two 40 GB instances. MIG is the only mechanism that provides **hard isolation** on a single GPU — good fit for multi-tenant inference; switching profiles requires a GPU reboot.
- **GPUDirect RDMA**: lets RDMA NICs read/write GPU memory directly, bypassing the CPU and system memory. There are two kernel paths, each covered in depth under `advance/`:
  - **`nvidia_peermem`** (`nvidia_peermem.md`): the legacy path — the driver registers a peer memory client with `ib_core`, and **it is only complete when linked against the host's MOFED**, so it must be rebuilt at runtime inside the driver container.
  - **DMA-BUF** (`DMA-BUF.md`): the newer path — the GPU driver exports GPU memory as a dma-buf, which the RDMA stack imports via `ibv_reg_dmabuf_mr`, with no coupling between driver and OFED builds.
- **persistence mode**: keeps the GPU resident (its kernel-module state is not torn down when the last client disconnects). This repository's driver script uses `--no-persistence-mode`; a controlled experiment in `advance/persistence.md` compares the effect of off vs. on on CUDA initialization latency and `dcgmi diag`.
- **Evidence markers** (used throughout `advance/`): **measured** = executed on the cluster with observed results; **source-code** = verified against the driver source or chart; **official** = NVIDIA/Linux public documentation; **◐** = from search-result summaries or third-party articles only, not checked page by page; anything without evidence is written as **"unverified"**.

---

<a id="s3"></a>

## 3. Repository Layout

```
gpu-operator/
├── README.md            ← this file (English)
├── README-CN.md         ← Chinese version of this README
├── LICENSE
│
├── node/                # [VM Usage Guides] guest-VM perspective: what you get, how to verify, how to use
│   ├── b300x8-vm.md / .en.md      # B300×8: 8 full passthrough cards + NVLink5 + 16×400G RoCE
│   └── mi350x8-vm.md / .en.md     # MI350X×8: the AMD counterpart
│
├── image/               # [Image Build Guides] building the GPU software stack on a bare Droplet (root, hands-on)
│   ├── h200x1-image-build.md / .en.md    # Single H200: driver 580 + CUDA 13.0 + DCGM
│   └── b300x8-image-build.md / .en.md    # B300×8: adds DOCA 2.9.3, Fabric Manager, RoCE
│
├── basic/               # [GPU Operator · single-GPU intro] DOKS + self-built driver image
│   ├── basic-cn.md                  # Main document (Chinese): build driver image → create cluster → helm deploy → verify → workload validation
│   ├── Dockerfile / Dockerfile.cn   # Driver image build files (English / Chinese comments)
│   ├── nvidia-driver / nvidia-driver.cn   # Driver container entrypoint scripts (English / Chinese comments)
│   ├── 01-gpu-alloc-1.yaml          # Minimal smoke test: 1 GPU, verifies device plugin + CDI injection
│   └── qwen3-8b-2.yaml              # Workload validation: vLLM + Qwen3-8B (2 replicas)
│
├── mig/                 # [GPU Operator · MIG partitioning] English + Chinese
│   ├── mig.md / mig-cn.md           # Split each H100 into 2×3g.40gb; 4 vLLM replicas, one per MIG instance
│   └── qwen3-8b-4.yaml              # 4-replica inference StatefulSet
│
└── advance/             # [GPU Operator · multi-GPU + RDMA] B300×8, the most complex path
    ├── advance.md                   # Main document: NVSwitch/NVLink5 + reusing host MOFED + runtime peermem rebuild
    ├── nvidia_peermem.md            # Deep dive: the legacy GPUDirect RDMA path
    ├── DMA-BUF.md                   # Deep dive: the new GPUDirect RDMA path
    ├── persistence.md               # Deep dive: persistence mode, with controlled experiments
    ├── Dockerfile / Dockerfile.cn   # Driver image (adds RDMA/peermem handling vs. basic)
    ├── nvidia-driver / nvidia-driver.cn   # Driver container scripts (add NVSwitch and MOFED logic)
    └── 01-gpu-alloc-8.yaml          # Smoke test: 8 GPUs + NVLink topology verification
```

**How the two threads relate**: `node/` and `image/` are single-VM-granularity knowledge (no K8s involved); `basic/`, `mig/`, and `advance/` are K8s-cluster-granularity GPU Operator deployments. The three operator documents share the same methodology (self-built driver image + Ready-mode-style deployment) and form one topic graded by hardware complexity.

---

<a id="s4"></a>

## 4. Reading Guide

Pick an entry point based on your situation:

| Situation | Suggested path |
|---|---|
| First time using GPUs on K8s | `basic/basic-cn.md` (follow §1–5) → read `mig/mig.md` if you hit MIG needs → `advance/advance.md` for multi-GPU/RDMA |
| Concepts only, no deployment | Read §2 of this README, then the "Conclusions at a Glance" and each chapter's "key points" section in `advance/advance.md` |
| Debugging GPUDirect RDMA | `advance/nvidia_peermem.md` + `advance/DMA-BUF.md` (paired docs; their §5/§10 compare the two paths) |
| Handed a GPU VM | The matching guide in `node/`: §1 spec overview → §2 boot-time self-check → §3 per-resource sections as needed |
| Building a GPU image | The matching guide in `image/` (run as root; commands are copy-paste ready) |

**Conventions**:

- Naming `.en.md` / `-cn.md`: English / Chinese versions of the same document (the main documents in `basic/` and `advance/` currently exist only in Chinese; for script files, `.cn` is the Chinese-commented variant).
- The `image/` and `node/` documents target **standalone VMs** (Droplets); `basic/`, `mig/`, and `advance/` target **DOKS clusters** whose nodes use bare Debian 13 base images — the two are not interchangeable.
- The "environment & key versions" table at the top of each document is a snapshot of that document's test environment; **the software stack evolves over time — trust the output of commands on your own machine**.

---

<a id="s5"></a>

## 5. Environment Versions

| Topic | Cluster / machine | Nodes | GPU Operator | Driver | Other key versions |
|---|---|---|---|---|---|
| basic | `rs-nyc2-operator-basic` (nyc2) | 2× single H100 (Debian 13, kernel 6.12.94+deb13) | v26.7.0 | 590.48.01 | K8s 1.36.0-do.2, CUDA base image 13.0.1 |
| mig | `rs-nyc2-operator` (nyc2) | 2× single H100 | v26.7.0 | 590.48.01 | MIG `3g.40gb`×2/card, vLLM v0.21.0 |
| advance | `rs-mkc1-operator-advance` (mkc1) | 1× B300×8 (Debian 13, kernel 6.12.94) | v26.7.0 | 590.48.01 | Host-preinstalled OFED 26.01, NVSwitch + NVLink5 + RoCE |
| image / node (H200) | Droplet (bare VM) | Single H200, Ubuntu 24.04 | — (not K8s) | 580.178.04 | CUDA 13.0, DCGM 4.7.0 |
| image / node (B300) | Droplet (bare VM) | B300×8, Ubuntu 24.04 | — (not K8s) | 580 series | DOCA 2.9.3, CUDA 13.1, Fabric Manager |
