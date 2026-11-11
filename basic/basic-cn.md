<a id="top"></a>

# NVIDIA GPU Operator - 单 GPU 节点（DOKS + 自建驱动镜像）

## 本文简介

本文记录在 DigitalOcean Kubernetes（DOKS）上，用**自建驱动容器镜像**部署 NVIDIA GPU Operator 的完整过程：每个 GPU 节点为单张 H100，节点基础镜像是不带任何 NVIDIA 软件的 Debian 13 裸镜像，驱动不装在宿主机上，而是由 GPU Operator 的 `nvidia-driver-daemonset` 在容器里编译、加载并发布。

内容从"怎么做"到"为什么"依次展开：先构建驱动镜像、创建集群、部署 Operator 并验证，再用真实推理负载（vLLM + Qwen3-8B）做业务验证，最后沉淀工作原理、运维场景、排障经验和已知局限。

**环境与关键版本**

| 项 | 值 |
|---|---|
| 集群 | `rs-nyc2-operator-basic`，nyc2，K8s `1.36.0-do.2` |
| 节点 | 2 × `gpu-h100x1-80gb`（单卡 H100），1 × `s-4vcpu-16gb-320gb-intel`（CPU） |
| 节点系统 | Debian 13 (trixie)，内核 `6.12.94+deb13-amd64`，containerd 2.2.3 |
| NVIDIA 驱动 | `590.48.01`（开源内核模块，DKMS 编译） |
| GPU Operator | `gpu-operator-v26.7.0`（含独立的 DCGM hostengine，`dcgm.enabled=true`） |
| 驱动镜像 | `richardxgf/nvidia-driver:590.48.01-v01_h100-k61294-debian13`（Docker Hub 公开仓库） |

**本目录文件**

| 文件 | 作用 |
|---|---|
| [Dockerfile](Dockerfile) / [Dockerfile.cn](Dockerfile.cn) | 驱动镜像构建文件（英文 / 中文注释） |
| [nvidia-driver](nvidia-driver) / [nvidia-driver.cn](nvidia-driver.cn) | 驱动容器的 entrypoint 脚本（英文 / 中文注释） |
| [01-gpu-alloc-1.yaml](01-gpu-alloc-1.yaml) | 最小 GPU 冒烟测试 Pod（第 4 章第 8 项），验证 device plugin 上报与 toolkit 注入 |
| [qwen3-8b-2.yaml](qwen3-8b-2.yaml) | 业务验证用的 vLLM + Qwen3-8B 部署清单 |

## 目录

| 章节 | 内容 |
|---|---|
| [1. 制作驱动镜像](#ch1) | 构建命令、Dockerfile 与 `nvidia-driver` 脚本做了什么、为什么只装 15 个包、apt solver 坑 |
| [2. 创建 DOKS 集群](#ch2) | `doctl` 创建命令、内核版本对应关系、集群初始状态 |
| [3. 部署 GPU Operator](#ch3) | `helm install` 命令、参数说明、驱动镜像 tag 的 OS 后缀如何拼接 |
| [4. 部署后验证](#ch4) | 10 项检查：ClusterPolicy、Pod、驱动日志、GPU 资源、节点标签、`nvidia-smi`（Pod 内 / 宿主机）、`dcgmi` 与 DCGM 指标 |
| [5. 业务验证](#ch5) | 部署 vLLM + Qwen3-8B，逐 Pod 与经 Service 的推理测试 |
| [6. 工作原理](#ch6) | 组件启动顺序、GPU 传给 Pod 的链路、CDI、驱动路径、是否需要重启、容器内装驱动的复杂度、DCGM 三个角色的关系 |
| [7. 运维场景](#ch7) | 节点重启、节点删除、新增节点、卸载与重装 GPU Operator |
| [8. 排障经验与已知局限](#ch8) | 常见坑与排查思路、已知局限与建议 |

---

<a id="ch1"></a>

## 1. 制作驱动镜像

[↑ 返回顶部](#top)

DOKS GPU 节点使用零 NVIDIA 软件的裸基础镜像（Debian 13），不预装任何驱动。需要自行构建一个驱动容器镜像，由 GPU Operator 的 `nvidia-driver-daemonset` 在每个 GPU 节点上拉起，在容器内完成驱动的编译、加载和发布。

### 1.1 构建与推送

```bash
$ docker build \
  --build-arg TARGET_KERNEL=6.12.94+deb13-amd64 \
  --build-arg TARGET_KERNEL_PKG_VER=6.12.94-1 \
  -t richardxgf/nvidia-driver:590.48.01-v01_h100-k61294-debian13 .

# https://hub.docker.com/repository/docker/richardxgf/nvidia-driver/tags
# richardxgf/nvidia-driver:590.48.01-v01_h100-k61294-debian13

$ docker push richardxgf/nvidia-driver:590.48.01-v01_h100-k61294-debian13
```

镜像 tag 里编码了内核号（`k61294`），因为镜像里的 DKMS 模块是为这一个内核预编译的，必须与集群节点内核一致（见 [8.2 已知局限](#ch8-limits)）。

### 1.2 [Dockerfile](Dockerfile.cn) 做了什么

| 步骤 | 内容 | 为什么 |
|------|------|--------|
| 安装编译工具链 | `build-essential`、`dkms`、`kmod` | DKMS 编译 NVIDIA 内核模块，以及 `modprobe`/`lsmod` 等模块管理命令 |
| 安装设备检测工具 | `pciutils` | 提供 `lspci`，用于 GPU 设备检测（如 `lspci -d 10de:` 确认 NVIDIA 设备） |
| 安装精确的内核头文件 | `linux-headers-${TARGET_KERNEL}=${TARGET_KERNEL_PKG_VER}` | 只匹配集群正在运行的这一个内核；装 `linux-headers-amd64` 元包会拉入额外内核，浪费构建时间 |
| 添加 NVIDIA CUDA 仓库 | 下载 `cuda-keyring_1.1-1_all.deb`，SHA256 校验后安装 | GPG 签名验证 NVIDIA 仓库包的完整性；SHA256 防篡改 |
| 安装 15 个驱动包（逐个锁定版本） | `nvidia-kernel-open-dkms`、`libcuda1`、`libnvidia-ml1`……全部 `=${DRIVER_VERSION}-1` | 绕过 `nvidia-open` 元包，只选计算必需的子集；显式锁定每个包避免 apt solver 3.0 的传递依赖解析 bug（见 [1.4](#ch1-solver)） |
| 验证 DKMS 编译结果 | `ls -la /lib/modules/${TARGET_KERNEL}/updates/dkms/` | 确认 `nvidia.ko`、`nvidia_uvm.ko`、`nvidia_modeset.ko` 已产出，构建期发现问题而非运行时 |
| 暂存 GSP 固件 | 从 `/lib/firmware/nvidia` 拷贝到 `/opt/nvidia-firmware` | Operator 用 hostPath 挂载覆盖了 `/lib/firmware`，运行时不可见，需提前暂存 |
| 提取 `nvidia-smi` | 下载 `nvidia-driver-cuda` 包，只提取二进制，不安装 | 保留调试工具，避免拉入 X11/Wayland 显示栈 |
| 设置 entrypoint | `nvidia-driver` 脚本 | 容器启动时的入口，负责在宿主机上完成驱动加载 |
| 设置环境变量 | `NVIDIA_VISIBLE_DEVICES=void` | 告诉 nvidia-container-toolkit 不要把 GPU 设备挂载进驱动容器本身，避免混淆 |

> **关于 `DRIVER_VERSION`：** 必须是 NVIDIA 的 `debian13` CUDA 仓库里**当前仍在发布**的版本，旧版本会随时间被清理（如 `580.173.02` 已被移除）。构建前用 `apt-cache madison nvidia-kernel-open-dkms | head` 确认。`590.48.01` 是统一驱动分支，同时支持 Hopper（sm_90a）和 Blackwell。

### 1.3 为什么只装 15 个包，而不是 `apt install nvidia-open`

在一台普通 VM 上直接装驱动，一行 `apt install nvidia-open` 即可：`nvidia-open` 是**元包**，apt 会自动解析出 50+ 个包。Dockerfile 绕过它，手动挑出计算必需的 15 个并逐个锁定版本，原因有三：

1. **元包拉入了不需要的包**：依赖链包含 OpenGL（`libnvidia-gl-*`）、X11 驱动（`xserver-xorg-video-nvidia`）、视频编码（`libnvidia-encode-*`）等，GPU 计算节点不需要显示栈。
2. **版本锁定**：只锁元包自身，传递依赖可能被解析到更新的驱动版本线上，导致冲突。
3. **Debian 13 apt solver 3.0 的 bug**：隐式依赖会被先解析成最新版再核对版本锁，所以必须显式列出并锁定（见 [1.4](#ch1-solver)）。

| | VM 直接装 | Dockerfile |
|---|---|---|
| 写法 | `apt install nvidia-open` | 15 个包逐个锁定版本 |
| 拉入的包 | 50+（含 GL、X11、编解码） | 15 个计算必需的包 |
| 版本控制 | apt 选最新版 | 全部锁定 `=${DRIVER_VERSION}-1` |
| 本质 | 省事（元包自动解决依赖） | 可控（绕过元包，手选 + 版本锁定） |

**不包含的包**（单卡 H100 无 NVLink / NVSwitch / RDMA，不需要）：`nvidia-fabricmanager`（NVSwitch 管理）、`nvlsm`（NVLink 子网管理）、`nvidia-imex`（RDMA 内存固定）、`libnvidia-nscq`（NVSwitch 配置查询）、`infiniband-diags`（InfiniBand 诊断）。

**怎么知道 15 个包够用？** 靠实测：vLLM 加载 Qwen3-8B 做推理，会走完整链路（CUDA context 初始化 → PyTorch GPU tensor → cuBLAS 矩阵运算 → CUDA graph capture → 显存分配）。缺任何一个 `.so` 都会在启动时直接报错，例如 `OSError: libcuda.so.1: cannot open shared object file`。没报错，就是够了（见 [5. 业务验证](#ch5)）。

**隐患：** 这个包集合只验证了"推理"这一类 workload。换场景（CUDA MPS、NVDEC 硬解码、TensorRT 等）可能缺库，需要补包。

<a id="ch1-solver"></a>

### 1.4 Debian 13 apt solver 3.0 的传递依赖 bug（为什么必须逐个锁定版本）

**现象：** 构建时在安装驱动包那一步报错：

```
The following packages have unmet dependencies:
 libcuda1 : Depends: libnvidia-pkcs11-openssl3 (= 590.48.01-1) but 615.71.09-2 is to be installed
E: Unable to correct problems, you have held broken packages.
E: The following information from --solver 3.0 may provide additional context:
   Unable to satisfy dependencies. Reached two conflicting decisions:
   1. libnvidia-pkcs11-openssl3:amd64=590.48.01-1 is not selected for install
   2. libnvidia-pkcs11-openssl3:amd64=590.48.01-1 is selected for install because:
      1. libcuda1:amd64=590.48.01-1 is selected for install
      2. libcuda1:amd64=590.48.01-1 Depends libnvidia-pkcs11-openssl3 (= 590.48.01-1)
```

第一反应容易误判成"这个版本已经从仓库下架了"，但 `apt-cache madison libnvidia-pkcs11-openssl3` 查过，`590.48.01-1` **确实存在**。

**根因：** 其他 14 个包都显式写了 `=${DRIVER_VERSION}-1`，唯独 `libnvidia-pkcs11-openssl3` 没有列出，只作为 `libcuda1` 的传递依赖存在（`libcuda1` 的 `Depends` 里写死了 `= 590.48.01-1`，版本锁本身没问题）。Debian 13 的 apt 默认启用新的依赖解析器（`--solver 3.0`），实测行为是：**对没有被命令行显式请求、只作为别人依赖出现的包**，它会先选仓库里的最新版本（这里是 `615.71.09-2`），回头核对其他包的版本约束时不满足，也不自动降级重试，直接报"两个冲突的决定"退出。

换句话说：同一个版本锁，被"显式请求"的包严格遵守，被"隐式带出来"的包却可能先被解析成最新版，导致自相矛盾。

**验证过程**（如何确认是这个原因，而不是版本下架）：

1. 用干净的 `debian:trixie` 容器 + 官方 `cuda-keyring`，跑 `apt-cache madison libnvidia-pkcs11-openssl3`，确认 `590.48.01-1` 在列表里。
2. 用 `apt-get install -y --no-install-recommends -s <包列表>`（`-s` 即 simulate，不改动系统）做排除法：不显式加该包 → 复现冲突；显式加上 `libnvidia-pkcs11-openssl3=${DRIVER_VERSION}-1` → 全部包干净解析到同一版本。
3. 跑一次 `docker build --no-cache` 完整构建，确认 DKMS 编译、模块签名、镜像导出全部成功。

**修复：** 把 `libnvidia-pkcs11-openssl3=${DRIVER_VERSION}-1` 也加进 `apt-get install` 的命令行，让它与其他包一样变成"显式请求"：

```dockerfile
RUN apt-get install -y --no-install-recommends \
      nvidia-kernel-open-dkms=${DRIVER_VERSION}-1 \
      ...
      libnvidia-ptxjitcompiler1=${DRIVER_VERSION}-1 \
      libnvidia-pkcs11-openssl3=${DRIVER_VERSION}-1 \
      libnvidia-gpucomp=${DRIVER_VERSION}-1 \
      ...
```

**通用教训：** 锁版本不能只锁"直接需要的包"，还要锁它们依赖的包，哪怕上游 `Depends` 已经写死了版本。排查思路：

- 报错里出现 `X Depends Y (= 版本) but 另一个版本 is to be installed`，且 `Y` **不在**自己的 `apt-get install` 命令行里 → 大概率是这个 bug，把 `Y` 显式加进命令行并锁成同一版本。
- 同样的 `Reached two conflicting decisions` 出现在其他包上，方法一样。
- 不要一看到"but 另一个版本 is to be installed"就以为版本下架，先用 `apt-cache madison` 确认版本是否存在。

### 1.5 [nvidia-driver](nvidia-driver.cn) 脚本做了什么

这是驱动容器的 entrypoint，被 GPU Operator 调用（`init` 子命令）。执行流程严格串行：

```
1. build_modules          — 校验 DKMS 预编译的模块是否存在，缺失则运行时重建
         ↓
2. publish_firmware       — 将暂存的 GSP 固件拷贝到 /lib/firmware/nvidia
         ↓
3. set_firmware_search_path — 告诉内核固件搜索路径：写 /sys/module/firmware_class/parameters/path
         ↓
4. unload_modules_if_loaded — 如果已有 NVIDIA 模块（前一个驱动 Pod 残留），先卸载清理
         ↓
5. load_modules           — modprobe nvidia → nvidia_uvm → nvidia_modeset（加载到宿主机内核）
         ↓
6. create_device_nodes    — 在宿主机 /dev 和容器 /dev 下创建 /dev/nvidia* 设备节点
         ↓
7. publish_driver_root    — mount --rbind / /run/nvidia/driver（发布驱动根文件系统供 CDI 使用）
         ↓
8. start_persistenced     — 启动 nvidia-persistenced，保持驱动常驻
         ↓
9. signal_ready           — 写入 .driver-ctr-ready，通知 GPU Operator 驱动就绪
         ↓
10. sleep loop            — 挂起，保持 Pod 存活（驱动已加载到宿主机内核，容器不能退出）
```

> `build_modules` 的"缺失则运行时重建"只是兜底：镜像里只安装了目标内核的 headers，节点内核与 `TARGET_KERNEL` 不一致时，运行时重建能否成功**没有实测**，推断是不能（见 [8.2](#ch8-limits)）。

**一句话总结：** 这个脚本在容器内把 NVIDIA 驱动的内核模块加载到宿主机内核中，创建设备节点，发布驱动库，然后挂起保持 Pod 存活，让裸系统 GPU 节点无需重启、无需在宿主机上装任何软件，就能让 Kubernetes 调度 GPU 工作负载。

**为什么容器内执行 `modprobe` 能影响宿主机？** 驱动 Pod 以特权模式运行，共享宿主机内核：容器内的 `modprobe` 直接操作宿主机那个唯一的运行中内核。同理，`mknod` 通过 `/proc/1/root/dev` 在宿主机创建设备节点。

**两个容易忽略的点：**

- `create_device_nodes` 同时操作宿主机的 `/dev`（`/proc/1/root/dev`）和容器自己的 `/dev`。容器的 `/dev` 是独立 tmpfs，只操作容器侧的话，后面的工作负载容器看不到设备节点。
- `publish_driver_root` 的 bind-mount 把驱动容器整个根文件系统暴露在宿主机的 `/run/nvidia/driver` 下，CDI spec 通过这个路径将非标准路径 remap 回容器内标准路径（见 [6.3](#ch6-cdi)）。

---

<a id="ch2"></a>

## 2. 创建 DOKS 集群

[↑ 返回顶部](#top)

### 2.1 创建命令

```bash
# 1.36.3-do.0 -> 6.12.96
# 1.36.0-do.2 -> 6.12.94

$ doctl kubernetes cluster create rs-nyc2-operator-basic \
  --region nyc2 \
  --version 1.36.0-do.2 \
  --enable-nvidia-gpu-device-plugin=false \
  --node-pool "name=rs-cpu-pool;size=s-4vcpu-16gb-320gb-intel;count=1" \
  --node-pool "name=h100-pool;size=gpu-h100x1-80gb;count=2;label=doks.digitalocean.com/use-base-image=true" \
  --tag "rs-test"
```

- K8s 版本决定节点内核：`1.36.3-do.0` 对应内核 `6.12.96`，`1.36.0-do.2` 对应 `6.12.94`。本文选后者，与 Dockerfile 的 `TARGET_KERNEL` 一致。
- `--enable-nvidia-gpu-device-plugin=false`：关闭 DOKS 自带的 NVIDIA device plugin，改由 GPU Operator 部署（按参数名理解，未对照 DOKS 官方文档核实）。
- `label=doks.digitalocean.com/use-base-image=true`：让 GPU 节点使用零 NVIDIA 软件的裸基础镜像（按标签名和实际节点状态推断，未对照 DOKS 官方文档核实）。

### 2.2 集群检查

```bash
$ kubectl get nodes -o wide
NAME                 STATUS   ROLES    AGE     VERSION   INTERNAL-IP   EXTERNAL-IP       OS-IMAGE                       KERNEL-VERSION                CONTAINER-RUNTIME
h100-pool-3o32af     Ready    <none>   11m     v1.36.0   10.100.0.4    107.170.139.83    Debian GNU/Linux 13 (trixie)   6.12.94+deb13-amd64 (amd64)   containerd://2.2.3
h100-pool-3o32aq     Ready    <none>   11m     v1.36.0   10.100.0.5    162.243.245.219   Debian GNU/Linux 13 (trixie)   6.12.94+deb13-amd64 (amd64)   containerd://2.2.3
rs-cpu-pool-3o32am   Ready    <none>   11m     v1.36.0   10.100.0.6    162.243.55.180    Debian GNU/Linux 13 (trixie)   6.12.94+deb13-amd64 (amd64)   containerd://2.2.3

# 内核 6.12.94 与 Dockerfile 中 TARGET_KERNEL=6.12.94 一致，镜像可直接使用。
# 无 NVIDIA Device Plugin 安装，同时 NVIDIA DCGM Exporter 未生效

$ kubectl get all -A
NAMESPACE     NAME                                       READY   STATUS    RESTARTS   AGE
kube-system   pod/cilium-76p72                           2/2     Running   0          11m
kube-system   pod/cilium-8sbl7                           2/2     Running   0          11m
kube-system   pod/cilium-d9rtq                           2/2     Running   0          11m
kube-system   pod/coredns-869c9f5ffb-q24j8               1/1     Running   0          10m
kube-system   pod/coredns-869c9f5ffb-s8zv4               1/1     Running   0          10m
kube-system   pod/csi-do-node-2xczf                      2/2     Running   0          9m54s
kube-system   pod/csi-do-node-h4bzn                      2/2     Running   0          9m54s
kube-system   pod/csi-do-node-qr86q                      2/2     Running   0          9m54s
kube-system   pod/do-node-agent-hbtjd                    1/1     Running   0          9m29s
kube-system   pod/do-node-agent-s4pvw                    1/1     Running   0          9m29s
kube-system   pod/do-node-agent-sh4tc                    1/1     Running   0          9m29s
kube-system   pod/doks-telemetry-config-reloader-46jbb   1/1     Running   0          11m
kube-system   pod/doks-telemetry-config-reloader-fldc2   1/1     Running   0          11m
kube-system   pod/doks-telemetry-config-reloader-t2d95   1/1     Running   0          11m
kube-system   pod/hubble-relay-64b8659f77-wrvth          1/1     Running   0          14m
kube-system   pod/hubble-ui-5bb8b9bd74-xfzmb             2/2     Running   0          14m
kube-system   pod/konnectivity-agent-5f4d4f74c5-2x99d    1/1     Running   0          13m
kube-system   pod/konnectivity-agent-5f4d4f74c5-kwm8g    1/1     Running   0          13m

NAMESPACE     NAME                     TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                  AGE
default       service/kubernetes       ClusterIP   10.100.32.1     <none>        443/TCP                  20m
kube-system   service/cilium-agent     ClusterIP   None            <none>        9964/TCP                 14m
kube-system   service/hubble-metrics   ClusterIP   None            <none>        9965/TCP                 14m
kube-system   service/hubble-peer      ClusterIP   10.100.51.189   <none>        443/TCP                  14m
kube-system   service/hubble-relay     ClusterIP   10.100.37.242   <none>        80/TCP                   14m
kube-system   service/hubble-ui        ClusterIP   10.100.47.88    <none>        80/TCP                   14m
kube-system   service/kube-dns         ClusterIP   10.100.32.10    <none>        53/UDP,53/TCP,9153/TCP   10m

NAMESPACE     NAME                                                       DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR                                                                                                  AGE
kube-system   daemonset.apps/cilium                                      3         3         3       3            3           kubernetes.io/os=linux                                                                                         14m
kube-system   daemonset.apps/csi-do-node                                 3         3         3       3            3           kubernetes.io/os=linux                                                                                         9m54s
kube-system   daemonset.apps/do-node-agent                               3         3         3       3            3           kubernetes.io/os=linux                                                                                         9m29s
kube-system   daemonset.apps/do-node-agent-amd-device-metrics-exporter   0         0         0       0            0           doks.digitalocean.com/gpu-brand=amd,kubernetes.io/os=linux                                                     9m5s
kube-system   daemonset.apps/do-node-agent-nvidia-dcgm-exporter          0         0         0       0            0           doks.digitalocean.com/gpu-brand=nvidia,doks.digitalocean.com/nvidia-dcgm-enabled=true,kubernetes.io/os=linux   8m39s
kube-system   daemonset.apps/doks-telemetry-config-reloader              3         3         3       3            3           kubernetes.io/os=linux                                                                                         14m

NAMESPACE     NAME                                 READY   UP-TO-DATE   AVAILABLE   AGE
kube-system   deployment.apps/coredns              2/2     2            2           10m
kube-system   deployment.apps/hubble-relay         1/1     1            1           14m
kube-system   deployment.apps/hubble-ui            1/1     1            1           14m
kube-system   deployment.apps/konnectivity-agent   2/2     2            2           13m

NAMESPACE     NAME                                            DESIRED   CURRENT   READY   AGE
kube-system   replicaset.apps/coredns-869c9f5ffb              2         2         2       10m
kube-system   replicaset.apps/hubble-relay-64b8659f77         1         1         1       14m
kube-system   replicaset.apps/hubble-ui-5bb8b9bd74            1         1         1       14m
kube-system   replicaset.apps/konnectivity-agent-5f4d4f74c5   2         2         2       13m
```

---

<a id="ch3"></a>

## 3. 部署 GPU Operator

[↑ 返回顶部](#top)

镜像 push 成功之后，用它安装 GPU Operator：

```bash
$ helm repo list
$ helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
$ helm repo update
$ helm install --wait gpu-operator nvidia/gpu-operator \
  --namespace gpu-operator \
  --create-namespace \
  --set driver.enabled=true \
  --set driver.repository=docker.io/richardxgf \
  --set driver.image=nvidia-driver \
  --set driver.version=590.48.01-v01_h100-k61294 \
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

### 参数说明

| 参数 | 说明 |
|------|------|
| `driver.enabled=true` | 启用自定义驱动容器（`driver.repository` + `driver.image` + `driver.version`） |
| `driver.version` | **只写 `590.48.01-v01_h100-k61294`，不带 `-debian13`**：系统后缀由 GPU Operator 在运行时根据 GPU 节点的 OS 自动拼接（原理见 [3.1](#ch3-ostag)）。多写会导致 `...-debian13-debian13`，`ImagePullBackOff` |
| `driver.repository` | 镜像是 **Docker Hub 公开仓库**（`docker.io/richardxgf`），不需要 pull secret；如果换成 DOCR 私有仓库，记得加上 `driver.imagePullSecrets` / `toolkit.imagePullSecrets` |
| `toolkit.enabled=true` | 启用 container toolkit，负责生成 CDI spec 和注册 containerd runtime |
| `devicePlugin.enabled=true` | 启用 device plugin，向 kubelet 注册 `nvidia.com/gpu` 资源 |
| `dcgm.enabled=true` | 部署独立的 DCGM hostengine（`nvidia-dcgm` DaemonSet，监听 `5555`，镜像里带 `dcgmi` 命令行）。由 GPU Operator 用 NVIDIA 官方镜像 `nvcr.io/nvidia/cloud-native/dcgm` 部署，**不在自建驱动镜像中**。**默认是 `false`**：不开则没有 `dcgmi`，exporter 只用进程内嵌的 DCGM 引擎。开启后 exporter 会改为连接这个 hostengine（见 [6.7](#ch6-dcgm)） |
| `dcgmExporter.enabled=true` | 启用 DCGM exporter，暴露 Prometheus 指标。由 GPU Operator 用 NVIDIA 官方镜像 `nvcr.io/nvidia/k8s/dcgm-exporter`（distroless）部署，**不在自建驱动镜像中** |
| `gfd.enabled=true` | 启用 GPU feature discovery，给节点打架构/显存/compute capability 标签 |
| `nfd.enabled=true` | 启用 node feature discovery，扫描节点硬件/内核特征 |
| `migManager.enabled=false` | 单卡 H100 不需要 MIG 管理 |
| `daemonsets.tolerations` | 允许 DaemonSet Pod 调度到打了 `nvidia.com/gpu: NoSchedule` 污点的 GPU 节点 |

> **DCGM 与驱动镜像是解耦的：** `dcgm`、`dcgmExporter` 都由 GPU Operator 创建对应的 DaemonSet，用各自的官方镜像（版本分别由 `dcgm.version`、`dcgmExporter.version` 控制），只依赖驱动加载后的 GPU，升级它们不需要重建驱动镜像；只有更换驱动版本或内核才需要重建（见 [1. 制作驱动镜像](#ch1)）。

> **`helm install --wait` 返回时只有 operator 自己就绪**，驱动、toolkit、device-plugin、dcgm 等组件还在后台创建；`ClusterPolicy` 的 `state` 在刚创建时也可能短暂显示 `ready`。判断真正完成，要看 `nvidia-operator-validator` 全部 `1/1`、`nvidia-cuda-validator` 为 `Completed`、节点上 `nvidia.com/gpu` 已注册（通常 1–3 分钟）。

<a id="ch3-ostag"></a>

### 3.1 驱动镜像 tag 的 `-debian13` 后缀是怎么来的

**拼接的是 GPU Operator（Go 代码），不是 helm chart。** chart 的 `templates/clusterpolicy.yaml` 只是把 `driver.version` 原样写进 `ClusterPolicy`；Operator 创建驱动 DaemonSet 时调用 `resolveDriverTag()`（`controllers/object_controls.go`），在镜像名末尾追加 `-<osTag>`（镜像用 `sha256:` 摘要指定时不追加）：

```go
image, err = gpuv1.ImagePath(spec)          // repository/image:version
// if image digest is specified, use it directly
if !strings.Contains(image, "sha256:") {
    // append os-tag to the provided driver version
    image = fmt.Sprintf("%s-%s", image, n.gpuNodeOSTag)
}
```

`osTag` 由 `getGPUNodeOSInfo()`（`controllers/state_manager.go`）根据 **NFD 给 GPU 节点打的标签**算出：

```
feature.node.kubernetes.io/system-os_release.ID=debian        ┐
feature.node.kubernetes.io/system-os_release.VERSION_ID=13    ┘→ osTag = ID + VERSION_ID = "debian13"
```

完整流程：

```
NFD worker 读取节点 /etc/os-release，打上 system-os_release.ID / VERSION_ID 标签
        ↓
Operator（每次 reconcile）列出带 nvidia.com/gpu.present=true 的节点，只取第一个，读这两个标签
        ↓
osTag = ID + VERSION_ID（Debian 13 → debian13；Ubuntu 22.04 → ubuntu22.04；ol/rocky/rhel 会去掉小版本号）
        ↓
镜像名 = driver.repository / driver.image : driver.version - osTag
        ↓
写入 nvidia-driver-daemonset 的 Pod 模板；DaemonSet 调度到 GPU 节点后，由节点上的 kubelet / containerd 拉取镜像（不是 Operator 拉）
```

本集群的实测对照：

| 项 | 值 |
|---|---|
| `ClusterPolicy` 的 `driver.version` | `590.48.01-v01_h100-k61294`（无后缀） |
| GPU 节点 NFD 标签 | `system-os_release.ID=debian`、`system-os_release.VERSION_ID=13` |
| 驱动 DaemonSet 实际镜像 | `docker.io/richardxgf/nvidia-driver:590.48.01-v01_h100-k61294-debian13` |

**由此带来的约束：**

- **依赖 NFD**：缺少任一 `system-os_release.*` 标签，Operator 会报错（`unable to retrieve OS name from label ...`），所以必须启用 `nfd.enabled=true` 或自行提供这些标签。
- **只看第一个 GPU 节点**：源码里是 `Limit(1)` 后取 `Items[0]`，整个集群只会得到**一个**后缀、**一个**驱动 DaemonSet 镜像。因此 `ClusterPolicy` 这条路径下，所有 GPU 节点必须是同一个 OS，否则其他 OS 的节点会拉到不匹配的镜像（内核同理，且其他部署方式可放宽，见 [8.2](#ch8-limits) 末尾的说明）。
- **自建镜像的 tag 必须带后缀**：推送到仓库的 tag 要是 `<driver.version>-<osTag>`，即 `590.48.01-v01_h100-k61294-debian13`（见 [1.1](#ch1)）。

> 以上依据 GitHub `NVIDIA/gpu-operator` 的 `v26.7.0` 源码（与本集群 chart / appVersion 一致），未在运行中的 Operator 容器里核对二进制版本。

各组件的启动顺序与职责见 [6.1 组件启动顺序](#ch6-order)。

---

<a id="ch4"></a>

## 4. 部署后验证

[↑ 返回顶部](#top)

**1. 查看 ClusterPolicy 状态（应为 ready）：**

```bash
$ kubectl get clusterpolicy -o yaml | grep state:
state: ready
```

**2. 查看 Helm Release：**

```bash
$ helm -n gpu-operator list
NAME         NAMESPACE    REVISION  UPDATED                              STATUS   CHART                APP VERSION
gpu-operator gpu-operator 1         2026-10-04 11:44:23 -0700 PDT       deployed gpu-operator-v26.7.0  v26.7.0
```

**3. 查看 GPU Operator Pod（全部 Running/Completed）：**

```bash
$ kubectl get pods -n gpu-operator -o wide
NAME                                                          READY   STATUS      RESTARTS       AGE     IP             NODE
gpu-feature-discovery-9n75k                                   1/1     Running     0              3m11s   10.101.1.96    h100-pool-3o32af
gpu-feature-discovery-z4gjs                                   1/1     Running     0              3m11s   10.101.0.244   h100-pool-3o32aq
gpu-operator-6cd4764cbf-244hz                                 1/1     Running     0              3m37s   10.101.0.123   rs-cpu-pool-3o32am
gpu-operator-node-feature-discovery-gc-7d4b864d68-rwc89       1/1     Running     0              3m37s   10.101.0.54    rs-cpu-pool-3o32am
gpu-operator-node-feature-discovery-master-8649684bd6-c2sj8   1/1     Running     0              3m37s   10.101.0.57    rs-cpu-pool-3o32am
gpu-operator-node-feature-discovery-worker-hbv7v              1/1     Running     0              3m37s   10.101.1.115   h100-pool-3o32af
gpu-operator-node-feature-discovery-worker-qdhck              1/1     Running     0              3m37s   10.101.0.8     rs-cpu-pool-3o32am
gpu-operator-node-feature-discovery-worker-vpjn8              1/1     Running     0              3m37s   10.101.0.158   h100-pool-3o32aq
nvidia-container-toolkit-daemonset-t5g9l                      1/1     Running     0              3m11s   10.101.0.129   h100-pool-3o32aq
nvidia-container-toolkit-daemonset-v9kdc                      1/1     Running     0              3m11s   10.101.1.24    h100-pool-3o32af
nvidia-cuda-validator-69fmx                                   0/1     Completed   0              2m23s   10.101.0.210   h100-pool-3o32aq
nvidia-cuda-validator-nnkd6                                   0/1     Completed   0              2m23s   10.101.1.44    h100-pool-3o32af
nvidia-dcgm-4shh9                                             1/1     Running     0              3m11s   10.101.1.7     h100-pool-3o32af
nvidia-dcgm-l88d4                                             1/1     Running     0              3m11s   10.101.0.232   h100-pool-3o32aq
nvidia-dcgm-exporter-8qnnr                                    1/1     Running     3 (2m2s ago)   3m11s   10.101.0.186   h100-pool-3o32aq
nvidia-dcgm-exporter-lg57w                                    1/1     Running     3 (2m2s ago)   3m11s   10.101.1.5     h100-pool-3o32af
nvidia-device-plugin-daemonset-6hnwn                          1/1     Running     0              3m11s   10.101.1.86    h100-pool-3o32af
nvidia-device-plugin-daemonset-v4tln                          1/1     Running     0              3m11s   10.101.0.144   h100-pool-3o32aq
nvidia-driver-daemonset-6vb5p                                 1/1     Running     0              3m19s   10.101.0.238   h100-pool-3o32aq
nvidia-driver-daemonset-dmdk7                                 1/1     Running     0              3m19s   10.101.1.16    h100-pool-3o32af
nvidia-operator-validator-bcm7l                               1/1     Running     0              3m11s   10.101.0.152   h100-pool-3o32aq
nvidia-operator-validator-bs7ds                               1/1     Running     0              3m11s   10.101.1.95    h100-pool-3o32af
```

> `nvidia-cuda-validator` 状态为 `Completed` 表示 CUDA 验证通过。其他 DaemonSet Pod 均为 `Running`。
>
> **`nvidia-dcgm-exporter` 有 3 次重启是正常的启动竞态：** 开启 `dcgm.enabled=true` 后 exporter 要连接 `nvidia-dcgm:5555`，若它先于 hostengine 启动，会在日志停在 `Attempting to connect to remote hostengine at nvidia-dcgm:5555` 后退出重试（期间短暂 `CrashLoopBackOff`），约 1–2 分钟后自愈，之后不再重启。

**4. 查看驱动 Pod 日志：**

```bash
$ kubectl logs -n gpu-operator -l app=nvidia-driver-daemonset -c nvidia-driver-ctr --tail=15
[nvidia-driver] modprobe nvidia
[nvidia-driver] modprobe nvidia_uvm
[nvidia-driver] modprobe nvidia_modeset
[nvidia-driver] Creating /dev/nvidia* device nodes
[nvidia-driver] nvidia char major=195, nvidia-uvm major=236
[nvidia-driver] Detected 1 GPU(s)
[nvidia-driver] Host /dev/nvidia*:
crw-rw-rw- 1 root root 236,   0 Oct  4 17:27 /proc/1/root/dev/nvidia-uvm
crw-rw-rw- 1 root root 236,   1 Oct  4 17:27 /proc/1/root/dev/nvidia-uvm-tools
crw-rw-rw- 1 root root 195,   0 Oct  4 17:27 /proc/1/root/dev/nvidia0
crw-rw-rw- 1 root root 195, 255 Oct  4 17:27 /proc/1/root/dev/nvidiactl
[nvidia-driver] Bind-mounting / to /run/nvidia/driver
[nvidia-driver] Starting nvidia-persistenced
[nvidia-driver] Signaled ready
[nvidia-driver] Driver pod is ready. Sleeping forever.
```

**5. CUDA 验证结果：**

```bash
$ kubectl logs -n gpu-operator -l app=nvidia-cuda-validator --tail=5
cuda workload validation is successful
```

**6. 确认 GPU 资源已注册：**

```bash
$ kubectl get nodes -o json | jq '.items[].status.allocatable["nvidia.com/gpu"]'
"1"     # h100-pool-3o32af
"1"     # h100-pool-3o32aq
null    # rs-cpu-pool-3o32am（正常，无 GPU）
```

**7. 查看节点 GPU 详情（`kubectl describe nodes` 关键输出）：**

```bash
$ kubectl describe nodes h100-pool-3o32af | grep -E 'Labels:|Taints:|Capacity:|nvidia|Allocatable:|allocatable|Events:|GPUDriverUpgrade'
```

关键信息（节选）：

```
Labels:
    nvidia.com/gpu=1                         # GPU 数量
    nvidia.com/gpu.product=NVIDIA-H100-80GB-HBM3  # GPU 型号
    nvidia.com/gpu.family=hopper             # GPU 架构
    nvidia.com/gpu.compute.major=9           # CUDA 计算能力 9.0
    nvidia.com/gpu.memory=81559              # 显存 81559 MiB
    nvidia.com/cuda.driver-version.full=590.48.01  # 驱动版本
    nvidia.com/cuda.runtime-version.full=13.1     # CUDA Runtime 版本
    nvidia.com/gpu.deploy.driver=true        # GPU Operator 已部署驱动
    nvidia.com/gpu.deploy.device-plugin=true # GPU Operator 已部署 device-plugin
    nvidia.com/gpu.deploy.dcgm=true          # GPU Operator 已部署 DCGM hostengine（dcgm.enabled=true）
    nvidia.com/gpu.deploy.dcgm-exporter=true # GPU Operator 已部署 dcgm-exporter
    nvidia.com/gpu-driver-upgrade-state=upgrade-done  # 驱动升级完成
    feature.node.kubernetes.io/pci-10de.present=true  # PCI 厂商 10de = NVIDIA
    nvidia.com/mig.capable=true              # 支持 MIG（单卡未启用）
Taints:             nvidia.com/gpu:NoSchedule      # GPU 污点，防止普通 Pod 调度到 GPU 节点
Capacity:
    nvidia.com/gpu:     1
Allocatable:
    nvidia.com/gpu:     1
Events:              <none>
```

> **说明：** `nvidia.com/gpu:NoSchedule` 污点是 GPU Operator 打的，防止不带容忍的普通 Pod 调度到 GPU 节点。这就是 `helm install` 时需要设置 `daemonsets.tolerations` 的原因：GPU Operator 自己的 DaemonSet 需要容忍这个污点才能调度到 GPU 节点。`nvidia-cuda-validator` 验证通过后，污点不会被清除，节点可以正常调度带 GPU 请求的工作负载。

**8. 在 Pod 内运行 nvidia-smi：**

宿主机 OS 没有 `nvidia-smi` 命令（驱动装在容器里，不在宿主机 `$PATH` 中），需要在 Pod 内运行：

```bash
# 方式一：进入驱动 Pod（最方便，容器内有 nvidia-smi）
$ kubectl exec -n gpu-operator -it nvidia-driver-daemonset-s8zbn -c nvidia-driver-ctr -- nvidia-smi
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 590.48.01              Driver Version: 590.48.01      CUDA Version: 13.1     |
|   0  NVIDIA H100 80GB HBM3          Off |   00000000:00:09.0 Off |                    0 |
| N/A   32C    P0            125W /  700W |   75455MiB /  81559MiB |      0%      Default |
+-----------------------------------------------------------------------------------------+
```

```bash
# 方式二：启动一个工作负载 Pod（模拟真实业务容器访问 GPU）
$ kubectl apply -f 01-gpu-alloc-1.yaml
pod/gpu-alloc-1 created

$ kubectl get pod gpu-alloc-1
NAME          READY   STATUS      RESTARTS   AGE
gpu-alloc-1   0/1     Completed   0          12s

$ kubectl logs gpu-alloc-1
===== nvidia-smi -L =====
GPU 0: NVIDIA H100 80GB HBM3 (UUID: GPU-fee28751-053e-c950-f081-e24a8e24ab52)

===== GPU count seen by container =====
1

===== nvidia-smi (full) =====
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 590.48.01              Driver Version: 590.48.01      CUDA Version: 13.1     |
|   0  NVIDIA H100 80GB HBM3          Off |   00000000:00:09.0 Off |                  Off |
| N/A   34C    P0             69W /  700W |       0MiB /  81559MiB |      0%      Default |
+-----------------------------------------------------------------------------------------+
| Processes:  No running processes found                                                  |
+-----------------------------------------------------------------------------------------+

===== GPU memory info =====
name, memory.total [MiB], memory.free [MiB], driver_version, compute_cap
NVIDIA H100 80GB HBM3, 81559 MiB, 81081 MiB, 590.48.01, 9.0

===== CUDA visible devices =====
CUDA_VISIBLE_DEVICES=not set

$ kubectl delete pod gpu-alloc-1
```

[01-gpu-alloc-1.yaml](01-gpu-alloc-1.yaml) 是一个最小的 GPU 冒烟测试 Pod：用标准的 `resources.limits.nvidia.com/gpu: 1` 请求 1 张卡（加 `nvidia.com/gpu` 的 toleration），镜像为 `nvcr.io/nvidia/cuda:13.0.1-base-ubuntu24.04`，在**非特权**容器里依次执行 `nvidia-smi -L`、完整 `nvidia-smi`、显存/驱动/计算能力查询（字段名为 `compute_cap`，见 [8.1](#ch8) 第 5 条）。能看到 GPU，就同时证明了 device plugin 在上报资源、container toolkit 已把驱动库和 `/dev/nvidia*` 注入容器。


> **两种方式的区别：** 方式一进入的是**驱动 Pod**（容器内自带 nvidia-smi）；方式二是启动一个**工作负载 Pod**（通过 `resources.limits` 请求 GPU，由 CDI 注入 GPU 设备节点和驱动库），模拟 vLLM 等真实工作负载访问 GPU 的方式。两种方式输出的驱动版本和 CUDA 版本应一致，证明宿主机到容器的完整链路已通。

**9. SSH 到宿主机上运行 nvidia-smi：**

通过 SSH 直接登录 GPU 节点时，`nvidia-smi` 不在 `$PATH` 中（驱动装在容器里，不是 apt 安装的）：

```bash
$ ssh root@107.170.139.83
root@h100-pool-3o32af:~# nvidia-smi
-bash: nvidia-smi: command not found
```

这是 GPU Operator 的设计，不是故障：宿主机 OS 从没通过 apt 装过任何 NVIDIA 软件（`dkms` 同样不存在），所有 NVIDIA 软件只存在于驱动容器镜像里。**但内核模块已加载（与文件系统无关）：**

```bash
root@h100-pool-3o32af:~# lsmod | grep nvidia
nvidia_modeset       2109440  0
nvidia_uvm           2048000  8
nvidia              16277504  22 nvidia_uvm,nvidia_modeset
```

`nvidia-smi` 二进制其实也在宿主机文件系统上，只是不在 `$PATH` 里：驱动容器的 `publish_driver_root` 把容器根文件系统 bind-mount 到 `/run/nvidia/driver`，而这个路径是 GPU Operator 挂给宿主机的 hostPath，所以驱动容器里的文件"冒出来"到宿主机这个路径下，只是没人把它软链进 `/usr/bin` 或加进 `PATH`。

**运行 nvidia-smi 有两种方式：**

**方式一：`LD_LIBRARY_PATH`**（指定动态库路径）

```bash
root@h100-pool-3o32af:~# LD_LIBRARY_PATH=/run/nvidia/driver/usr/lib/x86_64-linux-gnu /run/nvidia/driver/usr/bin/nvidia-smi
```

直接写完整路径调用会失败（`NVIDIA-SMI couldn't find libnvidia-ml.so library in your system`），因为 `/run/nvidia/driver/usr/lib/x86_64-linux-gnu/` 不在宿主机的 `ldconfig` 缓存里。

**方式二：`chroot`**（更简洁，使用驱动容器自己的 ld.so.cache）

```bash
root@h100-pool-3o32af:~# chroot /run/nvidia/driver nvidia-smi
```

两种方式输出一致（节选）：

```
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 590.48.01              Driver Version: 590.48.01      CUDA Version: 13.1     |
|   0  NVIDIA H100 80GB HBM3          Off |   00000000:00:09.0 Off |                    0 |
| N/A   30C    P0             77W /  700W |       0MiB /  81559MiB |      0%      Default |
+-----------------------------------------------------------------------------------------+
```

**查看 DKMS 状态：**宿主机上同样没有 `dkms` 命令，同样用 `chroot` 进入驱动容器的根文件系统执行：

```bash
root@h100-pool-3o32af:~# chroot /run/nvidia/driver dkms status
nvidia/590.48.01, 6.12.94+deb13-amd64, x86_64: installed
```

`installed` 表示驱动版本 `590.48.01` 的模块已为当前内核 `6.12.94+deb13-amd64` 编译完成。如果这里的内核版本与 `uname -r` 不一致，说明驱动镜像与节点内核不匹配（见 [8.2 已知局限](#ch8-limits)）。

**宿主机上也没有 `dcgmi`**，DCGM 相关检查见下一项。

> **为什么宿主机的 `nvidia-smi` 在 `/run/nvidia/driver/...`？** 这个路径不在宿主机的 `$PATH` 和 `ldconfig` 缓存中，所以需要手动指定。而 Pod 内部走的是 CDI 注入，CDI spec 已经把它 remap 回标准路径，Pod 看不到这个非标准路径（见 [6.3](#ch6-cdi)、[6.4](#ch6-path)）。

**10. DCGM：`dcgmi` 命令与 GPU 指标：**

`dcgmi` 是 DCGM 的命令行客户端，需要连接 `nv-hostengine`。只有 `helm install` 时设置了 `dcgm.enabled=true`（见 [3](#ch3)），才会部署独立的 `nvidia-dcgm` Pod，`dcgmi` 就在这个 Pod 里；宿主机、驱动容器、`nvidia-dcgm-exporter`（distroless 镜像）里都没有。三者的关系见 [6.7](#ch6-dcgm)。

```bash
$ kubectl exec -n gpu-operator nvidia-dcgm-4shh9 -c nvidia-dcgm-ctr -- sh -c 'which dcgmi nv-hostengine; dcgmi --version'
/usr/bin/dcgmi
/usr/bin/nv-hostengine
dcgmi  version: 4.6.0
```

**列出 GPU：**

```bash
$ kubectl exec -n gpu-operator nvidia-dcgm-4shh9 -c nvidia-dcgm-ctr -- dcgmi discovery -l
1 GPU found (Active).
+--------+----------------------------------------------------------------------+
| GPU ID | Device Information                                                   |
+--------+----------------------------------------------------------------------+
| 0      | Name: NVIDIA H100 80GB HBM3                                          |
|        | PCI Bus ID: 00000000:00:09.0                                         |
|        | Device UUID: GPU-94f72f0d-2419-6399-bc95-2880f6883bd5                |
+--------+----------------------------------------------------------------------+
0 NvSwitches found.
0 ConnectX found.
0 CPUs found.
```

**实时查看指标**（`-e` 指定字段 ID，`-c` 为采样次数；`252` 显存已用、`150` 温度、`155` 功耗、`1004`/`1005` 为 Tensor / DRAM 活跃度）：

```bash
$ kubectl exec -n gpu-operator nvidia-dcgm-4shh9 -c nvidia-dcgm-ctr -- dcgmi dmon -e 1004,1005,252,150,155 -c 3
#Entity         TENSO        DRAMA        FBUSD             TMPTR        POWER
ID                                                           C            W
GPU 0           0.000        0.000        0                 30           82.400
GPU 0           0.000        0.000        0                 30           82.457
GPU 0           0.000        0.000        0                 30           82.546
```

**运行诊断**（`-r 1` 为快速的部署检查，`-r 2`/`-r 3` 更耗时、会占用 GPU）：

```bash
$ kubectl exec -n gpu-operator nvidia-dcgm-4shh9 -c nvidia-dcgm-ctr -- dcgmi diag -r 1
Successfully ran diagnostic for group.
+---------------------------+------------------------------------------------+
| Diagnostic                | Result                                         |
+===========================+================================================+
|-----  Metadata  ----------+------------------------------------------------|
| DCGM Version              | 4.6.0                                          |
| Driver Version Detected   | 590.48.01                                      |
| GPU Device IDs Detected   | 2330                                           |
|-----  Deployment  --------+------------------------------------------------|
| software                  | Fail                                           |
|                           | GPU0: Fail                                     |
| Warning: GPU0             | Persistence Mode: Persistence mode for GPU 0   |
|                           | is disabled. Enable persistence mode by runni  |
|                           | ng "nvidia-smi -i <gpuId> -pm 1 " as root.     |
+---------------------------+------------------------------------------------+
```

> **`dcgmi diag` 的 `software: Fail` 是预期内的，不是驱动故障。** 原因是驱动脚本以 `nvidia-persistenced --no-persistence-mode` 启动守护进程：守护进程在运行，但 GPU 的 persistence mode 标志是 `Disabled`（`nvidia-smi -q | grep Persistence` 可见）。要让诊断通过，需在节点上执行 `nvidia-smi -i 0 -pm 1`（见 [8.2 已知局限](#ch8-limits)）。

**通过 exporter 查看 Prometheus 指标**（在宿主机上用 `curl` 访问本节点 exporter Pod 的 IP，端口 `9400`）：

```bash
# 先查本节点 exporter 的 Pod IP
$ kubectl get pods -n gpu-operator -o wide | grep dcgm-exporter
nvidia-dcgm-exporter-lg57w   1/1   Running   3 (2m2s ago)   3m11s   10.101.1.5   h100-pool-3o32af

root@h100-pool-3o32af:~# curl -s http://10.101.1.5:9400/metrics | grep -E '^DCGM_FI_DEV_(GPU_UTIL|FB_USED|FB_FREE|GPU_TEMP|POWER_USAGE)'
DCGM_FI_DEV_FB_FREE{...,modelName="NVIDIA H100 80GB HBM3",hostname="h100-pool-3o32af"} 81080
DCGM_FI_DEV_FB_USED{...,modelName="NVIDIA H100 80GB HBM3",hostname="h100-pool-3o32af"} 0
DCGM_FI_DEV_GPU_TEMP{...,modelName="NVIDIA H100 80GB HBM3",hostname="h100-pool-3o32af"} 30
DCGM_FI_DEV_GPU_UTIL{...,modelName="NVIDIA H100 80GB HBM3",hostname="h100-pool-3o32af"} 0
DCGM_FI_DEV_POWER_USAGE{...,modelName="NVIDIA H100 80GB HBM3",hostname="h100-pool-3o32af"} 82.45
```

| 指标 | 含义 |
|------|------|
| `DCGM_FI_DEV_GPU_UTIL` | GPU 利用率（%） |
| `DCGM_FI_DEV_FB_USED` / `DCGM_FI_DEV_FB_FREE` | 显存已用 / 空闲（MiB） |
| `DCGM_FI_DEV_GPU_TEMP` | GPU 温度（°C） |
| `DCGM_FI_DEV_POWER_USAGE` | 功耗（W） |

GPU 上有工作负载时，指标标签里会带 `pod` / `namespace` / `container`，能看出这张卡当前被哪个 Pod 占用（例如 [5. 业务验证](#ch5) 部署的 vLLM Pod）。

---

<a id="ch5"></a>

## 5. 业务验证

[↑ 返回顶部](#top)

用真实推理负载验证整条链路（驱动 → CDI → device-plugin → 调度 → CUDA/PyTorch/vLLM）：用 vLLM 部署 Qwen3-8B，2 副本，每副本 1 张 H100。

> 本章的部署与测试结果取自 GPU Operator 重装之前的一次运行；重装时已按 5.4 清理了该负载，重装后的环境（含 `dcgm.enabled=true`）只做了第 4 章的验证，没有重新部署 qwen3-8b。

### 5.1 部署

[qwen3-8b-2.yaml](qwen3-8b-2.yaml) 包含一个 StatefulSet 和一个 ClusterIP Service：

| 配置 | 说明 |
|------|------|
| 镜像 | `vllm/vllm-openai:v0.21.0-cu129-ubuntu2404` |
| 模型 | `Qwen/Qwen3-8B`，`--tensor-parallel-size 1` |
| GPU | `nvidia.com/gpu: 1`，不需要 `runtimeClassName`，由 CDI 注入设备 |
| tolerations | 容忍 `nvidia.com/gpu:NoSchedule` 污点，否则 Pod 无法调度到 GPU 节点 |
| `hf-cache` | hostPath `/root/.cache/huggingface`，模型缓存在节点上，重建 Pod 不用重新下载 |
| `dshm` | 16Gi 内存型 emptyDir 挂到 `/dev/shm`，供 PyTorch 进程间通信 |
| Service | `qwen3-8b:8000`，ClusterIP |

```bash
$ kubectl apply -f qwen3-8b-2.yaml
statefulset.apps/qwen3-8b created
service/qwen3-8b created

$ kubectl rollout status sts/qwen3-8b
partitioned roll out complete: 2 new pods have been updated...

$ kubectl get pods -o wide
NAME         READY   STATUS    RESTARTS   AGE     IP             NODE
qwen3-8b-0   1/1     Running   0          6m35s   10.101.0.149   h100-pool-3o32aq
qwen3-8b-1   1/1     Running   0          3m12s   10.101.1.10    h100-pool-3o32af
```

两个副本各占一台 H100 节点（每节点 1 张卡，请求量正好占满）。StatefulSet 逐个创建 Pod，第二个在第一个 Ready 后才开始，所以总耗时约 10 分钟，主要是拉取镜像和下载模型。

> **`READY 1/1` 不代表模型已就绪。** yaml 没有配置 readiness probe，容器一启动就是 Ready，但 vLLM 还要加载模型、编译 CUDA graph，约需 1 分钟。这期间请求会 `curl: (7) Connection refused`（退出码 7），`nvidia-smi` 显存为 0。用 `/health` 判断真正就绪：
>
> ```bash
> $ kubectl exec qwen3-8b-1 -- curl -sf localhost:8000/health && echo healthy
> ```

### 5.2 简单测试

**1. 逐个 Pod 测试 completions（`temperature=0`，两个 Pod 输出一致）：**

```bash
$ for p in qwen3-8b-0 qwen3-8b-1; do
    kubectl exec $p -- curl -s localhost:8000/v1/completions \
      -H "Content-Type: application/json" \
      -d '{"model":"Qwen/Qwen3-8B","prompt":"The capital of France is","max_tokens":16,"temperature":0}'
  done
# choices[0].text: " Paris. The capital of Italy is Rome. The capital of Germany is Berlin."
# usage: prompt_tokens=5, completion_tokens=16
```

**2. 确认两个 Pod 都占用了 GPU 显存：**

```bash
$ kubectl exec qwen3-8b-0 -- nvidia-smi --query-gpu=name,memory.used,memory.total --format=csv,noheader
NVIDIA H100 80GB HBM3, 75455 MiB, 81559 MiB
$ kubectl exec qwen3-8b-1 -- nvidia-smi --query-gpu=name,memory.used,memory.total --format=csv,noheader
NVIDIA H100 80GB HBM3, 75455 MiB, 81559 MiB
```

占用约 75 GiB，是 vLLM 默认 `gpu-memory-utilization=0.9` 预分配的（权重 + KV cache）。

**3. 通过 Service 访问（临时 Pod 走 ClusterIP，验证 Service 转发）：**

```bash
$ kubectl run curl-test --restart=Never --image=curlimages/curl --command -- sleep 120
$ kubectl exec curl-test -- curl -s qwen3-8b:8000/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{"model":"Qwen/Qwen3-8B","messages":[{"role":"user","content":"用一句话介绍 NVIDIA H100"}],"max_tokens":400,"temperature":0}'
# choices[0].message.content: "<think>\n嗯，用户让我用一句话介绍NVIDIA H100。……"
$ kubectl delete pod curl-test
```

中文对话正常。Qwen3 默认开启 thinking 模式，回复以 `<think>…</think>` 推理过程开头；`max_tokens` 太小时会在思考阶段被截断，看不到最终答案（上例 400 即被截断）。

### 5.3 结论

- `nvidia.com/gpu: 1` 经 device-plugin + CDI 分配到卡，容器内 `nvidia-smi`、CUDA、vLLM 全部可用，不需要 `runtimeClassName`。
- 2 个副本分别调度到 2 台 H100 节点，各自正常推理，Service 转发正常。
- GPU Operator + 自建驱动镜像，已达到可承载真实推理服务的状态。

### 5.4 清理

```bash
$ kubectl delete -f qwen3-8b-2.yaml
```

> StatefulSet 使用 hostPath 缓存模型，删除后节点上的 `/root/.cache/huggingface` 仍保留，再次部署无需重新下载。

---

<a id="ch6"></a>

## 6. 工作原理

[↑ 返回顶部](#top)

理解这一章，部署和排障中遇到的大部分问题都能自己定位方向。

<a id="ch6-order"></a>

### 6.1 组件启动顺序

`gpu-operator` Deployment（1 个 Pod）本身不管 GPU，它是个 **Controller**：读取 `helm install` 的参数生成一份 `ClusterPolicy` CR，据此创建和管理一批 DaemonSet / Deployment，在 GPU 节点上铺好驱动、runtime、监控。`kubectl -n gpu-operator get all` 里除它自己之外的所有 Pod 都是它派生出来的。

各组件有依赖顺序：后面的组件要等前面的驱动就绪后才能真正工作，但它们的 Pod 可能同时被创建并停留在 Init 状态。注意 `helm install --wait` 只等 operator 自身，不等这些组件（见第 3 章末尾的说明）：

```
1. node-feature-discovery (NFD)
   扫描节点硬件/内核特征，打 feature.node.kubernetes.io/... 标签
        ↓
2. nvidia-driver-daemonset（每个 GPU 节点一个）
   自建驱动容器：DKMS 校验 → modprobe → 发布固件 → 起 persistenced → signal_ready
   必须最先启动，后续所有组件依赖它加载的驱动
        ↓
3. nvidia-container-toolkit-daemonset
   driver 就绪后才启动。做两件事：a) 生成 CDI spec，b) 改写 containerd 配置
   （此步会重启 containerd，期间出现 30-60 秒 FailedCreatePodSandBox 是正常的；沿用早期记录，本次重装未观察到）
        ↓
4. nvidia-device-plugin-daemonset
   向 kubelet 注册 nvidia.com/gpu 资源，之后节点才显示 allocatable: nvidia.com/gpu: "1"
        ↓
5. nvidia-operator-validator（一次性 Job：nvidia-cuda-validator）
   运行真实 CUDA 计算验证整条链路，通过后节点才可调度 GPU 工作负载
        ↓
6. gpu-feature-discovery (GFD) + nvidia-dcgm + nvidia-dcgm-exporter（并行，不阻塞前面）
   GFD 打更细的 GPU 标签（架构、显存、compute capability）；
   nvidia-dcgm（仅 dcgm.enabled=true）运行独立的 nv-hostengine（端口 5555），自带 dcgmi 命令；
   dcgm-exporter 暴露 Prometheus 指标（端口 9400）。启用了 nvidia-dcgm 时，
   exporter 会连接它；若 exporter 先启动，会重启几次直到 hostengine 就绪
```

### 6.2 GPU 如何传给 Pod

以 [qwen3-8b-2.yaml](qwen3-8b-2.yaml) 为例，Pod 里只写了 `resources.limits.nvidia.com/gpu: 1`，没有 `runtimeClassName`，也没有手动挂载 `/dev/nvidia0`。完整链路：

```
① kube-scheduler 看 Pod 要 nvidia.com/gpu:1，
   在有 allocatable 余量的节点里选一个调度
        ↓
② kubelet 通过 gRPC 找 nvidia-device-plugin 要具体分哪张卡
   （Allocate() 调用，device-plugin 回复 CDI 设备名，
     如 nvidia.com/gpu=GPU-xxxxxxxx-...）
        ↓
③ kubelet 把这个 CDI 设备名写进 CRI 请求，转给 containerd
        ↓
④ containerd 原生支持 CDI，读取节点上 /var/run/cdi/*.json 这份 spec，
   按 spec 里的 deviceNodes / mounts / hooks 往容器里塞：
     - /dev/nvidia0、/dev/nvidiactl 等设备节点
     - libcuda.so.1、libnvidia-ml.so.1 等驱动库（只读 bind-mount）
        ↓
⑤ 容器进程（如 vLLM 的 Python 进程）看到的 /dev/nvidia0、libcuda.so
   与驱动原生装在容器镜像里的效果一致，CUDA 运行时无感知
```

<a id="ch6-cdi"></a>

### 6.3 CDI：路径 remap，以及 Device Plugin 是否强依赖它

CDI spec（节点上 `/var/run/cdi/k8s.device-plugin.nvidia.com-gpu.json`）会把宿主机的非标准路径 remap 回容器内的标准路径：

```
宿主机路径（非标准）                                                  容器内路径（标准）
/run/nvidia/driver/usr/lib/x86_64-linux-gnu/libcuda.so.590.48.01      → /usr/lib/x86_64-linux-gnu/libcuda.so.590.48.01
/run/nvidia/driver/usr/lib/x86_64-linux-gnu/libnvidia-ml.so.590.48.01 → /usr/lib/x86_64-linux-gnu/libnvidia-ml.so.590.48.01
/run/nvidia/driver/usr/bin/nvidia-smi                                 → /usr/bin/nvidia-smi
/run/nvidia/driver/dev/nvidia0                                        → /dev/nvidia0
```

NVIDIA device plugin 通过 `DEVICE_LIST_STRATEGY` 支持两种注入策略，**CDI 只是当前默认，不是唯一选项**：

| | Legacy（`envvar`） | CDI（`cdi-annotations` / `cdi-cri`，本环境实际使用） |
|---|---|---|
| 注入逻辑由谁实现 | `nvidia-container-cli`（`libnvidia-container`），NVIDIA 私有 hook | 一份标准 CDI spec JSON，containerd / CRI-O 原生识别 |
| 需要 runtime class？ | 需要 `runtimeClassName: nvidia` | 不需要 |
| 路径重映射能力 | 有 | 有（延续同样能力，只是描述方式标准化） |

本环境实测：`DEVICE_LIST_STRATEGY=cdi-annotations,cdi-cri`、`CDI_ENABLED=true`，这是较新版本 chart 的默认值，legacy 主要为兼容旧版 containerd / CRI-O。

**容易搞混的点：**"驱动放在非标准路径、Pod 里看到标准路径"这个能力不是 CDI 发明的，legacy 模式下 `nvidia-container-cli` 早就能做到。CDI 的变化是把这套注入逻辑从私有 hook 程序换成了任何运行时都能原生理解的声明文件，顺带去掉了对 `runtimeClassName` 的依赖。

<a id="ch6-path"></a>

### 6.4 驱动装在 `/run/nvidia/driver/...` 这个非标准目录，对 Pod 有影响吗？—— 没有

分两层看：

1. **内核模块层**：`nvidia.ko` 等被 `modprobe` 加载后就进了**内核内存**，成为宿主机唯一那个内核的一部分，与文件放在哪个目录彻底脱钩。所有进程（宿主机 shell、任意容器）通过 `lsmod` / `/proc/driver/nvidia/` 看到的是同一份内核状态。
2. **用户态库/工具层**：路径确实不同，但没有任何 Pod 会直接读 `/run/nvidia/driver/...`。CDI spec 已经把它 remap 回标准路径，工作负载容器里的 `libcuda.so` 就躺在 `/usr/lib/x86_64-linux-gnu/`，与一台正常装了驱动的机器一样。

**唯一受影响的是"宿主机自己"（不是 Pod）想手动跑 `nvidia-smi` / `dkms`**：宿主机的 `$PATH` 和 `ldconfig` 缓存不认识这套 remap，需要手动 `LD_LIBRARY_PATH` 或 `chroot`（见 [4. 部署后验证](#ch4) 第 9 项）。

### 6.5 GPU Operator 装完驱动，需要重启宿主机吗？—— 不需要

驱动内核模块（`nvidia.ko`、`nvidia_uvm.ko` 等）是驱动 Pod 启动时，在容器里 `modprobe` **动态加载进那台宿主机正在运行的内核**的，与手动 `modprobe` 一个模块一样，插入即生效。传统方式重启通常是为了换内核或重新初始化图形栈；GPU Operator 场景下内核从头到尾没变，只是往运行中的内核里插模块。`helm install` 之后驱动 Pod 直接在已运行的节点上 `modprobe` 成功并 `signal_ready`，全程没有节点重启，几分钟内节点就报出 `nvidia.com/gpu: "1"`。

**两种看起来像"需要重启"、实际不是的情况：**

1. **节点内核本身变了**（DOKS 版本升级、节点替换）：重启解决不了，必须重新构建匹配新内核的驱动镜像。本质是换了台新机器，不是同一台机器重启后驱动还能用。
2. **驱动版本升级**：GPU Operator 的升级机制是 cordon / drain 节点，等 GPU workload 撤走后，驱动 Pod 里 `rmmod` 旧模块、`modprobe` 新模块，是**热替换**。前提是没有进程占着 `/dev/nvidia*`，所以升级前要先 drain，否则 `rmmod` 会失败。（沿用早期记录，未在本集群验证。）

**对照：VM 镜像里直接装驱动，为什么往往需要重启。** 关键差异不在"内核模块能不能热加载"，而在**装驱动之前这张 GPU 有没有被别的内核驱动占着**：

| | GPU Operator（DOKS 裸镜像） | VM 镜像直接装驱动 |
|---|---|---|
| GPU 初始状态 | 基础镜像没装任何驱动，没人占着这张卡 | 发行版默认带开源 **`nouveau`** 驱动，开机就绑定了 GPU |
| 装驱动时是否要"抢设备" | 不需要 | 需要，得把 PCI 设备从 `nouveau` 手里抢给 `nvidia` |

理论上可以 `rmmod nouveau` 再 `modprobe nvidia`，但容易出问题（`rmmod` 因依赖失败、加载顺序要精确、DRM 子系统可能残留）。重启是更省心、更干净的**工程选择**，不是内核层面的硬限制。

### 6.6 为什么容器里装驱动比 VM 上直接装复杂

VM 上直接装是"在自家院子里干活"：`apt install nvidia-open` → DKMS 编译 → 重启，操作的就是目标机器本身，没有边界要跨越。GPU Operator 是**在容器里对宿主机动手**，多出来的复杂度都来自这个约束：

| 要做的事 | 容器里为什么复杂 |
|---|---|
| 加载内核模块 | `modprobe` 在容器里执行却作用于宿主机内核，需要先清理前一个驱动 Pod 的残留模块 |
| 创建设备节点 | 容器 `/dev` 是独立 tmpfs，`mknod` 只在容器视图生效，必须经 `/proc/1/root/dev` 操作宿主机 `/dev` |
| 发布驱动库 | 容器与宿主机文件系统不同，用 `mount --rbind` 绑定根文件系统，再靠 CDI remap 回标准路径 |
| 发布固件 | Operator 用 hostPath 覆盖了 `/lib/firmware`，要先暂存到 `/opt/nvidia-firmware`，运行时再拷贝并写内核固件搜索路径 |
| 保持 Pod 存活 | 驱动装完不能 exit，要 `sleep` 循环挂着 |
| 内核版本匹配 | 镜像在构建时就要知道集群的内核版本，所以 tag 里带内核号，且需要与集群节点内核一致 |

<a id="ch6-dcgm"></a>

### 6.7 DCGM、`dcgmi`、`dcgm-exporter` 是三个角色

- **DCGM**（Data Center GPU Manager）是 NVIDIA 的 GPU 管理和监控框架，核心是后台服务 `nv-hostengine` 加上底层库 `libdcgm`，负责采集利用率、显存、温度、功耗、ECC 错误等数据，并提供健康检查和诊断能力。
- **`dcgmi`** 是 DCGM 自带的命令行客户端，连接 `nv-hostengine` 做手动查询和诊断（`discovery`、`dmon`、`diag`）。
- **`dcgm-exporter`** 是独立项目，通过 DCGM 采集数据，以 Prometheus 格式暴露在 `9400` 端口。它是数据出口，不带命令行工具（本环境用的是 distroless 镜像）。

```
GPU 驱动
   ↓
DCGM 库 / nv-hostengine（采集、诊断能力）
   ├── dcgmi              ← 交互式命令行（手动查询、诊断）
   └── dcgm-exporter      ← Prometheus 指标（供监控系统抓取）
```

**GPU Operator 里的两种部署形态，由 `dcgm.enabled` 决定**（实测对比）：

| | `dcgm.enabled=false`（默认） | `dcgm.enabled=true`（本文使用） |
|---|---|---|
| 独立 `nvidia-dcgm` Pod / Service（`5555`） | 没有 | 有 |
| exporter 使用的 DCGM 引擎 | **进程内嵌**，没有对外监听 | 连接独立 hostengine，环境变量 `DCGM_REMOTE_HOSTENGINE_INFO=nvidia-dcgm:5555` |
| exporter 日志特征 | `Attempting to initialize DCGM.` → `DCGM successfully initialized!` | `Attempting to connect to remote hostengine at nvidia-dcgm:5555` |
| 有没有 `dcgmi` | 没有（内嵌引擎无处可连，另起带 `dcgmi` 的 Pod 也连不上它） | 在 `nvidia-dcgm` Pod 里有 |
| 指标来源 | exporter 自己 | 同一个 hostengine，`dcgmi` 与 exporter 看到的数据一致 |

---

<a id="ch7"></a>

## 7. 运维场景

[↑ 返回顶部](#top)

**GPU 节点重启：** 节点重启后内核是全新的，NVIDIA 模块需要从内存卸载后重新加载。GPU Operator 的 `nvidia-driver-daemonset` 自动在新节点上拉起驱动 Pod，重新走 modprobe → 创建设备节点 → signal_ready 全流程。**这是加载，不是重装**（模块已在镜像里预编译好，不涉及 apt 安装或 DKMS 编译）。Operator 的 controller 检测驱动就绪后，依次拉起 toolkit → device-plugin → dcgm-exporter，整个 GPU 能力栈在几分钟内自行恢复。

**已有 GPU 节点被删除：** GPU Operator 的 controller 检测到节点消失，自动从该节点上清理 driver / toolkit / device-plugin / dcgm-exporter 等所有 Pod 的引用。ClusterPolicy 状态不受影响，其他 GPU 节点继续正常工作。

**新增 GPU 节点：** GPU Operator 的 DaemonSet 自动将驱动 Pod 调度到新节点，前提是新节点的**内核版本与驱动镜像编译时的 `TARGET_KERNEL` 一致**。如果内核版本不同（如 `unattended-upgrades` 升级了内核），驱动 Pod 会启动失败（DKMS 校验不通过；沿用早期记录，本次未实测），需要重新构建匹配新内核的驱动镜像，然后 `helm upgrade` 更新 `driver.version`，GPU Operator 会自动滚动更新所有节点上的驱动 Pod。

**卸载与重装 GPU Operator**（例如要改 `helm` 参数、启用 `dcgm`）：

```bash
# 1. 先停掉占用 GPU 的业务负载（否则驱动 Pod 卸载时 rmmod 会失败）
$ kubectl delete -f qwen3-8b-2.yaml

# 2. 卸载
$ helm -n gpu-operator uninstall gpu-operator --wait

# 3. 重新安装（命令见第 3 章）
```

实测中卸载与重装需要注意：

- **CRD 不会被 `helm uninstall` 删除**（`clusterpolicies.nvidia.com`、`nvidiadrivers.nvidia.com`、`nodefeatures.nfd.k8s-sigs.io` 等仍在），重装可直接复用；若要彻底清理需手动 `kubectl delete crd`。
- **卸载刚结束时节点上有残留**：当时在一个节点上看到 NVIDIA 内核模块仍在内存中、`/run/nvidia/driver` 下仍有 bind-mount、`/var/run/cdi/` 下仍有 CDI 文件，`nvidia.com/gpu` 的 allocatable 回到 `0`。这是在 `helm uninstall` 返回后约 35 秒检查的，当时旧驱动 Pod 的清理可能还没完全结束，所以不能据此断定这些残留会一直存在。
- **重装能自行恢复，不需要重启节点**：新的驱动 Pod 日志是完整的正常流程（`Prebuilt DKMS modules verified` → `modprobe nvidia / nvidia_uvm / nvidia_modeset` → 创建设备节点 → `Signaled ready`），没有出现模块已加载或旧挂载点的告警；两个 H100 节点的 `nvidia.com/gpu` 约 1 分钟内恢复为 `1`。
- **`helm install --wait` 不等于装完**，参见第 3 章末尾的说明。

---

<a id="ch8"></a>

## 8. 排障经验与已知局限

[↑ 返回顶部](#top)

### 8.1 排障经验

**1. 驱动 Pod 卡住或报错，先看 `nvidia-driver-ctr` 容器日志：**

```bash
$ kubectl logs -n gpu-operator -l app=nvidia-driver-daemonset -c nvidia-driver-ctr
```

**2. `command not found` 不代表驱动没装。** 判断驱动是否正常，看 `lsmod`（内核实时状态，与文件系统无关）和 `/run/nvidia/driver` 下有没有内容，而不是宿主机 `$PATH`。详见 [4. 部署后验证](#ch4) 第 9 项。

**3. 直接用完整路径跑 bind-mount 出来的二进制，会缺共享库。** 要么加 `LD_LIBRARY_PATH`，要么 `chroot /run/nvidia/driver ...`。最 Kubernetes 原生的方式是不登主机，直接 `kubectl exec <driver-pod> -c nvidia-driver-ctr -- nvidia-smi`。

**4. `kubectl debug node` 临时容器里的 `NVML Unknown Error` 是假象。** 用 `kubectl debug node/<node> -it --image=busybox -- chroot /host ...` 测试时，即便解决了"库找不到"，仍可能报 `Failed to initialize NVML: Unknown Error`，原因是 debug 容器的设备访问权限不完整；但在真实 SSH root shell 里用同样方式能成功。遇到权限类报错，先怀疑 debug 容器本身的限制，并找机会在真实环境交叉验证一次。

**5. Pod `Error` 不代表前面步骤真的失败。** 验证脚本若用 `set -e`，最后一条命令出错会让整个容器非零退出，即便前面所有 GPU 验证都已成功。例如 `nvidia-smi --query-gpu=...,cuda_compute_capability` 报 `Field "cuda_compute_capability" is not a valid field to query.`，正确字段名是 `compute_cap`（H100 输出 `9.0`，对应 Hopper sm_90）。日志要整段看到底。

**6. apt 报 `X Depends Y (= 版本) but 另一个版本 is to be installed`，不要先假设版本下架。** 先用 `apt-cache madison <包>` 确认版本是否存在，再按 [1.4](#ch1-solver) 的方法处理。

**7. `nvidia-dcgm-exporter` 反复重启（`CrashLoopBackOff`）。** 启用 `dcgm.enabled=true` 时，exporter 比 `nvidia-dcgm` hostengine 先启动，会在 `Attempting to connect to remote hostengine at nvidia-dcgm:5555` 之后退出重试，1–2 分钟自愈。若长时间不恢复，检查 `kubectl get pods -n gpu-operator | grep nvidia-dcgm` 和 `nvidia-dcgm` 的日志。

**8. `READY 1/1` 但请求被拒（`curl` 退出码 7）。** vLLM Pod 没有 readiness probe，模型加载期间也算 Ready，用 `/health` 判断（见 [5.1](#ch5)）。

<a id="ch8-limits"></a>

### 8.2 已知局限

以下都不是功能性 bug（当前配置下全流程已跑通），属于边界情况和运维层面的注意事项。

| 局限 | 现象 / 风险 | 建议 |
|---|---|---|
| DKMS 校验只检查 `nvidia.ko` | `nvidia-driver` 脚本的 `build_modules()` 只检查 `nvidia.ko` 是否存在，但运行时要加载 `nvidia`、`nvidia_uvm`、`nvidia_modeset` 三个模块。若构建时 DKMS 只产出部分模块，镜像构建成功，运行时 `modprobe nvidia_uvm` 才失败 | 构建日志里 `ls -la /lib/modules/${TARGET_KERNEL}/updates/dkms/` 要确认 3 个 `.ko` 齐全；如需强制，可在 Dockerfile 里加 `RUN ls /lib/modules/${TARGET_KERNEL}/updates/dkms/nvidia_uvm.ko*` |
| GPU 节点的 OS 和内核必须一致 | 本文的部署方式（`ClusterPolicy` + 自建 DKMS 镜像）下：**OS** 方面，只创建一个驱动 DaemonSet，镜像 tag 的 OS 后缀只取第一个 GPU 节点的 NFD 标签（见 [3.1](#ch3-ostag)）；**内核** 方面，模块按 `TARGET_KERNEL` 预编译进镜像，不一致时 DKMS 校验失败（**推断，未实测**：镜像里只带目标内核的 headers，运行时重建也无法成功）。不一致的节点驱动 Pod 起不来，或拉到不匹配的镜像。DOKS 上不同 K8s 小版本对应不同内核（如 `1.36.3-do.0` 为 `6.12.96`，`1.36.0-do.2` 为 `6.12.94`），升级或新增节点池时要特别留意 | GPU 节点池统一 OS 和内核，构建前用下一行（构建只取一个内核版本）里的命令确认。确需异构节点，见本表下方的说明 |
| 构建只取一个内核版本 | `TARGET_KERNEL` 是构建参数。若 GPU 节点池内核不一致（部分已升级），镜像只匹配其中一部分，不匹配的节点驱动 Pod 启动失败，表面上像"只有一半 GPU 可用" | 构建前确认所有 GPU 节点内核一致：`kubectl get nodes -l doks.digitalocean.com/gpu-brand=nvidia -o custom-columns=NAME:.metadata.name,KERNEL:.status.nodeInfo.kernelVersion` |
| CUDA keyring SHA256 硬编码 | Dockerfile 对 `cuda-keyring_1.1-1_all.deb` 做了 SHA256 校验。NVIDIA 重新打包（如轮换 GPG 密钥）后校验不匹配，`docker build` 终止 | 重新下载 `.deb`，用 `sha256sum` 计算新值，替换 Dockerfile 中的值 |
| `shutdown_handler` 不区分初始化阶段 | Pod 收到 SIGTERM 时总是尝试 `rmmod`。若在初始化中途被杀且旧 workload 仍占着模块，`rmmod` 失败会被脚本静默忽略，旧模块残留，下一个 Pod 检测到已加载就跳过 `modprobe`，新旧版本不一致时可能出现模块与固件不匹配 | 正常流程里 GPU Operator 升级会先 cordon / drain，等 GPU workload 撤走再替换驱动 Pod，不会触发；不要在节点上还有 GPU workload 时强行滚动升级驱动 |
| 驱动版本被 CUDA 仓库下架 | NVIDIA 会随时间清理旧驱动版本，`DRIVER_VERSION` 必须是仓库里当前仍有的版本 | 构建前用 `apt-cache madison nvidia-kernel-open-dkms \| head` 确认 |
| persistence mode 为 Disabled | 驱动脚本以 `nvidia-persistenced --no-persistence-mode` 启动守护进程：进程在运行，但 `nvidia-smi` 里 `Persistence-M` 显示 `Off`。`dcgmi diag -r 1` 会因此报 `software: Fail`（`Persistence mode for GPU 0 is disabled`）。对本文验证过的 vLLM 推理负载没有观察到影响，实测中它只影响 `dcgmi diag` 的诊断结果。驱动脚本的注释还提到可能影响空闲后首次 CUDA 调用的初始化延迟（**未实测**） | 在节点上执行 `nvidia-smi -i 0 -pm 1`（宿主机用 `chroot /run/nvidia/driver nvidia-smi -i 0 -pm 1`），或修改 `nvidia-driver` 脚本去掉 `--no-persistence-mode` 后重建镜像。**两种方式均未实测**，脚本是特意用该参数启动的，改动前请先在测试节点验证。本文未做改动 |
| 15 个包只验证了推理 | 换 workload（MPS、NVDEC、TensorRT 等）可能缺库 | 按报错的 `.so` 补包，并同样锁定版本（见 [1.3](#ch1)） |

**关于"必须一致"的适用范围：** 上表是本文这套部署方式的限制，不是 GPU Operator 的普遍限制。依据 `v26.7.0` 源码，其他方式可以放宽：

| 方式 | OS / 内核 | 说明 |
|---|---|---|
| `ClusterPolicy` + 自建 DKMS 镜像（**本文**） | 都必须一致 | 如上表 |
| 预编译驱动（`usePrecompiledDrivers`） | 内核可以不同 | Operator 遍历所有 GPU 节点，建立"内核版本 → OS"映射（`getKernelVersionsMap`），**每个内核版本创建一个 DaemonSet**（名字里带内核版本和 OS）。仅当"同一个内核版本对应不同 OS"时报错 `different OS versions found for the same kernel version ... unsupported configuration` |
| `NVIDIADriver` CRD（`driver.nvidiaDriverCRD.enabled=true`，chart 默认 `false`） | 可以按节点池区分 | 源码按节点池（`getNodePools`，依据内核、OS 等）渲染驱动，每个节点池一个驱动实例 |

> 以上两种替代方式只读了源码，**本文没有实测**；若采用，需要重新设计镜像构建和部署方式。另外，NVIDIA 官方通用驱动镜像是否在 Pod 启动时现场编译模块（因而内核不必与镜像绑定），我没有核对过，请当作待确认。
