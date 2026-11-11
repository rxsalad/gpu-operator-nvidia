# GPU Operator 实践知识库

本仓库是一组 GPU 基础设施的实操文档，包含两条相对独立的主线：

1. **GPU 虚拟机（Droplet）**：拿到一台 GPU 虚拟机时"我得到了什么、怎么验证、怎么用"（`node/`），以及从零制作 GPU 镜像的过程（`image/`）。
2. **Kubernetes 上的 GPU Operator**：在 DigitalOcean Kubernetes（DOKS）集群上，用**自建驱动容器镜像**部署 NVIDIA GPU Operator 的完整过程——单卡（`basic/`）、MIG 切分（`mig/`）、8 卡 + NVSwitch + RDMA（`advance/`）。

所有文档均基于实测集群逐步执行并验证过，并保留实测日期与环境版本；命令可直接复制。文档中**没有证据的结论一律写"未验证"**，推断与实测会分开标注（`advance/` 下有完整的证据标记体系：实测 / 源码 / 官方 / ◐ / 未验证）。

## 目录

- [1. GPU Operator 是什么](#1-gpu-operator-是什么)
- [2. 核心概念](#2-核心概念)
- [3. 目录结构](#3-目录结构)
- [4. 阅读建议](#4-阅读建议)
- [5. 环境版本一览](#5-环境版本一览)

---

<a id="s1"></a>

## 1. GPU Operator 是什么

NVIDIA GPU Operator 是一个 Kubernetes Operator，负责把 GPU 运行所需的**整个软件栈**（驱动、容器工具链、设备插件、监控、验证等）以声明式方式部署到集群节点上，并持续保证它们处于期望状态。

传统做法是在每台宿主机上手工装 NVIDIA 驱动，节点一多就有三个问题：驱动版本和内核版本耦合，节点扩容/内核升级时要逐台重做；驱动坏了要人工登机器修；GPU 节点和 CPU 节点的基础镜像必须分开维护。GPU Operator 把这些都收敛到集群控制面：**GPU 节点和 CPU 节点可以共用同一个不带任何 NVIDIA 软件的裸镜像**，装什么、何时装、坏了怎么恢复都由 Operator 管理。

本仓库采用的是其中的 **"驱动容器"模型**（GPU Operator 的 Ready mode 思路）：

- 驱动不装在宿主机上，而是由 `nvidia-driver-daemonset` 在**容器内**完成内核模块的编译、加载，并把驱动根文件系统发布到宿主机的 `/run/nvidia/driver`。
- 容器内的工作负载通过 **CDI**（Container Device Interface）看到标准路径的驱动库和 `/dev/nvidia*` 设备节点，感知不到驱动实际住在容器里。
- 因此宿主机永远是"干净"的：没有 NVIDIA 软件、不需要按节点装驱动，换驱动版本 = 换驱动镜像 tag。

> 与 NVIDIA 官方 `gpu-driver-container` 的一个主要差异：官方在**运行时**编译内核模块（不绑定内核版本），本仓库在**构建时**预编译（Dockerfile 里用 DKMS 针对固定内核编译）。构建时预编译让节点启动更快，代价是驱动镜像与内核版本绑定（见 `advance/advance.md` §6.2 的上游对比）。

---

<a id="s2"></a>

## 2. 核心概念

### 2.1 组件一览

GPU Operator 通过 Helm 部署后，集群里会出现这些组件（本仓库实际使用的部分）：

| 组件 | 形态 | 作用 |
|---|---|---|
| **GPU Operator**（controller） | Deployment | 控制面，读取 `ClusterPolicy` CR，驱动下面所有组件的部署与状态收敛 |
| **ClusterPolicy** | 自定义资源 | 声明集群期望的 GPU 软件栈状态；`state=ready` 表示全部组件就绪 |
| **driver**（`nvidia-driver-daemonset`） | DaemonSet（仅 GPU 节点） | 在容器内编译/加载内核模块，发布驱动根文件系统；本仓库使用自建驱动镜像 |
| **container toolkit**（`nvidia-container-toolkit-daemonset`） | DaemonSet | 生成 CDI spec、注册 containerd runtime；容器内 GPU 可见性的关键一环 |
| **device plugin**（`nvidia-device-plugin-daemonset`） | DaemonSet | 向 kubelet 注册 `nvidia.com/gpu` 资源，工作负载按卡数申请 |
| **gpu-feature-discovery**（GFD） | DaemonSet | 扫描 GPU 型号/特性，给节点打 `nvidia.com/gpu.*` 标签 |
| **node-feature-discovery**（NFD） | DaemonSet | 扫描节点硬件/内核/OS 特征打标签；**Operator 靠 NFD 的 OS 标签推导驱动镜像的 OS 后缀**，所以必须启用 |
| **DCGM**（`nvidia-dcgm`） | DaemonSet | Data Center GPU Manager hostengine，GPU 遥测与诊断（`dcgmi` 在里面） |
| **dcgm-exporter** | DaemonSet | 把 DCGM 指标暴露为 Prometheus 格式 |
| **validator**（`nvidia-operator-validator` / `nvidia-cuda-validator`） | Job | 部署后自检：环境校验 + 真实跑一次 CUDA 负载 |
| **MIG Manager**（`nvidia-mig-manager`） | DaemonSet（按需） | 按节点标签把 GPU 切分成 MIG 实例、生成对应 CDI spec、重报资源（见 `mig/`） |

### 2.2 一张 GPU 是怎么到 Pod 里的

```
驱动容器编译/加载内核模块
        │  发布根文件系统
        ▼
/run/nvidia/driver（宿主机上的驱动）
        │  toolkit 读取并生成
        ▼
CDI spec（把 /run/nvidia/driver 下的非标准路径 remap 回容器内标准路径）
        │  containerd 按 CDI 注入 /dev/nvidia* 与驱动库
        ▼
工作负载 Pod（只需 resources.limits.nvidia.com/gpu: N，无需特权容器）
```

同时，device plugin 把节点上的 GPU 数量注册为 `nvidia.com/gpu` 资源，kubelet 按此调度。**工作负载侧只声明资源数量，剩下的注入全部自动完成**——这是验证部署是否成功的最小判据（各目录里的 `01-gpu-alloc-*.yaml` 冒烟测试 Pod 就是在验证这条链路）。

### 2.3 其他高频概念

- **CDI（Container Device Interface）**：OCI 标准的设备注入机制。驱动容器方案里，CDI spec 负责把容器内发布的驱动路径 remap 回标准路径，Pod 内部看不到 `/run/nvidia/driver` 这种非标准路径。
- **MIG（Multi-Instance GPU）**：硬件级 GPU 切分，把一块 GPU 分成多个相互完全隔离的实例（各自独立的显存、SM、设备节点）。H100 的 `3g.40gb` profile 可把单卡切成 2 个 40GB 实例。MIG 是单卡上唯一提供**硬隔离**的机制，适合多租户推理；切换 profile 需要 GPU 重启。
- **GPUDirect RDMA**：让 RDMA 网卡直接读写 GPU 显存，绕过 CPU 与主存。有两条内核路径，`advance/` 下各有一篇详解：
  - **`nvidia_peermem`**（`nvidia_peermem.md`）：旧路径，驱动向 `ib_core` 注册 peer memory client，**必须链接宿主机 MOFED 才完整**，所以要在驱动容器运行时重建。
  - **DMA-BUF**（`DMA-BUF.md`）：新路径，GPU 驱动把显存导出为 dma-buf，RDMA 栈通过 `ibv_reg_dmabuf_mr` 导入，不依赖驱动与 OFED 的耦合。
- **persistence mode**：让 GPU 常驻（内核模块状态不随最后一个客户端断开而被拆掉）。本仓库的驱动脚本用了 `--no-persistence-mode`，关闭与开启对 CUDA 初始化耗时和 `dcgmi diag` 的影响有对照实验（`advance/persistence.md`）。
- **证据标记**（`advance/` 各文档通用）：**实测** = 在集群上亲自执行并看到结果；**源码** = 对照驱动源码或 chart；**官方** = NVIDIA/Linux 等公开文档；**◐** = 只来自搜索结果摘要或第三方文章，未逐页核对；没有证据的写"未验证"。

---

<a id="s3"></a>

## 3. 目录结构

```
gpu-operator/
├── README.md            ← 英文版
├── README-CN.md         ← 本文件(中文版)
├── LICENSE
│
├── node/                # 【虚拟机使用指南】Guest 用户视角：拿到什么、怎么验证、怎么用
│   ├── b300x8-vm.md / .en.md      # B300×8：8 卡整卡直通 + NVLink5 + 16×400G RoCE
│   └── mi350x8-vm.md / .en.md     # MI350X×8：AMD 对应机型
│
├── image/               # 【镜像制作指南】在裸 Droplet 上从零装 GPU 软件栈（root 实操）
│   ├── h200x1-image-build.md / .en.md    # 单 H200：驱动 580 + CUDA 13.0 + DCGM
│   └── b300x8-image-build.md / .en.md    # B300×8：额外含 DOCA 2.9.3、Fabric Manager、RoCE
│
├── basic/               # 【GPU Operator · 单卡入门】DOKS + 自建驱动镜像
│   ├── basic-cn.md                  # 主文档（中文）：构建驱动镜像 → 建集群 → helm 部署 → 验证 → 业务验证
│   ├── Dockerfile / Dockerfile.cn   # 驱动镜像构建文件（英文 / 中文注释）
│   ├── nvidia-driver / nvidia-driver.cn   # 驱动容器 entrypoint 脚本（英文 / 中文注释）
│   ├── 01-gpu-alloc-1.yaml          # 最小冒烟测试：1 卡，验证 device plugin + CDI 注入
│   └── qwen3-8b-2.yaml              # 业务验证：vLLM + Qwen3-8B（2 副本）
│
├── mig/                 # 【GPU Operator · MIG 切分】中英对照
│   ├── mig.md / mig-cn.md           # H100 切 2×3g.40gb，4 副本 vLLM 各占一个 MIG 实例
│   └── qwen3-8b-4.yaml              # 4 副本推理 StatefulSet
│
└── advance/             # 【GPU Operator · 多卡 + RDMA】B300×8，最复杂的路径
    ├── advance.md                   # 主文档：NVSwitch/NVLink5 + 借用宿主机 MOFED + 运行时重建 peermem
    ├── nvidia_peermem.md            # 专题：GPUDirect RDMA 旧路径
    ├── DMA-BUF.md                   # 专题：GPUDirect RDMA 新路径
    ├── persistence.md               # 专题：persistence mode 对照实验
    ├── Dockerfile / Dockerfile.cn   # 驱动镜像（比 basic 多 RDMA/peermem 处理）
    ├── nvidia-driver / nvidia-driver.cn   # 驱动容器脚本（多 NVSwitch、MOFED 逻辑）
    └── 01-gpu-alloc-8.yaml          # 冒烟测试：8 卡 + NVLink topo 验证
```

**两条主线的关系**：`node/` 与 `image/` 是单台虚拟机粒度的知识（不依赖 K8s），`basic/`、`mig/`、`advance/` 是 K8s 集群粒度的 GPU Operator 部署。三篇 Operator 文档共享同一套方法论（自建驱动镜像 + Ready mode 式部署），是同一个主题按硬件复杂度递进。

---

<a id="s4"></a>

## 4. 阅读建议

按你的场景选起点：

| 场景 | 建议路径 |
|---|---|
| 第一次在 K8s 上用 GPU | `basic/basic-cn.md`（§1–5 照做即可）→ 遇到 MIG 需求读 `mig/mig.md` → 多卡/RDMA 读 `advance/advance.md` |
| 只想要概念，不部署 | 读本文件 §2，再看 `advance/advance.md` 的"结论速览"与各章开头的"本章关键知识点" |
| 排查 GPUDirect RDMA | `advance/nvidia_peermem.md` + `advance/DMA-BUF.md`（两篇互为对照，第 5/10 章专门做了路径对比） |
| 拿到一台 GPU 虚拟机 | `node/` 对应机型指南：§1 规格一览 → §2 开机自检 → §3 按需读资源小节 |
| 制作 GPU 镜像 | `image/` 对应机型指南（全文以 root 执行，命令可直接复制） |

**约定**：

- 命名 `.en.md` / `-cn.md`：同文档的英文 / 中文版（`basic/` 与 `advance/` 的主文档目前只有中文，脚本类文件 `.cn` 为中文注释版）。
- `image/` 与 `node/` 的文档面向**独立虚拟机**（Droplet）；`basic/`、`mig/`、`advance/` 面向 **DOKS 集群**，节点基础镜像是 Debian 13 裸镜像，两者不通用。
- 各文档开头的"环境与关键版本"表是该篇实测环境的快照；**软件栈随时间演进，一切以你机器上命令的输出为准**。

---

<a id="s5"></a>

## 5. 环境版本一览

| 主题 | 集群 / 机器 | 节点 | GPU Operator | 驱动 | 其他关键版本 |
|---|---|---|---|---|---|
| basic | `rs-nyc2-operator-basic`（nyc2） | 2× 单卡 H100（Debian 13，内核 6.12.94+deb13） | v26.7.0 | 590.48.01 | K8s 1.36.0-do.2，CUDA 基础镜像 13.0.1 |
| mig | `rs-nyc2-operator`（nyc2） | 2× 单卡 H100 | v26.7.0 | 590.48.01 | MIG `3g.40gb`×2/卡，vLLM v0.21.0 |
| advance | `rs-mkc1-operator-advance`（mkc1） | 1× B300×8（Debian 13，内核 6.12.94） | v26.7.0 | 590.48.01 | 节点预装 OFED 26.01，NVSwitch + NVLink5 + RoCE |
| image / node（H200） | Droplet（裸 VM） | 单 H200，Ubuntu 24.04 | —（非 K8s） | 580.178.04 | CUDA 13.0，DCGM 4.7.0 |
| image / node（B300） | Droplet（裸 VM） | B300×8，Ubuntu 24.04 | —（非 K8s） | 580 系列 | DOCA 2.9.3，CUDA 13.1，Fabric Manager |
