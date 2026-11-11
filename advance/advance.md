<a id="top"></a>

# NVIDIA GPU Operator - 多 GPU 节点及 RDMA（DOKS + 自建驱动镜像）

## 相关连接

- [DOKS GPU Operator](https://github.com/DO-FDE/doks-gpu-operator)

- [NVIDIA GPU Operator](https://github.com/NVIDIA/gpu-operator)

- [NVIDIA GPU Driver Container](https://github.com/NVIDIA/gpu-driver-container)

- [Docker Hub: richardxgf/nvidia-driver](https://hub.docker.com/repository/docker/richardxgf/nvidia-driver/general)

## 本文简介

本文记录在 DigitalOcean Kubernetes（DOKS）上，用**自建驱动容器镜像**部署 NVIDIA GPU Operator 的完整过程，对象是 **B300×8 多 GPU 节点**（NVSwitch/NVLink 5 加 RoCE/RDMA）。GPU 节点使用不带任何 NVIDIA 软件的 Debian 13 裸镜像，驱动不装在宿主机上，由 Operator 的 `nvidia-driver-daemonset` 在容器里编译、加载并发布。

整个流程四步：**构建驱动镜像 → 创建集群 → helm 部署 Operator → 验证**。与单卡节点相比，多出来的复杂度集中在三块，也是全文的主线：

- **Fabric Manager 与 nvlsm：** 管理 NVSwitch（NVL5+ 要先起 `nvlsm`）。
- **宿主机 MOFED：** RDMA 栈由 DigitalOcean 预装在节点镜像里，不是我们装的，驱动镜像要在运行时借用它。
- **`nvidia-peermem`：** GPUDirect RDMA 的桥接模块，必须链接宿主机 MOFED 才完整，所以要在运行时重建。

每个安装章节开头有一节**本章关键知识点**，先读它就能抓住要点，后面是步骤和实测依据。

> **本文状态：** 第 2–5 章已在 `rs-mkc1-operator-advance`（1 个 B300×8 节点）上实际执行并验证；尚未验证的事项集中在 [6.3](#ch6-todo)。
>
> **证据标记：** **实测** = 在本集群上亲自执行并看到结果；**源码** = 对照 `v26.7.0` 的源码或 chart；**推断** = 由实测或代码推出但没有直接验证；没有证据的写"未验证"。

<a id="summary"></a>

## 结论速览

- **部署成功：** 从 `helm install` 到 `nvidia-cuda-validator` 通过约 3 分 18 秒；驱动 Pod 2/2、0 次重启，ClusterPolicy 为 `ready`。
- **8 张 B300 全部可用：** `nvidia.com/gpu` 上报为 8，任意两卡 `NV18`、每卡 18 条 NVLink，Fabric Manager 状态 `Completed`；非特权的 8 卡工作负载 Pod 能看到全部 GPU。
- **peermem 对着宿主机 MOFED（OFED 26.01）运行时重建并加载成功**，宿主机上 `ib_uverbs` 已在使用它；GPUDirect RDMA 的实际带宽未验证。
- **两处需要留意：** 驱动脚本用了 `--no-persistence-mode`，persistence mode 保持关闭（`dcgmi diag -r 1` 报 Fail，无其他持有者时 CUDA 初始化慢约 18 秒，已有对照实验，见 [persistence.md](persistence.md)）；peermem 的 sidecar 首次加载有一条无害的告警。
- **GPUDirect RDMA 的另一条路径（DMA-BUF）：** GPU 驱动可以把显存导出成 dma-buf（实测，导出名 `nv_dmabuf`），宿主机 RDMA 栈具备导入接口；端到端注册和 NCCL 未验证（见 [DMA-BUF.md](DMA-BUF.md)，peermem 路径见 [nvidia_peermem.md](nvidia_peermem.md)）。
- **与 NVIDIA 官方驱动容器的最大差异：** 官方在运行时编译、不绑定内核；本文在构建时预编译、绑定内核（见 [6.2](#ch6-upstream)）。

**环境与关键版本**

| 项 | 值 |
|---|---|
| 集群 | `rs-mkc1-operator-advance`，mkc1，K8s `1.36.0-do.2` |
| GPU 节点 | 1 × `gpu-b300x8-2304gb-lc-fabric-contracted`（8×B300 SXM6），224 个 CPU，约 3.4 TiB 内存 |
| CPU 节点 | 1 × `s-4vcpu-16gb-320gb-intel` |
| 节点系统 | Debian 13 (trixie)，内核 `6.12.94+deb13-amd64`，containerd 2.2.3 |
| 节点预装 RDMA 栈 | OFED 26.01（DOCA 3.3.0），DigitalOcean 管理 |
| NVIDIA 驱动 | `590.48.01`（开源内核模块，DKMS），CUDA 13.1 |
| GPU Operator | chart `v26.7.0` |
| 驱动镜像 | `docker.io/richardxgf/nvidia-driver:590.48.01-v11-k61294-debian13`（已推送 Docker Hub） |

**本目录文件**

| 文件 | 作用 |
|---|---|
| [Dockerfile](Dockerfile) | B300 驱动镜像构建文件 |
| [Dockerfile.cn](Dockerfile.cn) | `Dockerfile` 的中文注释版（指令与原文件逐行一致，只有注释不同） |
| [nvidia-driver](nvidia-driver) | 驱动容器的 entrypoint 脚本，含 `init`、`reload_nvidia_peermem`、`probe_nvidia_peermem` 三个子命令 |
| [nvidia-driver.cn](nvidia-driver.cn) | `nvidia-driver` 的中文注释版（代码与原文件逐行一致，只有注释不同；日志文本保持英文原样） |
| [01-gpu-alloc-8.yaml](01-gpu-alloc-8.yaml) | 8 卡冒烟测试 Pod（第 5 章第 11 项） |
| [nvidia_peermem.md](nvidia_peermem.md) | `nvidia_peermem` 模块详解：概念、与周边组件的关系、编译依赖、如何查看与排障 |
| [DMA-BUF.md](DMA-BUF.md) | DMA-BUF 详解：概念、产业标准与接口、各厂家支持情况、在本节点上的实测 |
| [persistence.md](persistence.md) | persistence mode 与 `nvidia-persistenced` 详解：概念、官方说法、与上游的差异、对照实验、查看与排障 |

## 目录

| 章节 | 内容 |
|---|---|
| [1. 总览](#ch1) | 谁负责什么、组件如何配合 |
| [2. 制作驱动镜像](#ch2) | 构建命令、Dockerfile、20 个驱动包、构建结果、peermem 与 MOFED、`nvidia-driver` 脚本 |
| [3. 创建 DOKS 集群](#ch3) | `doctl` 命令、集群初始状态 |
| [4. 部署 GPU Operator](#ch4) | helm 命令、参数说明、RDMA 参数的实际效果、节点前提 |
| [5. 部署后验证](#ch5) | 14 项检查：Pod、驱动日志、peermem、8 卡、NVLink、资源上报、DCGM、8 卡工作负载、persistence 对照实验、宿主机视角验证 |
| [6. 已知问题与后续](#ch6) | 已知问题表、与官方驱动容器的差异、未验证事项 |
| [附录 A](#appendix-a) | 最短复现路径：从建集群到验证的命令清单 |
| [附录 B](#appendix-b) | 原始输出：Pod 完整列表、`kubectl get all -A` |

---

<a id="ch1"></a>

## 1. 总览

[↑ 返回顶部](#top)

### 1.1 谁负责什么

GPU Operator Ready 模式下，GPU 节点用和 CPU 节点相同的基础镜像，没有 NVIDIA 驱动。责任分界如下（"实测"列是在 GPU 节点上 SSH 核对的结果）：

| 组件 | 谁提供 | 实测 |
|---|---|---|
| 节点 OS、内核、kubelet、containerd | DigitalOcean | Debian 13，内核 `6.12.94+deb13-amd64` |
| ConnectX 内核驱动、OFED/DOCA 用户态 | DigitalOcean，**预装** | `OFED-internal-26.01-1.0.0`，`doca-host 3.3.0`，`mlnx-ofed-kernel-dkms` 已安装；`mlx5_core`、`mlx5_ib`、`ib_uverbs` 已加载 |
| RDMA 设备插件 `rdma-shared-dp-ds` | DigitalOcean，**预装** | 上报 `rdma/fabric0`–`rdma/fabric15`，各 100 |
| NVIDIA 驱动（内核模块与用户态库）、GSP 固件、Fabric Manager、`nvlsm`、`nvidia-persistenced`、`nvidia-peermem` | **使用者**：自建驱动镜像，由驱动 Pod 加载 | 部署前节点上没有任何 `nvidia*` 模块、`/dev/nvidia*`、`nvidia-smi` |
| container toolkit、device plugin、DCGM、dcgm-exporter、GFD、NFD、validator | **使用者**：GPU Operator 用 NVIDIA 官方镜像部署 | 第 5 章 |

### 1.2 组件如何配合

```
helm install  →  gpu-operator（controller）  →  ClusterPolicy
                                                   │
        ┌──────────────────────────────────────────┘
        ▼
  nvidia-driver-daemonset（每个 GPU 节点一个，2 个容器）
    ├─ nvidia-driver-ctr   加载内核模块、发布固件、建设备节点、起 Fabric Manager 与 nvlsm、加载 peermem
    └─ nvidia-peermem-ctr  sidecar：peermem 的生命周期管理（driver.rdma.enabled=true 时才有）
        │  写出 .driver-ctr-ready
        ▼
  container-toolkit（生成 CDI spec）→ device-plugin（上报 nvidia.com/gpu）→ operator-validator
  gpu-feature-discovery、node-feature-discovery、nvidia-dcgm、nvidia-dcgm-exporter
```

驱动就绪是后续一切的前提：本集群实测驱动容器 21:54:54Z 就绪，`nvidia-cuda-validator` 21:56:27Z 通过。工作负载 Pod 只需要写 `resources.limits.nvidia.com/gpu`，设备由 CDI 注入，**不需要 `runtimeClassName`**（实测 8 卡 Pod 没有指定）。

---

<a id="ch2"></a>

## 2. 制作驱动镜像

[↑ 返回顶部](#top)

### 本章关键知识点

1. **镜像只匹配一个内核。** DKMS 模块在构建时为 `TARGET_KERNEL` 预编译，节点内核不同驱动 Pod 就起不来；tag 里编码内核号（`k61294`），`TARGET_KERNEL` 直接从集群读取，不要手填。
2. **不装 `nvidia-open` 元包，手选 20 个包并逐个锁版本。** 避免拉入显示栈，也避免 apt 把传递依赖解析成更新的驱动版本。`nvlsm` 的版本独立于驱动。
3. **peermem 在镜像里是不完整的。** 构建环境没有 MOFED，预编译出的 `nvidia-peermem.ko` 没有 `ib_uverbs` 依赖，必须在节点上对着宿主机 MOFED 重建。
4. **固件要先暂存再发布。** Operator 会用 hostPath 覆盖 `/lib/firmware`，所以固件放在 `/opt/nvidia-firmware`，脚本运行时再发布，并且必须在 `modprobe nvidia` 之前完成。
5. **Fabric Manager 要先起 `nvlsm`。** B300（NVL5+）不能直接起 `nv-fabricmanager`，由上游脚本 `nvidia-fabricmanager-start.sh` 通过 `lspci` 加 `ibstat` 找到管理口 GUID，再依次启动两者。
6. **脚本对 B300 的假设写死，违反即 fatal。** 恰好 8 张 GPU、必须有 MOFED、必须有 Fabric Manager、必须能加载 peermem；不降级，让问题尽早暴露。
7. **脚本启动 `nvidia-persistenced` 时带了 `--no-persistence-mode`。** 这让守护进程不持有 GPU 设备文件、persistence mode 保持关闭，影响见 [persistence.md](persistence.md)。
8. **与官方驱动容器的取舍不同。** 官方在运行时用 `.run` 安装器按当前内核编译，同一镜像可跑不同内核；本文在构建时预编译，换来启动快，代价是内核绑定。差异清单见 [6.2](#ch6-upstream)。

<a id="ch2-build"></a>

### 2.1 构建与推送

```bash
$ docker build \
  --build-arg TARGET_KERNEL=6.12.94+deb13-amd64 \
  --build-arg TARGET_KERNEL_PKG_VER=6.12.94-1 \
  -t richardxgf/nvidia-driver:590.48.01-v11-k61294-debian13 .

$ docker push richardxgf/nvidia-driver:590.48.01-v11-k61294-debian13
```

**实测：** 构建退出码 0；`docker buildx imagetools inspect` 查到 Docker Hub 上该 tag 的 index digest 是 `sha256:457b7fa5221ddee4ce43ff9bfd025ed688ff1353a1b7b958ba9aa7af4cc9557c`，与 nuc 本地镜像的 RepoDigest 一致，即线上就是这份构建。

**参数从集群推导：**

```bash
$ kubectl get nodes -l doks.digitalocean.com/gpu-brand=nvidia \
    -o jsonpath='{.items[0].status.nodeInfo.kernelVersion}'
6.12.94+deb13-amd64
```

`kubectl get nodes -o wide` 显示的 `6.12.94+deb13-amd64 (amd64)` 里，` (amd64)` 是显示附加的，jsonpath 取到的值没有它。由它推导另外两个值：

| 值 | 推导 | 结果 |
|---|---|---|
| `TARGET_KERNEL_PKG_VER` | 内核号去掉 `+deb13-amd64`，加 Debian 修订号 `-1` | `6.12.94-1` |
| tag 里的内核号 | 去掉 `+` 之后的部分，去掉 `.`，加前缀 `k` | `k61294` |

`-1` 是按 Debian 打包习惯的推导，构建时 `apt` 会校验；构建通过说明 `linux-headers-6.12.94+deb13-amd64=6.12.94-1` 存在。

**有多个 GPU 节点时：** 上面的命令只取第一个 GPU 节点（`.items[0]`）。构建前要确认所有 GPU 节点内核一致，否则镜像只匹配其中一部分，不匹配的节点驱动 Pod 起不来（`no kernel headers`），表现为"只有一部分 GPU 可用"：

```bash
$ kubectl get nodes -l doks.digitalocean.com/gpu-brand=nvidia \
    -o custom-columns=NAME:.metadata.name,KERNEL:.status.nodeInfo.kernelVersion
NAME                 KERNEL
b300x8-pool-3o8fhq   6.12.94+deb13-amd64
```

本集群只有一个 GPU 节点，命令实测可用。

**镜像 tag 的结构：**

```
590.48.01  -  v11  -  k61294  -  debian13
│             │       │          │
│             │       │          OS 后缀（Operator 运行时追加，helm 的 driver.version 不要带）
│             │       目标内核（6.12.94 → k61294）
│             构建配方版本 IMAGE_REV（Dockerfile 或 nvidia-driver 改动都应 bump）
NVIDIA 驱动版本
```

三个维度独立变化：换驱动改 `DRIVER_VERSION`；改 Dockerfile 或脚本改 `IMAGE_REV`；节点内核变了改 `TARGET_KERNEL`。

### 2.2 [Dockerfile](Dockerfile) 做了什么

| 步骤 | 内容 | 为什么 |
|---|---|---|
| 构建参数 | `DRIVER_VERSION=590.48.01`、`TARGET_KERNEL`、`TARGET_KERNEL_PKG_VER`、`NVLSM_VERSION=2025.10.12-1` | `nvlsm` 版本独立于驱动，单独锁定以保证可复现 |
| 系统工具 | `build-essential`、`dkms`、`kmod`、`libelf-dev`、`pkg-config`、`pciutils`、`procps`、`infiniband-diags` | DKMS 编译与模块管理；`lspci`（`pciutils`）和 `ibstat`（`infiniband-diags`）是 `nvidia-fabricmanager-start.sh` 要用的 |
| 内核头文件 | 只装 `linux-headers-${TARGET_KERNEL}=${TARGET_KERNEL_PKG_VER}` | DKMS 会为每个有头文件的内核编译，装 `linux-headers-amd64` 会拉入别的内核 |
| CUDA 仓库 | 下载 `cuda-keyring_1.1-1_all.deb`，SHA256 校验后 `dpkg -i` | keyring 是信任锚点，签名校验之前只能靠哈希。Dockerfile 注释：debian13 仓库的密钥自签名是 SHA-256，Debian 13 的 apt 接受，所以不再需要 `[trusted=yes]` |
| 驱动包 | 20 个包逐个锁定版本（见 [2.3](#ch2-pkgs)） | 绕过 `nvidia-open` 元包，只装计算与 B300 需要的子集 |
| 验证 DKMS | `ls -la /lib/modules/${TARGET_KERNEL}/updates/dkms/` | 构建期确认模块已为目标内核编出 |
| 暂存固件 | `/lib/firmware/nvidia` → `/opt/nvidia-firmware/` | Operator 会用 hostPath 覆盖 `/lib/firmware` |
| 提取 `nvidia-smi` | `apt-get download nvidia-driver-cuda`，只取 `nvidia-smi` 和 `nvidia-debugdump` | 该包的依赖链会拉入显示栈 |
| 入口 | `ENTRYPOINT ["/usr/local/bin/nvidia-driver","init"]`，`ENV NVIDIA_VISIBLE_DEVICES=void` | 容器启动即执行 `init`；`void` 让 container toolkit 不要把 GPU 挂进驱动容器本身 |

**内核头文件的三层防护。** DKMS 为每个有头文件的内核编译，头文件不对镜像就没用，所以有三道检查：

1. 构建参数从活节点读取内核（见 [2.1](#ch2-build)），不靠猜；
2. Dockerfile 里装不上 `linux-headers-${TARGET_KERNEL}` 就构建失败，不会产出坏镜像；
3. `nvidia-driver` 运行时再检查 `/lib/modules/<内核>/build` 或 `/usr/src/linux-headers-<内核>`，找不到就 `fatal`。

构建失败是最好的失败方式：问题在 CI 里暴露，而不是节点上 GPU 消失之后。

**CUDA 仓库的信任链：**

```
SHA-256 哈希（Dockerfile 里硬编码）
  └─ 校验 cuda-keyring 这个 .deb 的完整性（此时还没有任何可用的 GPG 密钥）
       └─ dpkg -i 安装，得到 GPG 公钥和 apt 源配置
            └─ apt-get update，用公钥验证仓库签名
                 └─ apt-get install，逐个验证包签名
```

keyring 本身无法用 GPG 验证：它就是密钥的来源，所以只能靠哈希。用 `dpkg -i` 而不是 `apt-get install`，是因为 keyring 就在要配置的那个仓库里，仓库还没配好时 apt 找不到它。哈希写死的代价见 [6.1](#ch6) 的"keyring SHA256 硬编码"。

<a id="ch2-pkgs"></a>

### 2.3 20 个驱动包

全部锁定为 `590.48.01-1`（`590.48.01` 是 NVIDIA 上游版本，`-1` 是 Debian 打包修订号），只有 `nvlsm` 用 `2025.10.12-1`。

| 类别 | 包 |
|---|---|
| 内核模块 | `nvidia-kernel-open-dkms`（开源内核模块源码，安装时 DKMS 编译）、`nvidia-kernel-support` |
| 用户态库 | `libcuda1`、`libnvidia-ml1`、`libnvidia-cfg1`、`libnvidia-ptxjitcompiler1`、`libnvidia-gpucomp`、`libnvidia-nvvm4`、`libnvidia-allocator1`、`libnvidia-api1`、`libnvidia-sandboxutils`、`libnvidia-pkcs11-openssl3` |
| 工具与守护进程 | `nvidia-modprobe`、`nvidia-persistenced` |
| 固件 | `firmware-nvidia-gsp` |
| **多 GPU / B300 特有（5 个）** | `libnvidia-nscq`、`libnvidia-nvvm704`、`nvidia-fabricmanager`、`nvidia-imex`、`nvlsm` |

**实测：** 构建出的镜像里这 20 个包加 `infiniband-diags 56.1-1` 都已安装，版本均为 `590.48.01-1`，`nvlsm` 为 `2025.10.12-1`，内核头文件为 `6.12.94-1`。

**为什么要写 `-1`：** Debian 版本号是 `<上游版本>-<Debian 修订号>`，`-1` 表示 Debian 第 1 次打包这个上游版本，打包有问题重新打包时变成 `-2`、`-3`。apt 的 `包=版本` 要求完整匹配。**实测：** `apt-get install -s nvidia-modprobe=590.48.01` 报 `E: Version '590.48.01' for 'nvidia-modprobe' was not found`，写成 `=590.48.01-1` 才通过。

**为什么 `nvidia-kernel-support` 要单独锁定**（Dockerfile 注释）：`nvidia-kernel-open-dkms` 预依赖虚拟包 `nvidia-installer-cleanup`，而 `nvidia-kernel-support` 提供它。不锁的话，apt 会选最新的提供者（`610.x`），它又依赖版本匹配的 `nvidia-modprobe`，与其余版本锁冲突。

**为什么 `libnvidia-pkcs11-openssl3` 也显式列出：** 它被 `libcuda1` 以 `=` 严格依赖。Dockerfile 的做法是把所有要装的包都写进命令行并锁成同一个版本，这样 apt 不会为没出现在命令行里的传递依赖去选更新的驱动版本。构建通过；不列是否也能通过，没有单独验证。

**换版本前先确认仓库里有（实测，2026-10-04）：**

```bash
$ docker run --rm --entrypoint bash docker.io/richardxgf/nvidia-driver:590.48.01-v11-k61294-debian13 \
    -c 'apt-get update; apt-cache madison nvidia-kernel-open-dkms'
```

debian13 CUDA 仓库里 `nvidia-kernel-open-dkms` 当前有这些版本：`590.44.01-1`、`590.48.01-1`、`595.45.04-1`、`595.58.03-1`、`595.71.05-1`、`595.91.07-1`、`610.43.02-1`、`610.57.04-1`、`615.71.09-1`、`615.71.09-2`。

- **旧版本会被仓库清理：** `580.173.02` 不在其中（0 条匹配）。不能因为某个节点上跑过某个版本，就假设仓库里还有它。
- **版本号不连续：** `590.48.01` 之后直接是 `595.x`，换版本要先查，不能自己 +1 去猜。
- **20 个包要在同一个版本同时存在：** 对 `590.48.01-1` 抽查了 7 个包（`nvidia-kernel-open-dkms`、`nvidia-kernel-support`、`libcuda1`、`libnvidia-nscq`、`nvidia-fabricmanager`、`nvidia-imex`、`firmware-nvidia-gsp`），都存在。
- **`nvlsm` 的版本独立：** 仓库里有 `2025.06.10-1`、`2025.10.11-1`、`2025.10.12-1`（本文使用）、`2025.10.14-1`、`2025.12.211-1`。
- **同一版本还有闭源变体：** 仓库里 `nvidia-kernel-dkms` 也有 `590.48.01-1`；本镜像固定使用开源的 `nvidia-kernel-open-dkms`。

### 2.4 构建结果实测

镜像 **2.53GB**。DKMS 为 `6.12.94+deb13-amd64` 产出 5 个模块，镜像的 `/lib/modules` 下只有这一个内核，`dkms status` 为 `installed`：

| 模块 | 大小 | `depends` |
|---|---|---|
| `nvidia.ko.xz` | 9.5 MB | `drm` |
| `nvidia-uvm.ko.xz` | 624 KB | `nvidia` |
| `nvidia-modeset.ko.xz` | 789 KB | `video,nvidia` |
| `nvidia-drm.ko.xz` | 77 KB | `drm_kms_helper,drm,nvidia-modeset,drm_ttm_helper` |
| `nvidia-peermem.ko.xz` | **2.3 KB** | **（空）** |

| 其他检查 | 结果 |
|---|---|
| 固件 | `/opt/nvidia-firmware/nvidia/590.48.01/` 下有 `gsp_ga10x.bin`、`gsp_tu10x.bin` |
| Fabric Manager | `/usr/bin/nv-fabricmanager`、`/usr/bin/nvidia-fabricmanager-start.sh`，均来自 `nvidia-fabricmanager 590.48.01-1` 包（`dpkg -S` 实测） |
| `nvlsm` | `/opt/nvidia/nvlsm/sbin/nvlsm`（**不在** `/usr/bin`），与 `start.sh` 里写死的路径一致 |
| `nvidia-smi` | 存在；在没有 GPU 的 nuc 上直接运行会报无法与驱动通信，预期如此 |
| MOFED | `/usr/src` 下只有 `linux-headers-*`、`linux-kbuild-*`、`nvidia-590.48.01`，**没有** `ofa_kernel` |

预编译的 peermem 只有 2.3 KB，是一个**空壳**：构建环境里没有 MOFED，源码里的实现被整体编译掉，`init` 直接返回 `-EINVAL`（`depends` 为空），不能用于 GPUDirect RDMA，`modprobe` 会报 `Invalid argument`。判断依据和细节见 [nvidia_peermem.md 的 5.2](nvidia_peermem.md#s5)。

<a id="ch2-mofed"></a>

### 2.5 `nvidia-peermem` 与 MOFED：为什么要在运行时重建

> 模块本身的概念、依赖、编译细节、查看方法和排障见 [nvidia_peermem.md](nvidia_peermem.md)；本节只说明它对镜像和驱动脚本的影响。

`nvidia-peermem` 让 ConnectX 网卡直接读写 GPU 显存，多节点 NCCL 依赖它；单节点 8 卡走 NVSwitch，不受影响。它编译时需要 MOFED 的头文件和 `Module.symvers`（**源码已核实**）：找不到时，实现被整体编译掉，编出一个**空壳**；找到时才会链接 MOFED、依赖 `ib_uverbs`。而 MOFED 在这套方案里归 DigitalOcean 管（预装在节点镜像里，且与网卡固件版本绑定，**未验证**），CI 里构建镜像时看不到它，所以预编译的 peermem 不完整，必须到节点上重建：

```
Dockerfile 构建时                          nvidia-driver 运行时
─────────────────                          ────────────────────
DKMS 编出 peermem                          setup_mofed_symlink：
  找不到 MOFED                               ln -sfn /run/mellanox/drivers/usr/src/ofa_kernel-dkms /usr/src/ofa_kernel
  → depends 为空（空壳）                    peermem_has_mofed_linkage：
                                             modinfo 的 depends 里有没有 ib_uverbs？
                                           没有 → dkms remove + dkms install
                                             重编 nvidia、nvidia_uvm、nvidia_modeset、nvidia_drm、nvidia_peermem
                                           仍然没有 → fatal
```

`/run/mellanox/drivers/usr/src` 是 Operator 挂载宿主机 `/usr/src` 的位置：`driver.rdma.useHostMofed=true` 时，Operator 把卷 `mlnx-ofed-usr-src` 的 hostPath 改成 `/usr/src`（**源码**，见 [4.3](#ch4-rdma)）。

**构建环境与运行环境的差异**，这就是"两阶段"的根本原因：

| | 构建时（Dockerfile，CI） | 运行时（驱动 Pod，GPU 节点） |
|---|---|---|
| MOFED 树 | 不存在 | 宿主机已有，由 Operator 挂载 |
| 内核 | 由 `TARGET_KERNEL` 指定 | 由 `uname -r` 决定 |
| GPU 数量 | 未知 | 运行时检测（B300 为 8） |
| 固件路径 | 镜像内固定路径 | Operator 的 hostPath 挂载 |

Dockerfile 能做的只是**预编译**和**暂存**，调整、重建、加载只能在节点上做。

**推论与实测：** 预编译的 peermem 永远没有 `ib_uverbs`，所以这个重建分支**每个驱动 Pod 启动时都会执行**（脚本注释也这么说，并把"镜像里提供带 MOFED 的 peermem 变体"列为后续改进）。重建的是**全部 5 个 NVIDIA 模块**（脚本用 `dkms remove` 加 `dkms install` 整体重建，不是只重编 peermem，日志见第 5 章第 3 项）；驱动容器从启动到就绪约 73 秒，含这次重建。重建结果写在容器自己的文件系统里（**推断**：随 Pod 丢弃，Pod 重建后是否再编未实测）。

<a id="ch2-script"></a>

### 2.6 [nvidia-driver](nvidia-driver) 脚本做了什么

脚本顶部声明了假设：**NVSwitch 一定存在、宿主机 MOFED 一定存在、一定需要 RoCE/RDMA、每节点恰好 8 张 GPU，违反任何一条都直接失败。** `init` 流程严格串行：

```
1. build_modules            检查内核头文件 → setup_mofed_symlink → 必要时 DKMS 重建（见 2.5）
2. publish_firmware         /opt/nvidia-firmware/nvidia → /lib/firmware/nvidia（Operator 挂载的 hostPath）
3. set_firmware_search_path 写 /sys/module/firmware_class/parameters/path = /run/nvidia/driver/lib/firmware
4. unload_modules_if_loaded 清理旧 Pod 残留的模块（先杀 nv-fabricmanager、nvidia-persistenced 并等待退出）
5. load_modules             depmod；modprobe nvidia → nvidia_uvm → nvidia_modeset
6. create_device_nodes      断言 /proc/driver/nvidia/gpus 恰好 8 个；在宿主机 /dev 和容器 /dev 各 mknod 一遍
7. publish_driver_root      mount --rbind / /run/nvidia/driver（有残留挂载则先卸载）
8. start_persistenced       nvidia-persistenced --no-persistence-mode --user root
9. start_fabricmanager      nvidia-fabricmanager-start.sh --mode start
10. load_peermem            要求 mlx5_ib 已加载，再 modprobe nvidia_peermem
11. signal_ready            写 .driver-ctr-ready 和 PID 文件
12. sleep 循环              保持 Pod 存活
```

**关键点：**

- **固件必须在 `modprobe nvidia` 之前就位**（步骤 2、3 在 5 之前）。否则内核 probe GPU 时找不到 `gsp_*.bin`，报 `RmInitAdapter failed (0x61:0x56:2038)`，`nvidia-smi` 显示 "No devices were found"（来源：脚本注释，未触发过）。
- **设备节点要建两份。** 容器的 `/dev` 是独立 tmpfs，只建容器侧的话工作负载看不到；宿主机侧通过 `/proc/1/root/dev` 访问。驱动 Pod 特权运行并共享宿主机内核，所以容器内的 `modprobe` 作用于宿主机唯一运行的内核。
- **Fabric Manager 不能直接起。** `nvidia-fabricmanager-start.sh` **不是本目录的文件**，由 `nvidia-fabricmanager` 包提供（`dpkg -S` 实测，装在 `/usr/bin/`，维护者 NVIDIA，时间戳 2025-12-08），`nvlsm` 同理由独立的 `nvlsm` 包提供（`/opt/nvidia/nvlsm/sbin/nvlsm`）；`nvidia-driver` 只负责调用它。该脚本用 `lspci` 在 Mellanox 设备里找带 `SW_MNG` 的端口，用 `ibstat` 取 GUID，再依次启动 `nvlsm` 和 `nv-fabricmanager`，两者带同一个 GUID。这就是镜像里要装 `pciutils` 和 `infiniband-diags` 的原因。
- **peermem 加载失败是 fatal，不降级。** 不加载时单节点 NCCL 一切正常，但多节点带宽会静默下降一个数量级，所以让 Pod 崩溃、尽早暴露。
- **子命令。** `reload_nvidia_peermem` 给 peermem sidecar 用（等 `nvidia` 模块就绪后 modprobe），`probe_nvidia_peermem` 是它的启动探针（`lsmod` 里有 `nvidia_peermem` 就退出 0）。
- **清理旧模块与优雅关闭。** 每次启动先 `unload_modules_if_loaded`，总是从干净状态重载（脚本注释的理由：固件路径可能变了；前一个 Pod 的模块可能初始化失败却没报错；无条件重载的代价有限）。关闭时 `shutdown_handler`（挂在 `EXIT`、`SIGTERM`、`SIGINT` 上，幂等）按逆序清理：先给 `nv-fabricmanager`、`nvidia-persistenced` 发 TERM 并各等最多 30 秒（超时 SIGKILL），再 `rmmod` `nvidia_peermem`、`nvidia_uvm`、`nvidia_modeset`、`nvidia_drm`、`nvidia`，卸载 `/run/nvidia/driver` 的 bind mount，删除 PID 文件和就绪标记。脚本没有显式停 `nvlsm`，而上游会通过 pid 文件停它（见 [6.2](#ch6-upstream)）；容器退出时 `nvlsm` 是否随之结束没有实测（**推断**：会）。有进程占着 `/dev/nvidia*` 时 `rmmod` 会失败，脚本忽略失败继续，所以升级驱动前要先让 GPU 工作负载撤走。

**失败信息与原因**（来源：脚本代码；本集群的部署过程中没有触发过其中任何一条）：

| 信息 | 原因 |
|---|---|
| `no kernel headers for <kver> found` | 节点内核与 `TARGET_KERNEL` 不一致 |
| `Host MOFED tree not found at ...` | 没有挂载宿主机 MOFED（helm 参数缺失），或节点上没有 MOFED |
| `nvidia-peermem.ko still lacks ib_uverbs linkage after MOFED-aware rebuild` | 重建了仍没有 `ib_uverbs`，查 MOFED 挂载路径 |
| `expected 8 GPUs in /proc/driver/nvidia/gpus, found N` | GSP 固件没加载或 adapter 初始化失败；脚本会同时打印 `lspci -d 10de:` 和 `dmesg` |
| `nvidia-fabricmanager-start.sh exited non-zero` / `nv-fabricmanager exited immediately` | Fabric Manager 启动失败 |
| `mlx5_ib not loaded` | 宿主机 RDMA 栈没起来 |
| `nvidia_peermem load failed` | peermem 与当前 MOFED 不匹配 |

### 2.7 哪些内容是 B300 / 多 GPU 特有的

| 位置 | 内容 | 对应的硬件前提 | 缺失时 |
|---|---|---|---|
| Dockerfile | `nvidia-fabricmanager`、`nvlsm`、`libnvidia-nscq` | NVSwitch（NVLink 5） | 脚本启动 Fabric Manager 时 fatal |
| Dockerfile | `nvidia-imex` | 多节点 NVLink / RDMA 内存导出 | 镜像里有，脚本没有启动它（实测进程未运行），是否必须未验证 |
| Dockerfile | `libnvidia-nvvm704` | 疑与 CUDA 13 / Blackwell（sm_103）相关，未核实 | — |
| Dockerfile | `infiniband-diags` | `ibstat`，供 Fabric Manager 启动脚本取管理口 GUID | Fabric Manager 无法启动 |
| `nvidia-driver` | `EXPECTED_GPU_COUNT=8` | 每节点恰好 8 张 GPU | 数量不符即 fatal |
| `nvidia-driver` | `setup_mofed_symlink` + peermem 重建 | 宿主机有 MOFED | 缺 MOFED 即 fatal |
| `nvidia-driver` | `start_fabricmanager` | NVSwitch | 失败即 fatal |
| `nvidia-driver` | `load_peermem`（先检查 `mlx5_ib`） | RDMA 网卡 + GPUDirect RDMA | 失败即 fatal |
| `nvidia-driver` | 子命令 `reload_nvidia_peermem`、`probe_nvidia_peermem` | peermem sidecar | `driver.rdma.enabled=true` 时 Operator 一定部署 |

所以这个镜像**只适用于带 NVSwitch 和 MOFED 的 B300×8 节点**。在没有 NVSwitch、没有 RDMA 网卡的节点（例如单卡节点）上，脚本会在 GPU 数量、MOFED、Fabric Manager、`mlx5_ib` 这几处 fatal（从脚本逻辑推出，没有在这类节点上实测）。

### 2.8 设计原则

1. **最小化：** 不装显示栈，只装计算必需的包；`nvidia-smi` 从 `.deb` 里提取，而不是装整个包。
2. **确定性：** 每个包显式锁版本，构建可复现。
3. **安全性：** GPG 签名验证加 keyring 的 SHA-256 校验，不使用 `[trusted=yes]`。
4. **内核绑定：** 镜像只支持一个内核，tag 编码内核号。
5. **两阶段：** 构建时准备，运行时按宿主机实际环境调整（见 [2.5](#ch2-mofed)）。
6. **硬失败：** B300 场景下关键组件（固件、8 张 GPU、Fabric Manager、peermem）缺失一律 fatal，不静默降级。

---

<a id="ch3"></a>

## 3. 创建 DOKS 集群

[↑ 返回顶部](#top)

### 本章关键知识点

1. **K8s 版本决定节点内核。** `1.36.0-do.2` 对应内核 `6.12.94`，`1.36.3-do.0` 对应 `6.12.96`。驱动镜像按内核构建，所以选 K8s 版本就是选内核；本文选 `1.36.0-do.2`，与 Dockerfile 的 `TARGET_KERNEL` 一致。
2. **`--enable-nvidia-gpu-device-plugin=false`：** 关闭 DOKS 自带的 NVIDIA device plugin，改由 GPU Operator 部署。**实测：** 创建后集群里没有 NVIDIA device plugin；`do-node-agent-nvidia-dcgm-exporter` 这个 DaemonSet 存在但 `DESIRED` 为 0（节点没有 `nvidia-dcgm-enabled=true` 标签），所以 DOKS 自带的 DCGM exporter 也没有生效。（按参数名理解，未对照 DOKS 官方文档核实。）
3. **`label=doks.digitalocean.com/use-base-image=true`：** 让 GPU 节点使用不含 NVIDIA 软件的裸镜像。**实测：** 节点带这个标签，且上面没有任何 `nvidia*` 模块和 `nvidia-smi`。
4. **fabric 型号的节点自带 RDMA 栈。** GPU 节点有标签 `doks.digitalocean.com/is-gpu-fabric-connected=true`，DO 在这类节点上预装了 OFED/DOCA，并部署 `rdma-shared-dp-ds`（`rdma/fabric0`–`rdma/fabric15`，见 [4.5](#ch4-dp)）。这些在部署 GPU Operator 之前就存在。
5. **GPU 节点有污点。** `nvidia.com/gpu:NoSchedule`，Operator 的 DaemonSet 和工作负载都要容忍它。

### 3.1 创建命令

```bash
# 1.36.3-do.0 -> 6.12.96
# 1.36.0-do.2 -> 6.12.94

$ doctl kubernetes cluster create rs-mkc1-operator-advance \
  --region mkc1 \
  --version 1.36.0-do.2 \
  --enable-nvidia-gpu-device-plugin=false \
  --node-pool "name=rs-cpu-pool;size=s-4vcpu-16gb-320gb-intel;count=1" \
  --node-pool "name=b300x8-pool;size=gpu-b300x8-2304gb-lc-fabric-contracted;count=1;label=doks.digitalocean.com/use-base-image=true" \
  --tag "rs-test"
```

### 3.2 集群检查

``` bash
$ kubectl get nodes -o wide
NAME                 STATUS   ROLES    AGE   VERSION   INTERNAL-IP   EXTERNAL-IP     OS-IMAGE                       KERNEL-VERSION               CONTAINER-RUNTIME
b300x8-pool-3o8fhq   Ready    <none>   63m   v1.36.0   10.132.0.21   201.79.39.189   Debian GNU/Linux 13 (trixie)   6.12.94+deb13-amd64 (amd64)   containerd://2.2.3
rs-cpu-pool-3o8fhm   Ready    <none>   77m   v1.36.0   10.132.0.15   201.79.39.186   Debian GNU/Linux 13 (trixie)   6.12.94+deb13-amd64 (amd64)   containerd://2.2.3

# 内核 6.12.94 与 Dockerfile 中 TARGET_KERNEL=6.12.94 一致，镜像可直接使用。
# 无 NVIDIA Device Plugin 安装，同时 NVIDIA DCGM Exporter 未生效
# rdma-shared-dp-ds是存在的，RDMA栈预装在节点镜像里
```

`kubectl get all -A` 的完整输出见 [附录 B.2](#appendix-b2)，其中与本文有关的只有几行：

| 对象 | 状态 | 含义 |
|---|---|---|
| `daemonset.apps/rdma-shared-dp-ds` | 1/1，nodeSelector `doks.digitalocean.com/is-gpu-fabric-connected=true` | DO 预装的 RDMA 设备插件（见 [4.5](#ch4-dp)） |
| `daemonset.apps/do-node-agent-nvidia-dcgm-exporter` | 0/0，nodeSelector 要求 `gpu-brand=nvidia` 且 `nvidia-dcgm-enabled=true` | DOKS 自带的 DCGM exporter 没有生效 |
| `daemonset.apps/do-node-agent-amd-device-metrics-exporter` | 0/0 | AMD 对应的，本集群无此类节点 |
| 没有 `nvidia-device-plugin`、没有 `gpu-operator` 命名空间 | | 部署 GPU Operator 之前的初始状态 |

---

<a id="ch4"></a>

## 4. 部署 GPU Operator

[↑ 返回顶部](#top)

### 本章关键知识点

1. **`driver.version` 不带 `-debian13`，但要写对镜像。** OS 后缀由 Operator 追加（**源码**）。本仓库同一个 Docker Hub 仓库里有 B300 镜像（`v11`）和单卡 H100 镜像（`v01_h100`），两个 tag 都存在，写错**不会**报 `ImagePullBackOff`，而是静默拉到不匹配的镜像。
2. **helm 对未知的 `--set` 键静默接受。** chart `v26.7.0` 里没有 `fabricmanager.enabled`，写了也是空操作；Fabric Manager 是驱动脚本自己启动的，不需要 helm 开关。验证办法：`helm template` 看渲染出的 ClusterPolicy。
3. **`driver.rdma.enabled` 决定有没有 peermem sidecar。** 为 `true` 时驱动 Pod 是 2 个容器（`nvidia-driver-ctr` 加 `nvidia-peermem-ctr`），否则 Operator 把 sidecar 删掉。
4. **`driver.rdma.useHostMofed` 决定 MOFED 从哪来。** 为 `true` 时 Operator 把卷 `mlnx-ofed-usr-src` 的 hostPath 改成宿主机 `/usr/src`，驱动脚本才能在 `/run/mellanox/drivers/usr/src/ofa_kernel-dkms` 找到 MOFED。
5. **NVIDIA device plugin 只管 GPU。** RDMA 设备由 DO 预装的 `rdma-shared-dp-ds` 上报，二者互不冲突。
6. **`helm install --wait` 只等 Operator 自己。** 驱动、toolkit、device plugin 等还在后台创建，要看 validator 和 `allocatable`。
7. **固定 chart 版本。** 加 `--version v26.7.0`，否则取仓库最新版。

### 4.1 安装命令

```bash
$ helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
$ helm repo update

$ helm install --wait gpu-operator nvidia/gpu-operator \
  --version v26.7.0 \
  --namespace gpu-operator \
  --create-namespace \
  --set driver.enabled=true \
  --set driver.repository=docker.io/richardxgf \
  --set driver.image=nvidia-driver \
  --set driver.version=590.48.01-v11-k61294 \
  --set driver.rdma.enabled=true \
  --set driver.rdma.useHostMofed=true \
  --set toolkit.enabled=true \
  --set devicePlugin.enabled=true \
  --set dcgm.enabled=true \
  --set dcgmExporter.enabled=true \
  --set gfd.enabled=true \
  --set nfd.enabled=true \
  --set migManager.enabled=false \
  --set 'daemonsets.tolerations[0].key=nvidia.com/gpu' \
  --set 'daemonsets.tolerations[0].operator=Exists' \
  --set 'daemonsets.tolerations[0].effect=NoSchedule'
```

**参数说明：**

| 参数 | 说明 |
|---|---|
| `--version v26.7.0` | 固定 chart 版本；`helm search repo nvidia/gpu-operator` 当前就是 `v26.7.0` |
| `driver.enabled=true` | 启用自定义驱动容器 |
| `driver.repository` / `driver.image` | 公开仓库 `docker.io/richardxgf`，不需要 pull secret；换私有仓库要加 `driver.imagePullSecrets` |
| `driver.version` | `590.48.01-v11-k61294`，**不带** `-debian13`（见 4.2） |
| `driver.rdma.enabled=true` | 启用 GPUDirect RDMA：驱动 DaemonSet 保留 `nvidia-peermem-ctr` sidecar |
| `driver.rdma.useHostMofed=true` | 宿主机已有 MOFED，把宿主机 `/usr/src` 挂进驱动 Pod |
| `toolkit.enabled=true` | container toolkit，生成 CDI spec 并注册 containerd runtime |
| `devicePlugin.enabled=true` | NVIDIA device plugin，上报 `nvidia.com/gpu`（只管 GPU） |
| `dcgm.enabled=true` / `dcgmExporter.enabled=true` | 独立的 DCGM hostengine（带 `dcgmi`，端口 5555）和 Prometheus exporter（端口 9400） |
| `gfd.enabled=true` / `nfd.enabled=true` | GPU 与节点特征发现，打标签；NFD 的标签也用于推导驱动镜像的 OS 后缀 |
| `migManager.enabled=false` | 本文不涉及 MIG |
| `daemonsets.tolerations` | 容忍 GPU 节点的污点 `nvidia.com/gpu:NoSchedule` |

`helm template` 用上面的完整命令离线渲染通过，渲染出的 ClusterPolicy 里 `driver.version` 为 `590.48.01-v11-k61294`，`rdma: {enabled: true, useHostMofed: true}`，没有任何 Fabric Manager 字段。

<a id="ch4-ostag"></a>

### 4.2 驱动镜像 tag 的 `-debian13` 后缀

后缀由 Operator 在创建驱动 DaemonSet 时追加（`v26.7.0` 源码 `controllers/object_controls.go` 的 `resolveDriverTag`）：

```go
// if image digest is specified, use it directly
if !strings.Contains(image, "sha256:") {
    // append os-tag to the provided driver version
    image = fmt.Sprintf("%s-%s", image, n.gpuNodeOSTag)
}
```

即镜像用 `sha256:` 摘要指定时不追加，否则追加 `-<osTag>`。`osTag` 来自 NFD 给 GPU 节点打的 os-release 标签，Debian 13 对应 `debian13`（这部分推导没有核对源码）。**实测：** 驱动 DaemonSet 的镜像是 `docker.io/richardxgf/nvidia-driver:590.48.01-v11-k61294-debian13`，`nvidia-peermem-ctr` 用的是同一个镜像（该 sidecar 也用 `resolveDriverTag` 解析）。

<a id="ch4-rdma"></a>

### 4.3 两个 RDMA 参数在 Operator 里的实际效果

依据 `v26.7.0` 的 `assets/state-driver/0500_daemonset.yaml` 和 `controllers/object_controls.go`（**源码**）：

| 条件 | 效果 |
|---|---|
| 任何情况 | 驱动 DaemonSet 模板里已有卷 `mlnx-ofed-usr-src`（hostPath `/run/mellanox/drivers/usr/src`）挂到容器的 `/run/mellanox/drivers/usr/src`；另有 `run-mellanox-drivers`、`nv-firmware`（`/run/nvidia/driver/lib/firmware`）、`firmware-search-path`（`/sys/module/firmware_class/parameters/path`） |
| `driver.rdma.enabled=true` | 给驱动容器设置 `GPU_DIRECT_RDMA_ENABLED=true`；**保留** `nvidia-peermem-ctr` sidecar（不开启时 Operator 把它从 DaemonSet 里删掉）。sidecar 的镜像与驱动容器相同，命令 `nvidia-driver reload_nvidia_peermem`，启动与存活探针 `nvidia-driver probe_nvidia_peermem` |
| 再加 `driver.rdma.useHostMofed=true` | 把卷 `mlnx-ofed-usr-src` 的 hostPath **改成宿主机 `/usr/src`**；给驱动容器和 sidecar 设置 `USE_HOST_MOFED=true` |

所以宿主机的 `/usr/src/ofa_kernel-dkms` 出现在容器的 `/run/mellanox/drivers/usr/src/ofa_kernel-dkms`，正是 `nvidia-driver` 的 `setup_mofed_symlink` 检查的路径。这也说明 `reload_nvidia_peermem` 和 `probe_nvidia_peermem` 两个子命令一定会被调用。两个参数默认都是 `false`。

<a id="ch4-node"></a>

### 4.4 部署前的 GPU 节点现状（SSH 确认）

登录 GPU 节点 `b300x8-pool-3o8fhq` 核对：

| 项 | 结果 |
|---|---|
| 系统 | Debian 13，内核 `6.12.94+deb13-amd64`，224 个 CPU，约 3.4 TiB（3527 GiB）内存 |
| GPU | 8 个 `NVIDIA Corporation GB110 [B300 SXM6 AC] [10de:3182]` |
| NVIDIA 软件 | **没有**：无 `nvidia*` 内核模块，无 `/dev/nvidia*`，无 `nvidia-smi`、`nv-fabricmanager` |
| MOFED | `OFED-internal-26.01-1.0.0`；`doca-host 3.3.0-088000-26.01-debian13`、`doca-roce 3.3.0-088000`、`mlnx-ofed-kernel-dkms 26.01.OFED.26.01.1.0.0.1-1`、`rdma-core 2601.0.7-1`、`infiniband-diags 2601.0.7-1`；DKMS 状态 `installed (Original modules exist)` |
| MOFED 源码树 | `/usr/src` 下有 `mlnx-ofed-kernel-*`、`ofa_kernel-*`、`ofa_kernel-dkms`、`ofa_kernel`；**`/usr/src/ofa_kernel-dkms/x86_64/6.12.94+deb13-amd64/Module.symvers` 存在**（93,890 字节），与脚本检查的路径一致 |
| 已加载的 RDMA 模块 | `mlx5_core`、`mlx5_ib`、`ib_uverbs`、`ib_core`、`ib_umad`、`rdma_cm`、`macsec`、`vrf`；`mlx5_ib` 已加载，满足脚本的前置检查 |
| RDMA 设备 | `/sys/class/infiniband` 下 20 个；`rdma link` 前几项 netdev 为 `fabric0`、`fabric1`、`fabric2`，`state ACTIVE physical_state LINK_UP` |
| 固件搜索路径 | `/sys/module/firmware_class/parameters/path` 为空；`/lib/firmware/nvidia` 不存在 |
| 污点 | `nvidia.com/gpu:NoSchedule` |

宿主机的 `/usr/src/ofa_kernel` 是真实目录，不是符号链接；这不会和脚本冲突，因为宿主机 `/usr/src` 只被挂到容器的 `/run/mellanox/drivers/usr/src`，脚本创建符号链接是在容器自己的 `/usr/src` 里。节点上的 MOFED 是 **OFED 26.01（DOCA 3.3.0）**，镜像里的 peermem 要对着它重建，结果见第 5 章第 3、4 项。

<a id="ch4-dp"></a>

### 4.5 DO 预装的 `rdma-shared-dp-ds`

节点上的 RDMA 资源由 DO 部署的 `rdma-shared-dp-ds` 上报（镜像 `ghcr.io/digitalocean-packages/k8s-rdma-shared-dev-plugin:v1.5.3`，只调度到带 `doks.digitalocean.com/is-gpu-fabric-connected=true` 的节点）。ConfigMap `rdma-devices` 为 `fabric0`–`fabric15` 各声明一个资源，`rdmaHcaMax` 都是 100，节点 `allocatable` 里已有 `rdma/fabric0`–`rdma/fabric15`，各 `100`。GPU Operator 的 chart 里没有 RDMA 设备插件，所以不冲突；后续多节点 NCCL 测试的 Pod 要同时申请 `nvidia.com/gpu` 和需要的 `rdma/fabricN`。

<a id="ch4-check"></a>

### 4.6 部署后要确认的事

| 项 | 怎么确认 |
|---|---|
| 驱动 DaemonSet 的实际镜像 | `kubectl -n gpu-operator get ds nvidia-driver-daemonset -o jsonpath='{.spec.template.spec.containers[*].image}'`，应是两个同样的 `...:590.48.01-v11-k61294-debian13` |
| 卷 `mlnx-ofed-usr-src` 的 hostPath | `kubectl -n gpu-operator get ds nvidia-driver-daemonset -o yaml`，应为 `/usr/src` |
| peermem 能否对着 MOFED 26.01 重建 | 驱动 Pod 日志里 `rebuilding nvidia DKMS modules against host MOFED` 之后是否出现 `nvidia-peermem.ko now linked against MOFED ib_uverbs` |
| `nvidia.com/gpu` 是否上报为 8 | 节点 `allocatable` |

以上各项的实际结果见第 5 章。

---

<a id="ch5"></a>

## 5. 部署后验证

[↑ 返回顶部](#top)

### 本章关键知识点

总体结果见 [结论速览](#summary)，这里只列速览里没有展开的几点：

1. **驱动脚本的 12 步全部走通：** MOFED 链接 → peermem 重建 → 固件 → 8 张 GPU → Fabric Manager（NVL5+，先 `nvlsm` 后 `nv-fabricmanager`）→ peermem 加载；驱动容器从启动到就绪约 73 秒（含重建），从 `helm install` 到 `nvidia-cuda-validator` 通过约 3 分 18 秒。驱动 Pod 是 2/2：`nvidia-driver-ctr` 加 `nvidia-peermem-ctr`。
2. **工作负载只需要 `nvidia.com/gpu`：** 不需要 `runtimeClassName`；`rdma/fabric0–15` 仍由 DO 的插件上报，GPU Operator 没有影响它们。
3. **宿主机上没有 `nvidia-smi` 和 `dcgmi`：** 前者用 `chroot /run/nvidia/driver nvidia-smi`，后者用 `crictl exec` 进 DCGM 容器；内核层面的检查看 `/proc/driver/nvidia/` 和 `/sys/module/`。`/proc/driver/nvidia/version` 的构建者是驱动 Pod，证明模块是运行时重建的（第 13 项）。

### 验证过程

按第 4 章的命令在 `rs-mkc1-operator-advance` 上执行了 `helm install`（2026-10-04 14:53:09 PDT，即 21:53:09Z）。

**时间线**（来自 Pod 状态和文件时间戳）：

| 时间（UTC） | 事件 |
|---|---|
| 21:53:09 | `helm install` |
| 21:53:41 | 驱动容器和 peermem sidecar 启动 |
| 21:54:54 | 驱动容器写出 `.driver-ctr-ready`，用时约 73 秒（含运行时重编译 NVIDIA 模块） |
| 21:56:27 | `nvidia-cuda-validator` 完成，"all validations are successful"，约 3 分 18 秒 |

`helm install --wait` 约 4 分 43 秒后返回；之后立即检查时所有组件已就绪。

**1. Helm release 与 ClusterPolicy：**

```bash
$ helm -n gpu-operator list
NAME         NAMESPACE     REVISION  UPDATED                                 STATUS    CHART                 APP VERSION
gpu-operator gpu-operator  1         2026-10-04 14:53:09.171477401 -0700 PDT deployed  gpu-operator-v26.7.0  v26.7.0

$ kubectl get clusterpolicy -o jsonpath='{.items[0].status.state}'
ready
```

**2. Pod 状态：** 共 13 个 Pod，12 个 Running、1 个 Completed（`nvidia-cuda-validator`）；完整列表见 [附录 B.1](#appendix-b1)。

| 组件 | 所在节点 | 状态 |
|---|---|---|
| `gpu-operator`、NFD 的 `master`、`gc` | CPU 节点 | Running |
| NFD `worker` | 两个节点各 1 个 | Running |
| `nvidia-driver-daemonset` | GPU 节点 | **2/2** Running，0 次重启 |
| `nvidia-container-toolkit-daemonset`、`nvidia-device-plugin-daemonset`、`nvidia-dcgm`、`nvidia-operator-validator`、`gpu-feature-discovery` | GPU 节点 | Running |
| `nvidia-dcgm-exporter` | GPU 节点 | Running，**重启 3 次**（见下） |
| `nvidia-cuda-validator` | GPU 节点 | Completed |

- 驱动 Pod 是 **2/2**：`nvidia-driver-ctr` 加 `nvidia-peermem-ctr`，印证了 [4.3](#ch4-rdma)（`driver.rdma.enabled=true` 保留 sidecar）。两个容器都是 0 次重启。
- 驱动 DaemonSet 的实际镜像是 `docker.io/richardxgf/nvidia-driver:590.48.01-v11-k61294-debian13`（两个容器相同），卷 `mlnx-ofed-usr-src` 的 hostPath 是 `/usr/src`，与 [4.6](#ch4-check) 的预期一致。
- `nvidia-dcgm-exporter` 重启 3 次是启动竞态：上一次退出的日志是 `Attempting to connect to remote hostengine at nvidia-dcgm:5555` 之后 5 秒 `Failed to connect to remote hostengine`，退出码 1；hostengine 就绪后自愈，之后正常。

**3. 驱动 Pod 日志（`nvidia-driver-ctr`），关键行：**

| 阶段 | 日志 |
|---|---|
| MOFED 链接 | `Host MOFED detected — symlinking /usr/src/ofa_kernel -> /run/mellanox/drivers/usr/src/ofa_kernel-dkms` |
| 判断重建 | `Prebuilt nvidia-peermem.ko has no ib_uverbs dependency — rebuilding nvidia DKMS modules against host MOFED` |
| DKMS 重建 | `Building module(s)............. done.`，随后签名并安装 `nvidia`、`nvidia-modeset`、`nvidia-drm`、`nvidia-peermem`、`nvidia-uvm` 五个模块 |
| 重建结果 | `nvidia-peermem.ko now linked against MOFED ib_uverbs` |
| 固件 | `Publishing GSP firmware …`（`gsp_ga10x.bin`、`gsp_tu10x.bin`），`firmware_class.path now: /run/nvidia/driver/lib/firmware` |
| 加载模块 | `modprobe nvidia` / `nvidia_uvm` / `nvidia_modeset` |
| 设备节点 | `nvidia char major=195, nvidia-uvm major=510`，`Creating nodes for 8 GPUs`，宿主机 `/dev/nvidia0`–`nvidia7`、`nvidiactl`、`nvidia-uvm`、`nvidia-uvm-tools` |
| Fabric Manager | `Starting nvidia-fabricmanager-start.sh --mode start`：`Checking mlx5_16… Using device mlx5_16, port 0xac3ae20300d093b2`，`Detected NVL5+ system`，`Started "Nvidia NVLink Subnet Manager"`，`Started "Nvidia Fabric Manager"` |
| peermem | `modprobe nvidia_peermem`（无报错） |
| 就绪 | `Signaled ready: /run/nvidia/validations/.driver-ctr-ready`，`Driver pod is ready. Sleeping forever.` |

这印证了 [2.5](#ch2-mofed) 和 [2.6](#ch2-script) 的全部流程：MOFED 符号链接 → peermem 重建（对着节点上的 **OFED 26.01** 编译成功）→ 固件在加载前就位 → 8 张 GPU 断言通过 → Fabric Manager 先 `nvlsm` 后 `nv-fabricmanager` → peermem 加载。Fabric Manager 选的管理口是 `mlx5_16`，这一步确实依赖镜像里的 `lspci` 和 `ibstat`。

**4. peermem：重建并加载成功；sidecar 首次加载报警（无害）**

**结论：peermem 安装成功，不是安装失败。** 主容器对着宿主机 MOFED 重建并加载成功；报警只来自 sidecar 的一次 `modprobe`，不影响结果。GPUDirect RDMA 的实际效果（多节点 NCCL 带宽）**尚未验证**。

宿主机上 `nvidia_peermem` 已加载，被 `ib_uverbs` 使用：

```bash
root@b300x8-pool-3o8fhq:~# lsmod | grep -E '^(nvidia|nvidia_peermem|ib_uverbs)'
nvidia_peermem         16384  0
nvidia              16277504  99 nvidia_uvm,nvidia_peermem,nvidia_modeset
ib_uverbs             229376  3 nvidia_peermem,rdma_ucm,mlx5_ib
```

两个容器里的 `nvidia-peermem.ko.xz` 不一样：

| 容器 | 大小 | `depends` |
|---|---|---|
| `nvidia-driver-ctr`（重建后） | 7088 字节 | `nvidia,ib_uverbs` |
| `nvidia-peermem-ctr`（镜像原样，空壳） | 2292 字节 | （空） |

`nvidia-peermem-ctr` 的日志里有一次失败：`modprobe: ERROR: could not insert 'nvidia_peermem': Invalid argument`，随后是 `WARN: nvidia_peermem modprobe failed`，之后 `Sleeping forever`。

- **原因：** 重建只发生在驱动容器自己的文件系统里；sidecar 是另一个容器，用的是镜像里的旧版，那是一个**空壳**（`init` 直接 `return -EINVAL`，源码与符号表已核实，见 [nvidia_peermem.md 的 5.2](nvidia_peermem.md#s5)）。它在主容器加载 peermem 之前抢先尝试（根据日志顺序**推断**）。
- **后果：** 当前**无害**。主容器随后加载了真正的模块，sidecar 的探针（`lsmod`）通过，Pod 是 2/2、0 次重启。
- **隐患：** 空壳单独 `modprobe` **永远**返回 `-EINVAL`，所以 sidecar 无法在 peermem 被卸载（如 MOFED 重装）后恢复模块；脚本把失败降级成 `WARN`，不会让 sidecar 退出。这一点**未实测**。排障见 [nvidia_peermem.md 的第 9 节](nvidia_peermem.md#s9)。

**5. 8 张 GPU（驱动 Pod 内 `nvidia-smi`）：**

```bash
$ kubectl -n gpu-operator exec nvidia-driver-daemonset-q4z9x -c nvidia-driver-ctr -- nvidia-smi --query-gpu=index,name,memory.total,driver_version,compute_cap,persistence_mode,pci.bus_id --format=csv
index, name, memory.total [MiB], driver_version, compute_cap, persistence_mode, pci.bus_id
0, NVIDIA B300 SXM6 PC, 275040 MiB, 590.48.01, 10.3, Disabled, 00000000:85:00.0
1, NVIDIA B300 SXM6 PC, 275040 MiB, 590.48.01, 10.3, Disabled, 00000000:8D:00.0
…
7, NVIDIA B300 SXM6 PC, 275040 MiB, 590.48.01, 10.3, Disabled, 00000000:BD:00.0
```

`nvidia-smi` 头部是 `Driver Version: 590.48.01  CUDA Version: 13.1`，单卡显存 275040 MiB，功耗上限 1100W，空载 29°C，`MIG M.` 为 Disabled。`persistence_mode` 全是 **Disabled**，见第 8 项。

**6. NVLink、NVSwitch、Fabric Manager：**

```bash
$ nvidia-smi topo -m          # 节选 GPU 部分
        GPU0  GPU1  GPU2  GPU3  GPU4  GPU5  GPU6  GPU7   CPU Affinity  NUMA
GPU0     X    NV18  NV18  NV18  NV18  NV18  NV18  NV18   0-111         0
GPU1    NV18   X    NV18  …
GPU4    NV18  NV18  NV18  NV18   X    NV18  NV18  NV18   112-223       1
```

- 任意两张 GPU 之间都是 `NV18`；GPU0–3 在 NUMA 0（CPU 0–111），GPU4–7 在 NUMA 1（CPU 112–223）。
- 每张 GPU 与自己配对的两个 NIC 是 `PXB`/`PIX` 关系；`nvidia-smi nvlink -s -i 0` 列出 **18** 条链路，每条 `53.125 GB/s`。
- `nvidia-smi -q -i 0` 里 `Fabric` 为 `State: Completed`、`Status: Success`、`CliqueId: 0`，并有 `GPU Fabric GUID`。
- 驱动容器里运行的进程：`nv-fabricmanager -c /usr/share/nvidia/nvswitch/fabricmanager.cfg -g 0xac3ae20300d093b2`、`/opt/nvidia/nvlsm/sbin/nvlsm … -g 0xac3ae20300d093b2`、`osm_crashd`、`nvidia-persistenced --no-persistence-mode --user root`；两者使用同一个 GUID，与 [2.6](#ch2-script) 对 `nvidia-fabricmanager-start.sh` 的描述一致。
- 镜像里装了 `nvidia-imex`，但进程**没有运行**（`imex-not-running`）：脚本没有启动它，本文没有验证它是否必须。

**7. CUDA 验证、GPU 与 RDMA 资源上报：**

```bash
$ kubectl -n gpu-operator logs -l app=nvidia-cuda-validator
cuda workload validation is successful
$ kubectl -n gpu-operator logs nvidia-operator-validator-2pm78 --all-containers | grep -i success
all validations are successful

$ kubectl get node b300x8-pool-3o8fhq -o jsonpath='{.status.allocatable}'   # 节选
"nvidia.com/gpu":"8"
"rdma/fabric0":"100"  …  "rdma/fabric15":"100"
```

`nvidia.com/gpu` 现在上报为 **8**；`rdma/fabric0`–`fabric15` 仍是 DO 预装的 `rdma-shared-dp-ds` 上报的，GPU Operator 没有影响它们。节点的污点还是 `nvidia.com/gpu:NoSchedule`。

**8. persistence mode 与 `dcgmi diag`：**

驱动脚本以 `nvidia-persistenced --no-persistence-mode` 启动守护进程，B300 上同样是 Persistence Mode **Disabled**；`dcgmi diag -r 1` 的 `software` 项对 8 张 GPU 都 `Fail`，提示 `Persistence mode for GPU N is disabled. Enable persistence mode by running "nvidia-smi -i <gpuId> -pm 1" as root.`

这个 Fail 只因 persistence mode 关闭，不是驱动故障；主流程没有修改这个行为。实际影响见第 12 项的对照实验，概念和细节见 [persistence.md](persistence.md)。

**9. 节点标签与 CDI：**

```
nvidia.com/gpu=8                       nvidia.com/gpu.count=8
nvidia.com/gpu.product=NVIDIA-B300-SXM6-PC   nvidia.com/gpu.family=blackwell
nvidia.com/gpu.memory=275040           nvidia.com/gpu.compute.major=10  minor=3
nvidia.com/cuda.driver-version.full=590.48.01   nvidia.com/cuda.runtime-version.full=13.1
nvidia.com/gpu.deploy.driver=true  …device-plugin / container-toolkit / dcgm / dcgm-exporter / operator-validator = true
nvidia.com/gpu-driver-upgrade-state=upgrade-done
nvidia.com/mig.capable=true  nvidia.com/mig.strategy=single  nvidia.com/gpu.sharing-strategy=none
feature.node.kubernetes.io/pci-10de.present=true   feature.node.kubernetes.io/pci-15b3.present=true
```

宿主机 `/var/run/cdi/` 下有 `k8s.device-plugin.nvidia.com-gpu.json` 和 `management.nvidia.com-gpu.yaml`；`/run/nvidia/driver` 里是驱动容器发布出来的根文件系统。

**10. DCGM 与 exporter：**

```bash
$ kubectl -n gpu-operator exec nvidia-dcgm-s6mh4 -c nvidia-dcgm-ctr -- dcgmi --version
dcgmi  version: 4.6.0
$ … dcgmi discovery -l
8 GPUs found (Active).         # GPU ID 0–7，NVIDIA B300 SXM6 PC，Bus ID 00000000:85:00.0 …
```

在节点上访问 exporter Pod：

```bash
root@b300x8-pool-3o8fhq:~# curl -s http://10.151.0.225:9400/metrics | grep -c ^DCGM
192
```

指标带 `gpu`、`UUID`、`pci_bus_id`、`modelName="NVIDIA B300 SXM6 PC"`、`DCGM_FI_DRIVER_VERSION="590.48.01"` 等标签，空载显存使用为 0。

**11. 8 卡工作负载 Pod：** [01-gpu-alloc-8.yaml](01-gpu-alloc-8.yaml) 用标准的 `resources.limits.nvidia.com/gpu: "8"` 申请 8 张卡，不指定 `runtimeClassName`，镜像是 `nvcr.io/nvidia/cuda:13.0.1-base-ubuntu24.04`。

```bash
$ kubectl apply -f 01-gpu-alloc-8.yaml
$ kubectl get pod gpu-alloc-8
NAME          READY   STATUS      RESTARTS   AGE   NODE
gpu-alloc-8   0/1     Completed   0          10s   b300x8-pool-3o8fhq
$ kubectl logs gpu-alloc-8
===== GPU count seen by container =====
8
===== GPU info =====      # 8 行，均为 NVIDIA B300 SXM6 PC, 275040 MiB, 590.48.01, 10.3
===== NVLink (GPU 0) =====
  Link 0: 53.125 GB/s   Link 1: 53.125 GB/s   Link 2: 53.125 GB/s   …
===== GPU-GPU topology =====   # 任意两张 GPU 均为 NV18
===== CUDA visible devices =====
NVIDIA_VISIBLE_DEVICES=void
CUDA_VISIBLE_DEVICES=not set
```

非特权容器里看到全部 8 张卡，NVLink 与 `NV18` 拓扑也能看到，说明 device plugin、CDI 注入、NVSwitch fabric 对工作负载都可用。容器里 `NVIDIA_VISIBLE_DEVICES` 的值是 `void`，GPU 仍然可见：设备是通过 CDI 注入的，这个环境变量的来源本文没有深究。测试后已删除该 Pod。

<a id="ch5-persist"></a>

**12. persistence mode 对照实验**

为查清 `--no-persistence-mode` 的实际影响做了对照实验（工具、完整数据、过程和结论见 [persistence.md 的第 6 节](persistence.md#s6)）。要点：

| 条件 | `cuInit` | `nvidia-persistenced` 持有的设备文件描述符 |
|---|---|---|
| persistence **关闭**，其他组件在持有 GPU（当前部署的常态） | 约 4.3 秒 | 0 |
| persistence **关闭**，**没有任何进程持有 GPU** | **约 22.7 秒** | 0 |
| persistence **开启**（`nvidia-smi -pm 1`） | 约 4.3 秒 | 32 |

- 以 `--no-persistence-mode` 启动时，守护进程在运行，但**不持有任何 GPU 设备文件**；`dcgmi diag -r 1` 的 `software` 项开启时 `Pass`、关闭时 `Fail`。
- 日常没有可见的性能影响（device plugin、DCGM 一直持有 GPU），只在"没有任何持有者"的窗口里会慢约 18 秒。
- 上游官方驱动容器的所有变体都用 `--persistence-mode`，没有找到关闭它的理由；**建议**改掉（**未做**，见 [6.1](#ch6)）。
- 实验临时用节点标签撤掉了 4 个组件，已全部还原。

**13. 在 GPU 节点宿主机上验证**

前面的检查大多在驱动 Pod 或 DCGM Pod 里做。这一项登录 GPU 节点（SSH）从宿主机视角验证。先说明两个前提（**实测**）：

- 宿主机上**没有** `nvidia-smi`、`dcgmi`、`nv-hostengine`（`which` 找不到），NVIDIA 用户态软件只在驱动容器的镜像里；宿主机只有 `crictl` 和 `ctr`。
- 驱动容器把自己的根文件系统 bind-mount 到宿主机的 `/run/nvidia/driver`（见 [2.6](#ch2-script) 步骤 7），所以宿主机可以通过 `chroot /run/nvidia/driver` 使用驱动容器里的工具。

**内核层面**（不需要任何 NVIDIA 工具）：

| 检查 | 宿主机命令 | 实测结果 |
|---|---|---|
| 驱动版本与构建者 | `cat /proc/driver/nvidia/version` | `NVIDIA UNIX Open Kernel Module for x86_64  590.48.01  Release Build  (root@nvidia-driver-daemonset-q4z9x)  Sun Oct  4 21:54:01 UTC 2026`，`gcc 14.2.0 (Debian 14.2.0-19)` |
| GPU 数量 | `ls /proc/driver/nvidia/gpus \| wc -l` | `8`（PCI 地址 `0000:85:00.0`、`0000:8d:00.0`、`0000:95:00.0` …） |
| 单卡信息 | `cat /proc/driver/nvidia/gpus/0000:85:00.0/information` | `GPU UUID` 与 `nvidia-smi -L` 一致，`Bus Type: PCIe`，`GPU Firmware: 590.48.01`，`GPU Excluded: No`；`Model` 一行显示 `Unknown`，`nvidia-smi` 则能显示 `NVIDIA B300 SXM6 PC`（原因没有深究） |
| 模块版本 | `cat /sys/module/nvidia/version /sys/module/nvidia_peermem/version` | 都是 `590.48.01` |
| 模块加载状态 | `lsmod \| grep -E '^(nvidia\|nvidia_peermem\|ib_uverbs)'` | `nvidia_peermem` 被 `ib_uverbs` 使用（见第 4 项） |
| 设备节点 | `ls /dev/nvidia*` | `nvidia0`–`nvidia7`、`nvidiactl`、`nvidia-uvm`、`nvidia-uvm-tools` |
| 内核日志 | `dmesg \| grep -iE 'NVRM\|nvidia'` | `nvidia-nvlink: Nvlink Core is being initialized`、`NVRM: loading NVIDIA UNIX Open Kernel Module … 590.48.01`、`nvidia-modeset: Loading NVIDIA UNIX Open Kernel Mode Setting Driver … 590.48.01` |
| 驱动根文件系统 | `mount \| grep run/nvidia/driver` | `overlay on /run/nvidia/driver`，另有 `proc` 和 `tmpfs`（`/dev`）挂在其下 |
| CDI spec | `ls /var/run/cdi/` | `k8s.device-plugin.nvidia.com-gpu.json`、`management.nvidia.com-gpu.yaml` |

其中 `/proc/driver/nvidia/version` 有一个重要的佐证：构建者是 `root@nvidia-driver-daemonset-q4z9x`（驱动 Pod 的名字），时间是 `21:54:01 UTC`，而镜像是 21:28 构建的。这说明正在运行的内核模块是**驱动 Pod 启动时重新编译的**，印证了 [2.5](#ch2-mofed)。

**注意：** 宿主机上 `modinfo nvidia` 会报 `Module nvidia not found`，因为模块文件在驱动容器的文件系统里，不在宿主机的 `/lib/modules` 下；要看模块信息用 `/sys/module/<模块>/` 或 `/proc/driver/nvidia/`。

**`nvidia-smi`：** 两种方式输出一致（实测）：

```bash
root@b300x8-pool-3o8fhq:~# chroot /run/nvidia/driver nvidia-smi -L
root@b300x8-pool-3o8fhq:~# LD_LIBRARY_PATH=/run/nvidia/driver/usr/lib/x86_64-linux-gnu \
    /run/nvidia/driver/usr/bin/nvidia-smi -L
GPU 0: NVIDIA B300 SXM6 PC (UUID: GPU-301e714e-1f3c-d7d8-c458-1a1d9076b261)
…                                                       # 共 8 行

root@b300x8-pool-3o8fhq:~# chroot /run/nvidia/driver nvidia-smi \
    --query-gpu=index,name,driver_version,pstate,temperature.gpu,power.draw,memory.used,memory.total,persistence_mode --format=csv
0, NVIDIA B300 SXM6 PC, 590.48.01, P0, 29, 232.38 W, 0 MiB, 275040 MiB, Disabled
1, NVIDIA B300 SXM6 PC, 590.48.01, P0, 29, 235.05 W, 0 MiB, 275040 MiB, Disabled
…
```

宿主机视角下的 `nvidia-smi topo -m`（GPU 部分）仍是任意两卡 `NV18`；`nvidia-smi nvlink -s -i 0` 列出 18 条链路、每条 `53.125 GB/s`；`nvidia-smi -q -i 0` 的 `Fabric` 为 `State: Completed`、`Status: Success`、`CliqueId: 0`。查看 DKMS 状态同样用 `chroot`：

```bash
root@b300x8-pool-3o8fhq:~# chroot /run/nvidia/driver dkms status
nvidia/590.48.01, 6.12.94+deb13-amd64, x86_64: installed
```

**`dcgmi`：** 宿主机上没有，可以用 `crictl exec` 进入 DCGM 容器运行（`nvidia-dcgm` Pod 里有 `dcgmi`，见第 10 项）。不设 `CONTAINER_RUNTIME_ENDPOINT` 时 `crictl` 会打印端点告警，不影响结果：

```bash
root@b300x8-pool-3o8fhq:~# export CONTAINER_RUNTIME_ENDPOINT=unix:///run/containerd/containerd.sock
root@b300x8-pool-3o8fhq:~# DC=$(crictl ps --name nvidia-dcgm-ctr -q | head -1)
root@b300x8-pool-3o8fhq:~# crictl exec $DC dcgmi discovery -l
8 GPUs found (Active).
…
root@b300x8-pool-3o8fhq:~# crictl exec $DC dcgmi dmon -e 150,155,252 -c 1
#Entity         TMPTR        POWER             FBUSD
ID               C            W
GPU 0           29           232.926           0
GPU 1           29           235.745           0
…
root@b300x8-pool-3o8fhq:~# crictl exec $DC dcgmi diag -r 1 | grep '^| software'
| software                  | Fail                                           |    # persistence mode 未开启，见第 8、12 项
```

**端口可达性**（宿主机用 bash 的 `/dev/tcp` 测）：

| 目标 | 结果 |
|---|---|
| DCGM hostengine，Pod IP:5555 | open |
| DCGM hostengine，Service `nvidia-dcgm` 的 ClusterIP:5555 | open |
| `dcgm-exporter`，Pod IP:9400 | open；`curl http://<Pod IP>:9400/metrics` 能取到 `DCGM_FI_DEV_GPU_TEMP` 等指标（见第 10 项） |

**14. 结论：**

| 项 | 结果 |
|---|---|
| 驱动镜像（B300 版）被正确拉取并运行 | 通过 |
| MOFED 符号链接、peermem 对着宿主机 MOFED（OFED 26.01）重建并加载 | 通过；sidecar 首次加载有无害告警（第 4 项） |
| 固件、8 张 GPU、设备节点 | 通过 |
| Fabric Manager + nvlsm | 通过（NVL5+，Fabric `State: Completed`） |
| GPU 资源上报、validator、DCGM、exporter、8 卡工作负载 Pod | 通过 |
| persistence mode | 未开启，与脚本一致；`dcgmi diag -r 1` 因此报 Fail，影响已由第 12 项查清，修改建议见 [6.1](#ch6) |

没有验证的内容（多节点 NCCL 与 GPUDirect RDMA 的实际效果、`nvidia-imex` 是否需要、运维场景等）见 [6.3](#ch6-todo)。

---

<a id="ch6"></a>

## 6. 已知问题与后续

[↑ 返回顶部](#top)

### 6.1 已知问题与注意事项

| 问题 | 说明 | 建议 |
|---|---|---|
| `--no-persistence-mode` | 脚本以 `nvidia-persistenced --no-persistence-mode` 启动：守护进程在运行，但强制关闭所有 GPU 的 persistence mode，且**不持有任何 GPU 设备文件**。后果（实测）：`dcgmi diag -r 1` 报 Fail；没有其他进程持有 GPU 时 `cuInit` 约 22.7 秒（开启后约 4.3 秒）。**上游所有变体都用 `--persistence-mode`，整个上游仓库没有 `--no-persistence-mode`，也没有关闭它的理由**。详见 [persistence.md](persistence.md) | 改为 `--persistence-mode`，bump `IMAGE_REV` 重建并重新验证；**未做** |
| peermem sidecar 首次加载报警（无害） | peermem 本身安装并加载成功（第 5 章第 4 项）。sidecar 用镜像里的旧版 peermem，它是**空壳**（`init` 返回 `-EINVAL`），在主容器加载之前抢先 `modprobe`，报 `Invalid argument`，脚本降级为 `WARN`。当前无害；按源码，sidecar 单独加载**永远不会成功**，所以它无法在 peermem 被卸载后恢复模块 | 让 sidecar 也使用重建后的模块，或在镜像里提供带 MOFED 的 peermem；未验证 |
| GPU 数量写死为 8 | `EXPECTED_GPU_COUNT=8`，节点少一张卡（故障或被摘除）驱动 Pod 就起不来，整个节点没有 GPU | 要支持其他规格需改脚本并 bump `IMAGE_REV` |
| 没有 MOFED 就无法运行 | `setup_mofed_symlink` 无条件调用，缺 MOFED 直接 fatal，没有"不装 peermem 继续运行"的路径 | 仅用于带 MOFED 的 fabric 节点池 |
| 重建路径提前返回 | peermem 缺 `ib_uverbs` 时重建后直接 `return`，不再执行 `require_module nvidia/nvidia_uvm/nvidia_modeset` | 重建成功后只校验 peermem；如要强校验另外 3 个模块需改脚本 |
| `nvidia_drm` 编了不加载 | DKMS 产出了 `nvidia-drm.ko.xz`，但 `load_modules` 只加载 `nvidia`、`nvidia_uvm`、`nvidia_modeset`；卸载列表里却有 `nvidia_drm` | 无害 |
| 内核绑定 | 镜像只匹配一个内核，节点内核变了驱动 Pod 起不来（`no kernel headers`） | 固定 DOKS 版本，升级前先按新内核重建镜像 |
| keyring SHA256 硬编码 | NVIDIA 重新打包 `cuda-keyring` 后校验失败，构建终止 | 重新下载并替换哈希 |
| 驱动版本被仓库下架 | `DRIVER_VERSION` 必须是 debian13 仓库当前仍有的版本，且 20 个包要同时存在。实测 `580.173.02` 已不在仓库里（见 [2.3](#ch2-pkgs)） | 构建前用 `apt-cache madison nvidia-kernel-open-dkms` 确认，并确认 `nvlsm` 版本 |
| helm 开关与脚本假设必须一致 | 脚本不读取 Operator 注入的 `GPU_DIRECT_RDMA_ENABLED`、`USE_HOST_MOFED`、`KERNEL_MODULE_TYPE`，直接假设需要 RDMA 和 MOFED、固定用开源模块。因此关掉 `driver.rdma.enabled` 脚本仍会要求 MOFED 而 fatal，改 `driver.kernelModuleType` 也不起作用 | 本镜像只能配 `driver.rdma.enabled=true`、`useHostMofed=true` 使用（见 [6.2](#ch6-upstream)） |
| `dcgm-exporter` 启动时重启 | 先于 `nvidia-dcgm` hostengine 启动，连接 `nvidia-dcgm:5555` 失败后退出重试（实测重启 2–3 次） | 无需处理，自愈 |

<a id="ch6-upstream"></a>

### 6.2 与 NVIDIA 官方驱动容器的差异

NVIDIA 官方的通用驱动容器（上游项目 `gpu-driver-container`，这里对照其 Ubuntu 24.04 版的 `nvidia-driver` 脚本）和本文的自建镜像，设计上有几处不同。上游脚本我读过源码（Fabric Manager 和快速路径等对照 Ubuntu 24.04 版；persistence 的参数对照了所有变体），**没有在本集群上运行过上游镜像**；"本集群实测"列是本文自己的镜像在本集群上的结果。

**设计取舍：构建时预编译，还是运行时编译**

| | 官方驱动容器 | 本文镜像 |
|---|---|---|
| 驱动来源 | NVIDIA `.run` 安装器（`NVIDIA-Linux-<arch>-<版本>.run`） | Debian apt 包（`nvidia-kernel-open-dkms` 等） |
| 模块编译时机 | **运行时**：`init` 先 `_install_prerequisites`（用 `apt-get` 装当前内核的头文件、内核映像和模块文件），再 `_install_driver` 调安装器编译 | **构建时**用 DKMS 预编译；只有 peermem 在运行时重建 |
| 内核适配 | 按节点 `uname -r` 运行时适配，同一镜像可用于不同内核 | 构建时绑定 `TARGET_KERNEL`，节点内核变了必须重建镜像 |
| 对环境的要求 | 运行时要能访问 apt 源（脚本里有 `apt-get install`） | 运行时不需要装包（头文件已在镜像里） |
| 启动 | 慢（要装前置包、编译） | 本集群实测约 73 秒（含 peermem 重建）；纯预编译路径没有单独测 |

这是设计取舍，不是错误。本文的做法在 DOKS 上可以接受，前提是内核由 DO 控制、升级可控（固定 DOKS 版本，升级前先重建镜像）；代价就是 [6.1](#ch6) 里的"内核绑定"。

**其他差异与本集群实测**

| 项 | 官方脚本 | 本文脚本 | 本集群实测与结论 |
|---|---|---|---|
| `nvidia-persistenced` 参数 | `--persistence-mode` | `--no-persistence-mode --user root` | 影响见 [persistence.md](persistence.md)。上游所有变体都用 `--persistence-mode`，建议改成官方写法 |
| 加载 `nvidia` 前预加载模块 | `modprobe -a i2c_core ipmi_msghandler ipmi_devintf` | 没有 | 节点上 `lsmod` 没有 ipmi 相关模块，`nvidia` 仍加载成功；`nvidia.ko` 的 `depends` 只有 `drm`（softdep 是 `ecdh_generic`、`ecdsa_generic`），加载不依赖它们。官方预加载的目的本文没有核实。**目前无需处理** |
| `DRIVER_BRANCH` | 脚本据此分支（如 `>=550` 加 `--skip-module-load`、`>=615` 不支持闭源模块、`<560` 选内核类型） | 不使用 | Operator 给驱动容器注入的环境变量是 `NODE_NAME`、`NODE_IP`、`KERNEL_MODULE_TYPE=auto`、`GPU_DIRECT_RDMA_ENABLED=true`、`USE_HOST_MOFED=true`、`DRIVER_CONFIG_DIGEST`，**没有 `DRIVER_BRANCH`**。部署成功，无需处理 |
| 读取 Operator 注入的环境变量 | 读取并据此决定行为 | **一个都不读取** | 本文脚本直接检查 MOFED 目录、直接假设需要 RDMA。**含义：** helm 的 `driver.rdma.*` 与脚本的假设必须手工保持一致；关掉 `rdma.enabled` 后脚本仍会要求 MOFED 而 fatal（见 [6.1](#ch6)） |
| 内核模块类型 | 用 `nvidia-installer --print-recommended-kernel-module-type` 或按分支选开源/闭源 | 固定装开源的 `nvidia-kernel-open-dkms` | Operator 注入了 `KERNEL_MODULE_TYPE=auto`，但脚本不读取，所以 helm 的 `driver.kernelModuleType` 对本镜像**不起作用** |
| 子命令 | `init`、`reload_nvidia_peermem`、`probe_nvidia_peermem` | 三个都实现 | 无差异 |
| 判断是否 NVL5+ | 遍历 `/sys/class/infiniband/*/device/vpd`，有 `SW_MNG` 即为 NVL5+（与 `nvidia-fabricmanager-start.sh` 用的标记一致，该脚本在本集群日志里打印了 `Detected NVL5+ system`） | 写死假设是 NVL5+ | 本集群就是 NVL5+，无影响；换到别的机型时会走错路径 |
| Fabric Manager 的分支 | NVL5+ 调启动脚本；NVLink4 及以下的 NVSwitch 直接 `nv-fabricmanager -c .../fabricmanager.cfg`；都不是则不启动 | 只有 NVL5+ 一条路，没有降级 | 同上 |
| 启动 FM 前等待模块 | 轮询等 `mlx5_core` 和 `ib_umad` 都已加载（每 10 秒） | 不等 | 节点上这两个模块都已加载，无影响；若节点启动慢于驱动 Pod，可能有竞态（**推断**） |
| 传给启动脚本的参数 | 显式传 `--fm-config-file`、`--fm-pid-file`、`--nvlsm-config-file`、`--nvlsm-pid-file` | 全用默认值 | 实测默认路径与上游一致（`/usr/share/nvidia/nvlsm/nvlsm.conf`、`/var/run/nvidia-fabricmanager/nvlsm.pid`、`fabricmanager.cfg` 在 `/usr/share/nvidia/nvswitch/`），无影响 |
| 配置 Fabric Manager | 环境变量 `NVFM_CONFIG_<字段>` 改写 `fabricmanager.cfg`；`NVFM_CONFIG_FABRIC_MODE=1` 时 FM 启动后执行 `nvidia-smi -r` 清理残留分区状态 | 不支持 | 本文没有配置 FM 的需求，无影响；需要时要补这段逻辑 |
| 停止守护进程 | 通过 pid 文件依次停 persistenced、FM、`nvlsm`（SIGTERM，各等约 5 秒，停不掉就失败），再卸载模块 | 停 FM 和 persistenced（各等最多 30 秒，超时 SIGKILL），**不停 `nvlsm`** | 差异已确认；对节点的实际影响没有测 |
| Pod 重启时是否重载模块 | 快速路径：用 Operator 注入的 `DRIVER_CONFIG_DIGEST` 与上次保存的值比较，驱动已按相同配置加载就跳过卸载重载，只做用户态安装 | 总是卸载并重载，并重建 peermem | 我们的驱动容器里能看到 `DRIVER_CONFIG_DIGEST`，脚本没有读取；Pod 重启时多一次重载与重建，耗时没有单独测 |
| `.driver-daemons-status` | 启动时写 `NotReady`，守护进程起来后写 `Ready`（位于 `/run/nvidia/validations/`）；Operator 的 preStop 会删除它 | 不写 | 不是必需：本集群验证全部通过，`/run/nvidia/validations/` 下有 `driver-ready`、`nvidia-peermem-ready`、`toolkit-ready`、`plugin-ready`、`cuda-ready`。只在 Operator 的驱动 DaemonSet 里找到这一处引用，没有查其他组件是否读取 |
| 容器用户 | 以 root 运行 | `--user root` 多余 | Dockerfile 没有 `USER` 指令，实测驱动容器 `runAsUser` 为空、`privileged=true`，默认就是 root；`--user root` 多余但无害 |
| `libnvidia-sandboxutils`、`libnvidia-pkcs11-openssl3` | — | 都装了 | 它们是否必须没有验证；装上没有妨碍（validator、8 卡 Pod 均通过） |

<a id="ch6-todo"></a>

### 6.3 未验证与后续

| 项 | 状态 |
|---|---|
| 节点内 8 卡 NCCL all-reduce、CUDA 计算 | 未做（计划的下一步） |
| 多节点 NCCL、GPUDirect RDMA 的实际带宽 | 未验证：集群只有一个 GPU 节点 |
| DMA-BUF 路径在本节点是否可用 | 部分验证：GPU 驱动**可以**把显存导出成 dma-buf（实测，导出名 `nv_dmabuf`），宿主机 RDMA 栈**具备**导入接口（`ib_umem_dmabuf_*`、`ibv_reg_dmabuf_mr`）；**未验证**的是端到端注册和 NCCL。官方（GPU Operator 文档）把 DMA-BUF 列为推荐路径、把 `driver.rdma.enabled=true`（peermem）称为 legacy。内核配置里 `CONFIG_PCI_P2PDMA`、`CONFIG_DMABUF_MOVE_NOTIFY` 未设置，但 NVIDIA 导出方源码并不引用它们，导入方是否依赖未验证。改用 DMA-BUF 路径还需要改 `nvidia-driver` 脚本（它把 peermem 和 MOFED 当成必需项）。详见 [DMA-BUF.md](DMA-BUF.md) |
| `nvidia-imex` 是否需要运行 | 未验证：镜像里有，脚本没启动，进程未运行 |
| 改为 `--persistence-mode` 后重建镜像的效果 | 未做：要确认对 Fabric Manager、peermem 的加载顺序和驱动卸载没有副作用 |
| 按上游补齐脚本：停 `nvlsm`、读取 `DRIVER_CONFIG_DIGEST` 走快速路径、启动 FM 前等待 `mlx5_core`/`ib_umad` | 未做：本集群当前不受影响，属于健壮性改进（见 [6.2](#ch6-upstream)） |
| 节点重启、Pod 重建后是否再次重编译 peermem | 未验证 |
| 新增节点、内核升级、卸载重装 Operator | 未验证 |
| 驱动 Pod 重建时 peermem 重建的耗时 | 只测了一次，约 73 秒（含重建） |

---

<a id="appendix-a"></a>

## 附录 A：最短复现路径

[↑ 返回顶部](#top)

> 命令以正文为准（括号里是对应章节）。前提：本机有 `docker`、`kubectl`、`helm`、`doctl`，能访问 Docker Hub（推送镜像）、DigitalOcean 和 NVIDIA 的 helm 仓库。镜像要按集群 GPU 节点的内核构建，所以先建集群、再读内核。

**1. 创建集群（[3.1](#ch3)）**

```bash
doctl kubernetes cluster create rs-mkc1-operator-advance \
  --region mkc1 --version 1.36.0-do.2 \
  --enable-nvidia-gpu-device-plugin=false \
  --node-pool "name=rs-cpu-pool;size=s-4vcpu-16gb-320gb-intel;count=1" \
  --node-pool "name=b300x8-pool;size=gpu-b300x8-2304gb-lc-fabric-contracted;count=1;label=doks.digitalocean.com/use-base-image=true" \
  --tag "rs-test"
```

**2. 按集群内核构建并推送驱动镜像（[2.1](#ch2-build)）**

```bash
KVER=$(kubectl get nodes -l doks.digitalocean.com/gpu-brand=nvidia \
        -o jsonpath='{.items[0].status.nodeInfo.kernelVersion}')    # 6.12.94+deb13-amd64
K=${KVER%%+*}                                                       # 6.12.94
TAG=590.48.01-v11-k${K//./}-debian13                                # 590.48.01-v11-k61294-debian13
docker build --build-arg TARGET_KERNEL=$KVER --build-arg TARGET_KERNEL_PKG_VER=${K}-1 \
  -t richardxgf/nvidia-driver:$TAG .
docker push richardxgf/nvidia-driver:$TAG
```

**3. 确认 GPU 节点的前提（[4.4](#ch4-node)）**：节点上应已有 MOFED，且没有任何 NVIDIA 驱动。

```bash
ssh root@<GPU 节点 IP>
ls /usr/src/ofa_kernel-dkms/x86_64/$(uname -r)/Module.symvers     # 存在
lsmod | grep -E '^(mlx5_ib|ib_uverbs)'                             # 已加载
lsmod | grep -c nvidia                                              # 0
```

**4. 安装 GPU Operator（[4.1](#ch4)）**

```bash
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia && helm repo update
helm install --wait gpu-operator nvidia/gpu-operator --version v26.7.0 \
  --namespace gpu-operator --create-namespace \
  --set driver.enabled=true --set driver.repository=docker.io/richardxgf \
  --set driver.image=nvidia-driver --set driver.version=590.48.01-v11-k61294 \
  --set driver.rdma.enabled=true --set driver.rdma.useHostMofed=true \
  --set toolkit.enabled=true --set devicePlugin.enabled=true \
  --set dcgm.enabled=true --set dcgmExporter.enabled=true \
  --set gfd.enabled=true --set nfd.enabled=true --set migManager.enabled=false \
  --set 'daemonsets.tolerations[0].key=nvidia.com/gpu' \
  --set 'daemonsets.tolerations[0].operator=Exists' \
  --set 'daemonsets.tolerations[0].effect=NoSchedule'
```

**5. 验证（[第 5 章](#ch5)）**

```bash
kubectl get clusterpolicy -o jsonpath='{.items[0].status.state}'         # ready
kubectl -n gpu-operator get pods                                          # 驱动 Pod 2/2，validator Completed
D=$(kubectl -n gpu-operator get pod -l app=nvidia-driver-daemonset -o name)
kubectl -n gpu-operator logs $D -c nvidia-driver-ctr | tail -5            # Driver pod is ready
kubectl get node -l doks.digitalocean.com/gpu-brand=nvidia \
  -o jsonpath='{.items[0].status.allocatable.nvidia\.com/gpu}'            # 8
kubectl -n gpu-operator exec ${D#pod/} -c nvidia-driver-ctr -- nvidia-smi -L   # 8 张 B300
kubectl apply -f 01-gpu-alloc-8.yaml && kubectl logs gpu-alloc-8         # 容器内 8 张 GPU、NV18

# 宿主机视角（ssh 到 GPU 节点，第 5 章第 13 项）
chroot /run/nvidia/driver nvidia-smi -L
cat /proc/driver/nvidia/version
```

---

<a id="appendix-b"></a>

## 附录 B：原始输出

[↑ 返回顶部](#top)

<a id="appendix-b1"></a>

### B.1 驱动部署后的 Pod 完整列表（第 5 章第 2 项）

```bash
$ kubectl -n gpu-operator get pods -o wide
NAME                                                          READY  STATUS     RESTARTS  NODE
gpu-feature-discovery-2b8gh                                   1/1    Running    0         b300x8-pool-3o8fhq
gpu-operator-6cd4764cbf-5jlv2                                 1/1    Running    0         rs-cpu-pool-3o8fhm
gpu-operator-node-feature-discovery-gc-…                      1/1    Running    0         rs-cpu-pool-3o8fhm
gpu-operator-node-feature-discovery-master-…                  1/1    Running    0         rs-cpu-pool-3o8fhm
gpu-operator-node-feature-discovery-worker-ml55r              1/1    Running    0         b300x8-pool-3o8fhq
gpu-operator-node-feature-discovery-worker-p7pgw              1/1    Running    0         rs-cpu-pool-3o8fhm
nvidia-container-toolkit-daemonset-zwp67                      1/1    Running    0         b300x8-pool-3o8fhq
nvidia-cuda-validator-gl9mw                                   0/1    Completed  0         b300x8-pool-3o8fhq
nvidia-dcgm-exporter-9bqsx                                    1/1    Running    3         b300x8-pool-3o8fhq
nvidia-dcgm-s6mh4                                             1/1    Running    0         b300x8-pool-3o8fhq
nvidia-device-plugin-daemonset-t26dd                          1/1    Running    0         b300x8-pool-3o8fhq
nvidia-driver-daemonset-q4z9x                                 2/2    Running    0         b300x8-pool-3o8fhq
nvidia-operator-validator-2pm78                               1/1    Running    0         b300x8-pool-3o8fhq
```

<a id="appendix-b2"></a>

### B.2 部署前集群的 `kubectl get all -A`（3.2）

```bash
$ kubectl get all -A
NAMESPACE     NAME                                       READY   STATUS    RESTARTS      AGE
kube-system   pod/cilium-2g7lq                           2/2     Running   0             78m
kube-system   pod/cilium-f58qv                           2/2     Running   0             64m
kube-system   pod/coredns-869c9f5ffb-b6crz               1/1     Running   0             63m
kube-system   pod/coredns-869c9f5ffb-svt9d               1/1     Running   0             77m
kube-system   pod/csi-do-node-7h9n5                      2/2     Running   0             74m
kube-system   pod/csi-do-node-f22nv                      2/2     Running   0             64m
kube-system   pod/do-node-agent-plhjv                    1/1     Running   0             74m
kube-system   pod/do-node-agent-ptzvg                    1/1     Running   0             64m
kube-system   pod/doks-telemetry-config-reloader-ppcmx   1/1     Running   0             78m
kube-system   pod/doks-telemetry-config-reloader-x2z87   1/1     Running   0             64m
kube-system   pod/hubble-relay-64b8659f77-snbpl          1/1     Running   1 (75m ago)   80m
kube-system   pod/hubble-ui-5bb8b9bd74-4c2tf             2/2     Running   0             80m
kube-system   pod/konnectivity-agent-5fb8c78b97-tp574    1/1     Running   0             80m
kube-system   pod/konnectivity-agent-5fb8c78b97-vhmgz    1/1     Running   0             80m
kube-system   pod/rdma-shared-dp-ds-ttmdk                1/1     Running   0             64m

NAMESPACE     NAME                     TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                  AGE
default       service/kubernetes       ClusterIP   10.132.96.1      <none>        443/TCP                  81m
kube-system   service/cilium-agent     ClusterIP   None             <none>        9964/TCP                 80m
kube-system   service/hubble-metrics   ClusterIP   None             <none>        9965/TCP                 80m
kube-system   service/hubble-peer      ClusterIP   10.132.120.154   <none>        443/TCP                  80m
kube-system   service/hubble-relay     ClusterIP   10.132.126.180   <none>        80/TCP                   80m
kube-system   service/hubble-ui        ClusterIP   10.132.111.92    <none>        80/TCP                   80m
kube-system   service/kube-dns         ClusterIP   10.132.96.10     <none>        53/UDP,53/TCP,9153/TCP   77m

NAMESPACE     NAME                                                       DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODESELECTOR                                                                                                  AGE
kube-system   daemonset.apps/cilium                                      2         2         2       2            2           kubernetes.io/os=linux                                                                                         80m
kube-system   daemonset.apps/csi-do-node                                 2         2         2       2            2           kubernetes.io/os=linux                                                                                         74m
kube-system   daemonset.apps/do-node-agent                               2         2         2       2            2           kubernetes.io/os=linux                                                                                         74m
kube-system   daemonset.apps/do-node-agent-amd-device-metrics-exporter   0         0         0       0            0           doks.digitalocean.com/gpu-brand=amd,kubernetes.io/os=linux                                                     74m
kube-system   daemonset.apps/do-node-agent-nvidia-dcgm-exporter          0         0         0       0            0           doks.digitalocean.com/gpu-brand=nvidia,doks.digitalocean.com/nvidia-dcgm-enabled=true,kubernetes.io/os=linux   74m
kube-system   daemonset.apps/doks-telemetry-config-reloader              2         2         2       2            2           kubernetes.io/os=linux                                                                                         80m
kube-system   daemonset.apps/rdma-shared-dp-ds                           1         1         1       1            1           doks.digitalocean.com/is-gpu-fabric-connected=true,kubernetes.io/os=linux                                      73m

NAMESPACE     NAME                                 READY   UP-TO-DATE   AVAILABLE   AGE
kube-system   deployment.apps/coredns              2/2     2            2           77m
kube-system   deployment.apps/hubble-relay         1/1     1            1           80m
kube-system   deployment.apps/hubble-ui            1/1     1            1           80m
kube-system   deployment.apps/konnectivity-agent   2/2     2            2           80m

NAMESPACE     NAME                                            DESIRED   CURRENT   READY   AGE
kube-system   replicaset.apps/coredns-869c9f5ffb              2         2         2       77m
kube-system   replicaset.apps/hubble-relay-64b8659f77         1         1         1       80m
kube-system   replicaset.apps/hubble-ui-5bb8b9bd74            1         1         1       80m
kube-system   replicaset.apps/konnectivity-agent-5fb8c78b97   2         2         2       80m
```
