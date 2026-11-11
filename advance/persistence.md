<a id="top"></a>

# persistence mode 与 nvidia-persistenced 详解

> 本文介绍 NVIDIA GPU 的 **persistence mode**（持久化模式）和守护进程 `nvidia-persistenced`：概念、官方文档的说法、与周边组件的关系、本集群驱动脚本的做法与上游的差异、对照实验，以及如何查看和排障。
>
> **证据标记：** **实测** = 在 `rs-mkc1-operator-advance`（B300×8 节点，驱动 `590.48.01`）上亲自执行并看到结果；**官方** = NVIDIA 公开文档和 `nvidia-persistenced --help`；**上游** = 阅读了 NVIDIA 官方 `gpu-driver-container` 的源码；**◐** = 只来自搜索结果摘要或第三方文章，未逐页核对；没有证据的写"未验证"。
>
> 相关文档：[advance.md](advance.md)（部署过程）、[nvidia_peermem.md](nvidia_peermem.md)、[DMA-BUF.md](DMA-BUF.md)。

## 目录

| 章节 | 内容 |
|---|---|
| [1. 一句话](#s1) | |
| [2. 背景概念](#s2) | GPU 状态为什么会被拆掉；两种持久化实现 |
| [3. 守护进程如何工作](#s3) | 官方说法、命令行参数 |
| [4. 与周边组件的关系](#s4) | CUDA、nvidia-smi、DCGM、其他持有者、驱动卸载 |
| [5. 本集群的脚本与上游的差异](#s5) | `--no-persistence-mode` 的来龙去脉 |
| [6. 对照实验](#s6) | 关闭与开启对 CUDA 初始化耗时和 `dcgmi diag` 的影响 |
| [7. 如何查看与切换](#s7) | 命令清单 |
| [8. 排障](#s8) | |
| [9. 建议与未验证事项](#s9) | |
| [10. 来源](#s10) | |

---

<a id="s1"></a>

## 1. 一句话

**persistence mode 让 GPU 在"没有任何程序在使用它"的时候仍然保持初始化状态**，这样下一个 GPU 程序启动时不用重新初始化 GPU（在 8 卡 B300 节点上这一步很慢）。`nvidia-persistenced` 是实现它的守护进程：它**持有 GPU 的设备文件**，驱动因此不会拆掉 GPU 状态。

本集群的驱动脚本以 `nvidia-persistenced --no-persistence-mode` 启动守护进程：**进程在运行，但持久化模式是关闭的，它不持有任何设备文件，对 GPU 没有任何保持作用**。上游官方驱动容器的所有变体都用 `--persistence-mode`。

[↑ 返回顶部](#top)

<a id="s2"></a>

## 2. 背景概念

### 2.1 没有持久化时会发生什么

NVIDIA 驱动在没有任何客户端（进程）打开 GPU 的时候，会把 GPU 的初始化状态拆掉。下一个程序（哪怕只是 `nvidia-smi`）要重新初始化，会有明显延迟。官方文档对 persistence mode 的定义是："a user-settable driver property that keeps a target GPU initialized even when no clients are connected to it."（**官方**）

**本集群实测的代价**（B300×8，详见 [6](#s6)）：没有任何进程持有 GPU 且持久化关闭时，`cuInit` 约 **22.7 秒**，`nvidia-smi -L` 约 **12.7 秒**；打开后分别是约 4.3 秒和约 0.8 秒。

### 2.2 两种实现

| | legacy persistence mode | 持久化守护进程 `nvidia-persistenced` |
|---|---|---|
| 做法 | 驱动的一个属性，用 `nvidia-smi -pm 1` 设置 | 用户态守护进程，"running in the background and sleeps with the device files open" |
| 位置 | 内核模式驱动里的功能 | 用户态，"allowing the driver to operate within the assumptions of its original design" |
| 官方定位 | "near end-of-life and will be eventually deprecated in favor of the Persistence Daemon" | 更"优雅和健壮"的方案，推荐 |
| 与 `nvidia-smi -pm` 的关系 | 原本由它直接设置 | `nvidia-smi` 自驱动 319 版起通过守护进程的 RPC 接口来设置 persistence mode；本集群实测 `nvidia-smi -pm 1` 的输出是 `Enabled persistence mode via daemon for GPU ...` |

（以上引文来自 NVIDIA 驱动持久化文档的 "Persistence Mode (Legacy)" 与 "Persistence Daemon" 两页，**官方**。）

一个容易混淆的点：官方文档写到，守护进程"remains in the background until it is killed, **even if persistence mode is disabled for all devices**"。也就是说，**守护进程在运行，并不等于持久化模式是开着的**。

[↑ 返回顶部](#top)

<a id="s3"></a>

## 3. 守护进程如何工作

**官方说法**（驱动 README，590.48.01）："When persistence mode is enabled, the daemon holds the NVIDIA character device files open, preventing the NVIDIA kernel driver from tearing down device state when no other process is using the device." 它自己只是 "sleep while maintaining a reference to the NVIDIA device state"，不消耗设备资源。

**命令行参数**（`nvidia-persistenced --help`，**实测**，本节点驱动版本 590.48.01）：

| 参数 | 含义 |
|---|---|
| `--persistence-mode` / `--no-persistence-mode` | "By default, nvidia-persistenced starts with persistence mode enabled for all devices. Use '--no-persistence-mode' to force persistence mode off for all devices on startup." |
| `--uvm-persistence-mode` / `--no-uvm-persistence-mode` | 默认关闭。开启后 GPU 无法进入 PCIe Runtime D3 低功耗状态，并且"可能出现额外的 GPU 内存占用被报告" |
| `-u USERNAME` / `-g GROUPNAME` | 以指定用户/组运行；用户需要对 `/var/run/nvidia-persistenced` 有写权限 |
| `-V`（`--verbose`） | 默认只把错误、警告和启动/退出通知写入 syslog；加这个参数会同时记录 persistence mode 开关的状态变化 |

**pid 文件：** 守护进程在 `/run/nvidia-persistenced/nvidia-persistenced.pid` 留下 pid 文件（**实测**：进程唯一打开的"nvidia"相关文件就是它）；上游脚本停止守护进程时读的就是这个文件（**上游**）。

[↑ 返回顶部](#top)

<a id="s4"></a>

## 4. 与周边组件的关系

| 组件 | 关系 |
|---|---|
| **`nvidia.ko`（驱动）** | 持久化的对象：守护进程持有设备文件，驱动才不会拆掉 GPU 状态 |
| **CUDA 应用** | 第一个 CUDA 调用（如 `cuInit`）要初始化 GPU；持久化开启时这一步不再承担"冷初始化"的代价。**实测** 8 卡上 `cuInit` 仍有约 4.3 秒的固有开销，不会因为持久化消失 |
| **`nvidia-smi`** | `nvidia-smi -pm 1/0` 通过守护进程设置；`Persistence-M` 一列显示当前状态 |
| **DCGM（`dcgmi diag`）** | `diag -r 1` 的 `software` 项会检查 persistence mode，关闭时对每张 GPU 报 `Fail`，提示 `Persistence mode for GPU N is disabled. Enable persistence mode by running "nvidia-smi -i <gpuId> -pm 1" as root.`（**实测**） |
| **其他持有 GPU 的进程** | 任何打开 `/dev/nvidia*` 的进程都会让驱动保持 GPU 状态。**实测**本集群里 `nvidia-device-plugin`（37 个描述符）、`nv-hostengine`（38 个）、`dcgm-exporter`（13 个）一直持有，所以持久化关闭时，日常也没有可见的延迟；只有这些都不在的窗口才会暴露出来 |
| **驱动卸载（`rmmod`）** | 有进程持有设备文件时 `rmmod` 会失败。**上游**和本集群脚本卸载驱动前都会**先停守护进程**再 `rmmod`，所以"守护进程持有设备会妨碍卸载"不构成关闭持久化的理由 |
| **Fabric Manager / NVSwitch** | 本集群脚本注释称"B300 有 NVSwitch fabric，所以需要 persistenced 来保持稳定的 PCI 状态"。这个机制没有找到官方依据，**未验证** |
| **功耗** | ◐ 第三方文章称持久化模式会让空闲 GPU 多耗几瓦，换来不必在每次启动时承担长延迟；本集群没有测功耗，**未验证** |

[↑ 返回顶部](#top)

<a id="s5"></a>

## 5. 本集群的脚本与上游的差异

### 5.1 本集群 `nvidia-driver` 的做法

```bash
# B300 has NVSwitch fabric, so persistenced is required for stable PCI state.
start_persistenced() {
    if pgrep -x nvidia-persiste >/dev/null 2>&1; then
        log "nvidia-persistenced already running"
        return
    fi
    log "Starting nvidia-persistenced"
    /usr/bin/nvidia-persistenced --no-persistence-mode --user root \
        || fatal "nvidia-persistenced failed to start"
    sleep 1
    pgrep -x nvidia-persiste >/dev/null 2>&1 \
        || fatal "nvidia-persistenced exited immediately after start"
}
```

从代码能读出的信息：

- **进程名匹配：** `pgrep -x nvidia-persiste` 是因为进程名在内核里被截断为 15 个字符（**实测**：`comm=nvidia-persiste`）。
- **幂等：** 已在运行就直接返回，**不检查也不修改**它的 persistence mode。
- **启动检查：** 守护进程会 fork 到后台，所以 `sleep 1` 后用 `pgrep` 确认没有立刻退出。**只检查"进程存在"，不检查 GPU 的 persistence mode**，所以脚本认为成功，而 `nvidia-smi` 显示 Disabled、`dcgmi diag` 报 Fail。
- **参数：** `--no-persistence-mode` 强制关闭；`--user root` 多余（Dockerfile 没有 `USER` 指令，实测容器默认就是 root），无害。
- **意图与参数矛盾：** 注释想要的是"persistenced 保持稳定状态"，但参数让守护进程**不持有设备文件**（实测 0 个描述符），等于没起作用。

### 5.2 上游怎么做（**上游**，`gpu-driver-container`）

| 项 | 上游 |
|---|---|
| 启动参数 | rhel8、rhel10、ubuntu22.04、ubuntu24.04（含各自的 precompiled 版）**全部**是 `nvidia-persistenced --persistence-mode` |
| `--no-persistence-mode` | 整个上游仓库里**零匹配**，也没有任何关于关闭持久化的注释 |
| 卸载驱动 | 读 `/var/run/nvidia-persistenced/nvidia-persistenced.pid`，发 SIGTERM，最多等约 5 秒（50 次 × 0.1 秒），停不掉则报错失败；之后再停其他守护进程并 `rmmod` |
| 提交历史 | 本集群这份驱动脚本所在目录不在版本控制里；相关仓库的提交说明只有 "edit"，没有找到加这个参数的原因 |

### 5.3 结论

`--no-persistence-mode` 是本集群脚本**独有**的写法；上游没有它，也没有关闭持久化的理由。唯一的依据是脚本注释里那句"为了稳定的 PCI 状态"，但参数本身与这个意图矛盾。

[↑ 返回顶部](#top)

<a id="s6"></a>

## 6. 对照实验

**目的：** 查清 `--no-persistence-mode` 对 GPU 的实际影响（**实测**，2026-10-04）。

**工具：** 一个用 `dlopen` 加载 `libcuda` 的小程序，只调 `cuInit` 和创建 primary context，分别计时；用驱动镜像里的 `gcc` 在驱动容器里编译，不需要 CUDA toolkit：

```c
#include <stdio.h>
#include <dlfcn.h>
#include <time.h>
typedef int (*f_init)(unsigned int);
typedef int (*f_get)(int *, int);
typedef int (*f_retain)(void **, int);
typedef int (*f_release)(int);
static double now(void){struct timespec t;clock_gettime(CLOCK_MONOTONIC,&t);return t.tv_sec*1e3+t.tv_nsec/1e6;}
int main(void){
  void *h=dlopen("libcuda.so.1",RTLD_NOW); if(!h){puts("dlopen libcuda failed");return 1;}
  f_init cuInit=dlsym(h,"cuInit"); f_get cuDeviceGet=dlsym(h,"cuDeviceGet");
  f_retain ret=dlsym(h,"cuDevicePrimaryCtxRetain"); f_release rel=dlsym(h,"cuDevicePrimaryCtxRelease_v2");
  double t0=now(); int r=cuInit(0); double t1=now();
  int dev=0; r|=cuDeviceGet(&dev,0); void *ctx=0; r|=ret(&ctx,dev); double t2=now();
  if(rel) rel(dev);
  printf("rc=%d cuInit=%.0fms ctx_create=%.0fms total=%.0fms\n",r,t1-t0,t2-t1,t2-t0);
  return r!=0;
}
```

### 6.1 先看谁在持有 GPU 设备文件

在宿主机上扫描所有进程持有的 `/dev/nvidia*`：

| 进程 | 持有的 `/dev/nvidia*` 描述符 |
|---|---|
| `nvidia-device-plugin` | 37 |
| `nv-hostengine`（DCGM） | 38 |
| `dcgm-exporter` | 13 |
| **`nvidia-persistenced`**（`--no-persistence-mode`） | **0**（只有它自己的 pid 文件） |

即：以 `--no-persistence-mode` 启动时，守护进程在运行，但**没有持有任何 GPU 设备文件**。

### 6.2 计时对照

每组连续运行 5 次，结果稳定：

| 阶段 | 条件 | `cuInit` | `nvidia-smi -L` |
|---|---|---|---|
| 0 | persistence **Disabled**，device-plugin / hostengine / exporter 在运行（当前部署的常态） | 约 4.3 秒 | 约 0.8 秒 |
| 1 | persistence **Disabled**，**没有任何进程持有设备**（临时撤掉上述组件及 GFD） | **约 22.7 秒** | **约 12.7 秒** |
| 2 | `nvidia-smi -pm 1`（8 张全开）；守护进程持有 32 个设备文件描述符 | 约 4.3 秒 | 约 0.8 秒 |
| 3 | `nvidia-smi -pm 0`（改回）；守护进程持有的描述符回到 0 | **约 22.8 秒** | — |

- **阶段 1 与阶段 2：** 没有任何持有者时，持久化关闭让每次 CUDA 初始化多出约 18 秒；打开后回到 4.3 秒，改回关闭后又复现。与官方对 persistence mode 的描述一致。
- **阶段 0：** 当前部署里其他组件一直持有设备文件，所以持久化关闭**没有**造成额外延迟。延迟只会在"没有任何持有者"时出现，例如这些组件都不在运行、或刚好都被重启的窗口。
- **约 4.3 秒的 `cuInit` 不会因为持久化消失：** 这是在 8 张 GPU 上初始化 CUDA 的固有开销。22.7 秒那一段的具体成因（8 卡与 NVLink fabric 的重新初始化等）没有深究。

### 6.3 `dcgmi diag -r 1`

持久化开启时 `software` 项 8 张 GPU 全部 `Pass`；改回关闭后又是 `Fail`。所以这个 Fail 只因持久化关闭引起，**不是驱动或 GPU 故障**。

### 6.4 实验的副作用与还原

为了得到"没有任何持有者"的条件，实验中临时给节点打了标签 `nvidia.com/gpu.deploy.{device-plugin,dcgm,dcgm-exporter,gpu-feature-discovery}=false`，让 Operator 撤掉这些 Pod：

```bash
for c in device-plugin dcgm dcgm-exporter gpu-feature-discovery; do
  kubectl label node <GPU 节点> nvidia.com/gpu.deploy.$c=false --overwrite
done
# ……测量……
for c in device-plugin dcgm dcgm-exporter gpu-feature-discovery; do
  kubectl label node <GPU 节点> nvidia.com/gpu.deploy.$c=true --overwrite
done
```

实验后已改回 `true`，Pod 都已恢复，`nvidia.com/gpu` 重新上报为 8，persistence mode 改回原来的 Disabled。实验期间节点没有运行任何 GPU 工作负载。

[↑ 返回顶部](#top)

<a id="s7"></a>

## 7. 如何查看与切换

| 目的 | 命令 | 本集群输出 / 解读 |
|---|---|---|
| 各 GPU 的 persistence mode | `nvidia-smi --query-gpu=index,persistence_mode --format=csv` | 8 张都是 `Disabled` |
| 单卡详情 | `nvidia-smi -q -i 0 \| grep -i persistence` | `Persistence Mode : Disabled` |
| 守护进程是否在运行、什么参数 | `pgrep -a nvidia-persiste` | `/usr/bin/nvidia-persistenced --no-persistence-mode --user root` |
| 守护进程是否持有设备文件 | `ls -l /proc/$(pgrep -x nvidia-persiste)/fd \| grep -c '/dev/nvidia[0-9u]'` | 关闭时 `0`；`-pm 1` 后 `32` |
| 谁在持有 GPU | 宿主机上遍历 `/proc/*/fd`，统计指向 `/dev/nvidia*` 的描述符 | 见 6.1 的表 |
| 打开 / 关闭 | `nvidia-smi -pm 1` / `nvidia-smi -pm 0`（root，可加 `-i <序号>`） | 输出 `Enabled persistence mode via daemon for GPU ...`。这是运行时设置，**按脚本逻辑推断**驱动 Pod 重启后会被 `--no-persistence-mode` 重新关掉 |
| DCGM 检查 | `dcgmi diag -r 1` | `software` 项：关闭 `Fail`，开启 `Pass` |
| 守护进程日志 | 以 `-V` 启动后看 syslog | 记录 persistence mode 的状态变化；本集群未启用 |

**在本集群里怎么执行这些命令：** 宿主机上没有 `nvidia-smi` 和 `dcgmi`，用 `chroot /run/nvidia/driver nvidia-smi ...`，以及 `crictl exec` 进 DCGM 容器（见 [advance.md 第 5 章第 13 项](advance.md#ch5)）；也可以直接 `kubectl exec` 进驱动容器 `nvidia-driver-ctr`。

[↑ 返回顶部](#top)

<a id="s8"></a>

## 8. 排障

| 现象 | 可能的原因 | 处理 |
|---|---|---|
| `dcgmi diag -r 1` 报 `software: Fail`，提示 persistence mode 关闭 | 持久化关闭（本集群脚本的 `--no-persistence-mode`） | `nvidia-smi -pm 1` 可临时验证；根治要改脚本为 `--persistence-mode` 并重建镜像 |
| GPU 程序（甚至 `nvidia-smi`）启动很慢，多卡上尤其明显 | 持久化关闭，且当时没有其他进程持有 GPU | 打开持久化；确认 device plugin、DCGM 等是否在运行 |
| `nvidia-smi` 显示 `Persistence-M` 为 `Off`，但 `pgrep` 看得到守护进程 | 守护进程是以 `--no-persistence-mode` 启动的（"进程在"≠"功能在"） | 查进程的完整命令行；对比 `/proc/<pid>/fd` 里有没有 `/dev/nvidia*` |
| `nvidia-smi -pm 1` 之后过一会儿又变回 Disabled | 驱动 Pod 重启，脚本又用 `--no-persistence-mode` 启动了守护进程（推断） | 改脚本，而不是反复手工设置 |
| 卸载驱动（`rmmod`）失败，提示模块在使用 | 还有进程持有设备文件（包括守护进程） | 先停守护进程和所有 GPU 工作负载，再卸载；与持久化开关本身无关 |
| 开启持久化后观察到 GPU 内存占用增加 | 可能是 `--uvm-persistence-mode`（官方说明开启后可能额外报告 GPU 内存占用） | 本集群没有开启该参数，未验证 |

[↑ 返回顶部](#top)

<a id="s9"></a>

## 9. 建议与未验证事项

**建议（未做）：** 把 `nvidia-driver` 里的 `--no-persistence-mode` 去掉（或改为 `--persistence-mode`），与上游一致。这需要改脚本、bump `IMAGE_REV`、重建并推送镜像，再重新部署验证。依据：上游所有变体都用 `--persistence-mode`；实验证明开启后 `dcgmi diag` 通过、没有持有者时的冷启动延迟消失；没有找到关闭它的理由。

**未验证：**

| 项 | 说明 |
|---|---|
| 改成 `--persistence-mode` 后，驱动 Pod 启动顺序是否有副作用 | 要确认 Fabric Manager、peermem 的加载和驱动卸载都正常 |
| 脚本注释所说的"稳定的 PCI 状态" | 没有找到官方依据，也没有测到 |
| 持久化开启对功耗的影响 | 没有测 |
| 22.7 秒冷初始化的具体成因 | 没有深究 |
| 驱动 Pod 重启后持久化是否确实被重新关闭 | 按代码推断，没有实测 |
| `--uvm-persistence-mode` 的影响 | 本集群没有使用 |

[↑ 返回顶部](#top)

<a id="s10"></a>

## 10. 来源

- [NVIDIA：Persistence Mode (Legacy)](https://docs.nvidia.com/deploy/driver-persistence/persistence-mode-legacy.html)
- [NVIDIA：Persistence Daemon](https://docs.nvidia.com/deploy/driver-persistence/persistence-daemon.html)
- [NVIDIA Linux 驱动 README：Using the nvidia-persistenced Utility（590.48.01）](https://download.nvidia.com/XFree86/Linux-x86_64/590.48.01/README/nvidia-persistenced.html)
- `nvidia-persistenced --help`（驱动 `590.48.01`，在驱动容器里实测）
- NVIDIA 官方 `gpu-driver-container` 源码（rhel8、rhel10、ubuntu22.04、ubuntu24.04 的 `nvidia-driver`）
- ◐ 搜索结果摘要（关于功耗的第三方说法）
