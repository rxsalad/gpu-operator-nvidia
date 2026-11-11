<a id="top"></a>

# nvidia_peermem 详解

> 本文介绍 `nvidia_peermem` 内核模块：它是什么、与周边组件的关系、怎么编译和加载、怎么查看和排障。所有"实测"数据来自 `rs-mkc1-operator-advance` 集群（B300×8 节点，驱动 `590.48.01`，节点预装 OFED 26.01）；"源码"指读了驱动镜像里 `/usr/src/nvidia-590.48.01/kernel-open/` 下 `nvidia-peermem` 的源码；"官方文档"指 NVIDIA 公开文档，来源列在文末；没有证据的写"未验证"。部署过程见 [advance.md](advance.md)。

## 目录

| 章节 | 内容 |
|---|---|
| [1. 一句话](#s1) | 它是什么 |
| [2. 背景概念](#s2) | RDMA、GPUDirect RDMA、PeerDirect |
| [3. 与周边组件的关系](#s3) | 软件栈、依赖关系 |
| [4. 工作原理](#s4) | 向 `ib_core` 注册 peer memory client |
| [5. 编译与依赖](#s5) | 为什么有"空壳"和"完整"两种产物 |
| [6. 加载与参数](#s6) | `modprobe`、模块参数、GPU Operator 中的管理方式 |
| [7. 如何查看](#s7) | 宿主机、驱动容器、Kubernetes 三个层面的检查命令 |
| [8. 功能验证](#s8) | 怎么证明 GPUDirect RDMA 真的在工作（本集群未执行） |
| [9. 排障](#s9) | 常见现象、原因、处理 |
| [10. 与 DMA-BUF 路径的关系](#s10) | 另一条 GPUDirect RDMA 路径 |
| [11. 本集群实测小结与来源](#s11) | |

---

<a id="s1"></a>

## 1. 一句话

`nvidia_peermem` 是 NVIDIA 驱动附带的一个内核模块，让 RDMA 网卡（这里是 ConnectX）能够**直接读写 GPU 显存**，不经过 CPU 内存中转。它是 **GPUDirect RDMA** 的桥接层，依赖 Mellanox/NVIDIA 的 OFED（MOFED）提供的 peer memory 接口。

官方文档对它的描述（NVIDIA 驱动 README）："provides Mellanox InfiniBand based HCAs direct peer-to-peer read and write access to the NVIDIA GPU's video memory"。

**什么时候需要它：** 多节点通信（NCCL 经 RoCE/InfiniBand）想让网卡直接访问 GPU 显存时。单节点内 8 张 GPU 之间走 NVSwitch/NVLink，不经过网卡，**不需要**它。

[↑ 返回顶部](#top)

<a id="s2"></a>

## 2. 背景概念

**RDMA（远程直接内存访问）：** 网卡直接读写另一台机器的内存，绕过操作系统内核和 CPU 拷贝。RoCE 是 RDMA 在以太网上的实现。

**GPUDirect RDMA：** 官方文档的定义："a technology introduced in Kepler-class GPUs and CUDA 5.0 that enables a direct path for data exchange between the GPU and a third-party peer device using standard features of PCI Express."。没有它时，数据要从 GPU 拷到系统内存，再由网卡发出；有它时，网卡通过 PCIe 直接访问 GPU 显存：

```
没有 GPUDirect RDMA:   GPU 显存 → 系统内存 → 网卡 → 网络
有   GPUDirect RDMA:   GPU 显存 ───────────→ 网卡 → 网络        （PCIe 点对点）
```

**PeerDirect / peer memory client：** MOFED 在 InfiniBand 核心层（`ib_core`）里提供了一套接口，让"其他设备的内存"（比如 GPU 显存）可以注册成一种"peer memory"，供网卡做 DMA。`nvidia_peermem` 就是这套接口的 **NVIDIA GPU 一侧的客户端**。

**为什么需要这一层：** 应用把 GPU 显存地址交给网卡驱动注册（`ibv_reg_mr`）时，InfiniBand 核心只认识普通的系统内存页。它需要有人回答"这个地址是不是 GPU 显存？对应的物理页和总线地址是什么？怎么锁定它、怎么解除？"，`nvidia_peermem` 就是回答这些问题的那一层。

[↑ 返回顶部](#top)

<a id="s3"></a>

## 3. 与周边组件的关系

```
┌──────────────────────────────────────────────────────────┐
│ 应用层：NCCL / UCX / MPI / 用户程序（对 GPU 指针 ibv_reg_mr） │
├──────────────────────────────────────────────────────────┤
│ libibverbs / rdma-core（用户态）                            │
├──────────────────────────────────────────────────────────┤
│ ib_uverbs ── ib_core（MOFED 版）── mlx5_ib ── mlx5_core    │   ← RDMA 栈（DO 预装的 MOFED）
│                  ▲ ib_register_peer_memory_client          │
│                  │                                         │
│            nvidia_peermem   ←── 本文主角                    │
│                  │ nvidia_p2p_get_pages / dma_map_pages …  │
│                  ▼                                         │
│               nvidia.ko（GPU 驱动核心）                      │
├──────────────────────────────────────────────────────────┤
│ 硬件：GPU（显存 BAR）  ←── PCIe ──→  ConnectX 网卡            │
└──────────────────────────────────────────────────────────┘
```

| 组件 | 与 `nvidia_peermem` 的关系 | 本集群实测 |
|---|---|---|
| `nvidia.ko` | **导出** `nvidia_p2p_*` 系列函数（`nvidia_p2p_get_pages`、`nvidia_p2p_dma_map_pages` 等），`nvidia_peermem` 调用它们来锁定显存并获得总线地址。必须先加载 | 模块依赖 `nvidia`；`nvidia_peermem` 与 `nvidia` 版本一致（都是 `590.48.01`） |
| `ib_core`（MOFED） | **导出** `ib_register_peer_memory_client` / `ib_unregister_peer_memory_client`，`nvidia_peermem` 调用它们注册自己。这两个符号是 **MOFED 提供的**：镜像构建时只有 Debian 的内核头文件，`conftest` 没有在其符号表里找到它们，peermem 就编成了空壳（见 [5.2](#s5)），说明 Debian 内核自带的 `ib_core` 没有导出它们 | 节点上的 `ib_core`、`ib_uverbs`、`mlx5_ib`、`mlx5_core` 的文件都在 `/lib/modules/.../updates/dkms/`，是 MOFED 的 DKMS 产物 |
| `ib_uverbs` | 模块依赖（`depends: nvidia,ib_uverbs`），`nvidia_peermem` 是它的"使用者" | `ib_uverbs` 的 holders 为 `mlx5_ib nvidia_peermem rdma_ucm` |
| `mlx5_ib` / `mlx5_core` | 网卡驱动，真正发起 DMA 的一方；本集群驱动脚本在加载 peermem 前要求 `mlx5_ib` 已加载 | 已加载 |
| GPU 与网卡的 PCIe 拓扑 | 决定点对点 DMA 的路径与带宽：同一 PCIe 交换机下（`PIX`/`PXB`）最好，跨 NUMA（`SYS`）最差 | `nvidia-smi topo -m`：每张 GPU 与配对的 2 个 NIC 是 `PXB`，与另一侧 NUMA 的 NIC 是 `SYS` |
| NVSwitch / NVLink / Fabric Manager | **无关**：它们负责节点内 GPU 之间的互联，不走网卡 | 单节点内 8 卡 `NV18` |
| `nv_peer_mem`（旧模块） | 它的前身，已被取代；官方文档说两者可以共存但"只能同时加载一个" | 本节点没有 |
| DMA-BUF 路径 | 另一种实现 GPUDirect RDMA 的方式，不需要 peer memory 模块（见 [10](#s10)） | 未使用 |
| IOMMU / ACS | 会影响 PCIe 点对点能否直通 | 内核日志显示 IOMMU 默认域类型为 `Translated`；对点对点 DMA 的影响**未验证** |

[↑ 返回顶部](#top)

<a id="s4"></a>

## 4. 工作原理

**模块信息**（实测，`modinfo`）：`description: NVIDIA GPU memory plug-in`，`license: Dual BSD/GPL`，`author: Yishai Hadas`。随源码附带的 `peer_mem.h` 是 Mellanox 的 peer memory 接口头文件（版权 Mellanox Technologies 2014–2020）。

**加载时做什么**（源码，`nv_mem_client_init`）：向 `ib_core` **注册 peer memory client**，调用的就是 `ib_register_peer_memory_client`。源码里定义了两套回调（带失效回调的 `nv_mem_client_ex`，以及用 NULL 回调的 `nv_mem_client_nc`）。回调表如下：

| 回调 | 源码里的实现 | 作用（根据名称与调用关系推断，未逐行验证） |
|---|---|---|
| `acquire` | `nv_mem_acquire` | 判断给定的虚拟地址是不是 GPU 显存，是则"认领" |
| `get_pages` | `nv_mem_get_pages` | 调 `nvidia_p2p_get_pages`（或 `nvidia_p2p_get_pages_persistent`）锁定显存，得到页表 |
| `dma_map` | `nv_dma_map` | 调 `nvidia_p2p_dma_map_pages`，得到网卡可用的 DMA（总线）地址 |
| `dma_unmap` | `nv_dma_unmap` | 解除映射 |
| `put_pages` | `nv_mem_put_pages` | 释放页表、解除锁定 |
| `get_page_size` | `nv_mem_get_page_size` | 返回页大小 |
| `release` | `nv_mem_release` | 释放上下文 |

**一次注册的大致流程**（由上表和 PeerDirect 机制推断）：

```
应用 ibv_reg_mr(GPU 指针)
  → ib_core 询问已注册的 peer client："这个地址是你的吗？"（acquire）
  → nvidia_peermem 回答"是"，调用 nvidia.ko 锁定显存并取得页表（get_pages）
  → 建立 DMA 映射，把总线地址交给网卡（dma_map）
  → 之后网卡直接对这段 GPU 显存做 RDMA 读写
  → 应用释放时 dma_unmap / put_pages / release
```

**为什么模块本身很小：** 本集群重建出的 `nvidia-peermem.ko.xz` 只有 7088 字节，它只做"翻译和注册"，真正的显存管理在 `nvidia.ko`，真正的 DMA 在网卡驱动里。

[↑ 返回顶部](#top)

<a id="s5"></a>

## 5. 编译与依赖

这是最容易出问题的部分，也是为什么自建驱动镜像必须在节点上重建它（见 [advance.md 的 2.5](advance.md#ch2-mofed)）。

### 5.1 编译时如何找到 MOFED（源码）

**第一步，`conftest.sh` 判断有没有 peer memory 符号。** 检查 `Module.symvers` 里是否导出了 `ib_register_peer_memory_client` 和 `ib_unregister_peer_memory_client`，按这个顺序找：

1. 内核自己的 `Module.symvers`；
2. `/usr/src/ofa_kernel/<arch>/<内核版本>/Module.symvers`；
3. `/usr/src/ofa_kernel/<内核版本>/Module.symvers`；
4. `/usr/src/ofa_kernel/default/Module.symvers`；
5. `/var/lib/dkms/mlnx-ofed-kernel/*/build/Module.symvers`。

找到则定义宏 `NV_MLNX_IB_PEER_MEM_SYMBOLS_PRESENT`，否则不定义。

**第二步，`nvidia-peermem.Kbuild` 选择 MOFED 头文件目录。** 依次尝试 `/usr/src/ofa_kernel/<arch>/<内核版本>`、`/usr/src/ofa_kernel/<内核版本>`、`/usr/src/ofa_kernel/default`、`/var/lib/dkms/mlnx-ofed-kernel`，选第一个存在的目录，加入头文件路径（`include`、`include/rdma`），并把它的 `Module.symvers` 作为 `KBUILD_EXTRA_SYMBOLS`，这样链接时才能拿到 MOFED 里 `ib_*` 符号的版本信息（CRC）。Kbuild 的注释原话："MOFED's Module.symvers is needed for the build to find the additional ib_* symbols."

### 5.2 没有 MOFED 时：编出一个"空壳"

源码里整个实现被包在 `#if defined(NV_MLNX_IB_PEER_MEM_SYMBOLS_PRESENT)` 里；没有定义这个宏时，初始化函数只剩一行：

```c
#else
    return -EINVAL;
#endif
```

也就是说，**在没有 MOFED 的环境里编译，仍然能编出 `nvidia-peermem.ko`，但它是一个空壳，`init` 直接返回 `-EINVAL`**，`modprobe` 会报 `Invalid argument`。这与实测完全吻合：

| | 镜像里的旧版（无 MOFED 时编译） | 重建版（有 MOFED 时编译） |
|---|---|---|
| 文件大小 | 2292 字节 | 7088 字节 |
| `modinfo` 的 `depends` | （空） | `nvidia,ib_uverbs` |
| 未定义符号里的 `ib_*` | **没有** | `ib_register_peer_memory_client`、`ib_unregister_peer_memory_client` |
| modversions 条目数（`modprobe --dump-modversions`） | 4 | 26，包含这两个 `ib_*` 符号的 CRC（`0xb4ddaa42`、`0xbde5c050`） |
| `modprobe` 结果 | `Invalid argument` | 成功，被 `ib_uverbs` 使用 |

所以"`depends` 里有没有 `ib_uverbs`"是判断 peermem 是空壳还是完整版的最简单办法。

### 5.3 其他依赖

- **内核绑定：** 模块带有 `vermagic`（本集群为 `6.12.94+deb13-amd64 SMP preempt mod_unload modversions`），只能加载到对应内核；内核升级后要重新编译。
- **DKMS 签名：** 重建的模块由 DKMS 签名（`signer: DKMS module signing key`）。若启用了 Secure Boot 或强制模块签名，要确保签名密钥被信任（本集群未启用相关限制，未验证）。
- **MOFED 升级后要重建：** `nvidia_peermem` 是对着某一版 MOFED 的符号 CRC 编译的，MOFED 升级后需要重新编译。

[↑ 返回顶部](#top)

<a id="s6"></a>

## 6. 加载与参数

**加载：** 具备条件（内核有 peer memory 支持，通常来自 MOFED；GPU 驱动已装好）后，以 root 执行：

```bash
modprobe nvidia-peermem
```

（官方文档写法；模块名里 `-` 和 `_` 等价。）要开机自动加载，可以写进 `/etc/modules`；在 GPU Operator 里则由驱动 Pod 负责（见下）。加载顺序由模块的 `depends` 决定：`nvidia` → `ib_uverbs`（MOFED 自带）→ `nvidia_peermem`；`modinfo` 的 `depends` 里没有 `ib_uverbs`，就说明它是空壳（见 [5.2](#s5)）。

**模块参数**（实测，`/sys/module/nvidia_peermem/parameters/`，也见 `modinfo -p`）：

| 参数 | 本集群的值 | 含义 |
|---|---|---|
| `peerdirect_support` | `0` | peer memory 接口的兼容级别：`0`（默认）适用于接口大致相当于 MOFED 5.1 的内核，`1` 用于老接口（官方文档："required in combination with the legacy PeerDirect APIs, as currently shipping in MOFED 5.0 and older releases"） |
| `persistent_api_support` | `1` | 是否使用 persistent 版的页表 API：`0` 为 legacy，`1`（默认）使用（`modinfo` 的描述；驱动 README 里没有提到这个参数） |

**在 GPU Operator 中的管理：**

- `driver.rdma.enabled=true`：驱动 DaemonSet 里保留 `nvidia-peermem-ctr` sidecar（官方文档："present only if you were required to specify the `driver.rdma.enabled=true` argument"）；
- `driver.rdma.useHostMofed=true`：宿主机已有 MOFED 时，把宿主机 `/usr/src` 挂进驱动 Pod，供重建 peermem 使用；
- sidecar 执行 `reload_nvidia_peermem`（等 `nvidia` 模块就绪后 modprobe），启动与存活探针是 `probe_nvidia_peermem`（`lsmod` 里有 `nvidia_peermem` 就算健康）；
- 本集群自建驱动镜像的脚本，在驱动容器里（Fabric Manager 之后）也会直接 `modprobe nvidia_peermem`，失败即让 Pod 崩溃。

**注意 sidecar 的局限（实测）：** 重建发生在驱动容器自己的文件系统里，sidecar 用的是镜像里的旧文件。如果镜像里是空壳，sidecar 单独 `modprobe` 就会报 `Invalid argument`（见 [9](#s9)）。

[↑ 返回顶部](#top)

<a id="s7"></a>

## 7. 如何查看

### 7.1 宿主机（SSH 到 GPU 节点）

| 目的 | 命令 | 本集群输出与解读 |
|---|---|---|
| 是否已加载 | `lsmod \| grep nvidia_peermem` | `nvidia_peermem  16384  0`：已加载，被使用数为 0（它自身是被 `ib_uverbs` 引用） |
| 谁在使用它 | `ls /sys/module/ib_uverbs/holders` | `mlx5_ib nvidia_peermem rdma_ucm` |
| 版本 | `cat /sys/module/nvidia_peermem/version` | `590.48.01`，应与 `/sys/module/nvidia/version` 相同 |
| 参数 | `cat /sys/module/nvidia_peermem/parameters/*` | `peerdirect_support=0`、`persistent_api_support=1` |
| 引用计数 | `cat /sys/module/nvidia_peermem/refcnt` | `0` |
| 内核符号 | `grep -E 'nvidia_p2p_get_pages' /proc/kallsyms` | 能看到 `[nvidia]` 导出的 `nvidia_p2p_get_pages`、`nvidia_p2p_get_pages_persistent` |
| 提供 `ib_*` 的模块来自哪里 | `modinfo -F filename ib_core ib_uverbs` | 都在 `/lib/modules/.../updates/dkms/`，说明是 MOFED 的 DKMS 版本，不是内核自带的 |
| 加载失败原因 | `dmesg \| grep -i peermem` | 本集群无输出（没有报错） |

**注意：** 宿主机上 `modinfo nvidia_peermem` 会报 `Module not found`，因为模块文件在驱动容器的文件系统里；用 `/sys/module/` 即可。

### 7.2 驱动容器内（`kubectl exec` 或 `chroot /run/nvidia/driver`）

| 目的 | 命令 | 解读 |
|---|---|---|
| 是空壳还是完整版 | `modinfo /lib/modules/$(uname -r)/updates/dkms/nvidia-peermem.ko.xz \| grep depends` | 应为 `nvidia,ib_uverbs`；为空就是空壳 |
| 是否真的引用了 `ib_*` | `xz -dc <ko.xz> > /tmp/pm.ko; nm -u /tmp/pm.ko \| grep ib_` | 完整版应有 `ib_register_peer_memory_client`、`ib_unregister_peer_memory_client` |
| 符号版本（CRC） | `modprobe --dump-modversions /tmp/pm.ko` | 完整版 26 条，含两个 `ib_*`；空壳只有 4 条 |
| 文件大小 | `ls -l <ko.xz>` | 完整版约 7 KB，空壳约 2.3 KB |
| 签名者 | `modinfo <ko.xz> \| grep signer` | `DKMS module signing key` |

### 7.3 Kubernetes

| 目的 | 命令 | 解读 |
|---|---|---|
| sidecar 是否存在 | `kubectl -n gpu-operator get pods -l app=nvidia-driver-daemonset` | `READY` 为 `2/2` 表示有 `nvidia-peermem-ctr`；`driver.rdma.enabled=false` 时只有 1 个容器 |
| sidecar 日志 | `kubectl -n gpu-operator logs <driver-pod> -c nvidia-peermem-ctr` | 官方文档说成功时输出 `successfully loaded nvidia-peermem module`；**本集群自建镜像的脚本日志格式不同**，失败时是 `WARN: nvidia_peermem modprobe failed` |
| 驱动容器日志 | `kubectl -n gpu-operator logs <driver-pod> -c nvidia-driver-ctr \| grep -i peermem` | 本集群：`rebuilding nvidia DKMS modules against host MOFED`、`nvidia-peermem.ko now linked against MOFED ib_uverbs`、`modprobe nvidia_peermem` |
| 验证就绪标记 | `ls /run/nvidia/validations/`（驱动容器内或宿主机） | 本集群有 `nvidia-peermem-ready` |

[↑ 返回顶部](#top)

<a id="s8"></a>

## 8. 功能验证

上面只能证明"模块加载了、符号链接对了"，**不能证明 GPUDirect RDMA 真的在工作**。真正的验证需要让网卡去访问 GPU 显存。**以下方法本集群都没有执行**（集群只有一个 GPU 节点，且没有安装相应测试工具），仅列出思路：

| 方法 | 思路 | 备注 |
|---|---|---|
| 直接注册 | 用 CUDA 分配一块显存，对它调用 `ibv_reg_mr`；成功说明 peer memory 路径可用，失败（如 `EFAULT`）则不可用 | 最直接，需要自己写一段小程序 |
| perftest | `ib_write_bw` 等工具带 `--use_cuda=<GPU 序号>` 选项，在 GPU 显存之间做 RDMA 带宽测试 | 需要两个节点或同节点的两个 HCA；是否带该选项取决于 perftest 的编译方式 |
| NCCL | 设置 `NCCL_DEBUG=INFO` 运行多节点 all-reduce，日志里通常会提示是否启用了 GPU Direct RDMA；对比 `NCCL_NET_GDR_LEVEL` 开关前后的带宽 | 措辞以实际 NCCL 版本为准，未在本集群验证 |
| 性能表现 | 没有 peermem 时多节点带宽会明显下降（数据要先拷到系统内存）；单节点 NVLink 带宽不受影响 | 这就是本集群驱动脚本"peermem 加载失败即 fatal"的理由 |

[↑ 返回顶部](#top)

<a id="s9"></a>

## 9. 排障

| 现象 | 可能的原因 | 处理 |
|---|---|---|
| `modprobe nvidia_peermem` 报 `Invalid argument` | 加载的是**空壳**（编译时没有 MOFED，`init` 返回 `-EINVAL`），见 [5.2](#s5) | 查 `depends` 是否含 `ib_uverbs`；确认 `/usr/src/ofa_kernel/.../Module.symvers` 可见后重建（`dkms remove` 加 `dkms install`）。**本集群 sidecar 的那条 `WARN` 就是这个原因** |
| `Unknown symbol ib_register_peer_memory_client` | 当前运行的 `ib_core` 没有导出 peer memory 接口（比如用了内核自带 RDMA 栈而不是 MOFED），或模块与 MOFED 的 CRC 不一致 | 确认运行的是 MOFED 的 `ib_core`（`modinfo -F filename ib_core`）；MOFED 升级后重建 peermem |
| `modprobe: FATAL: Module nvidia_peermem not found` | 没有 DKMS 构建、或构建在别的内核上 | `dkms status` 看是否 `installed`，确认内核版本一致 |
| 驱动脚本报 `mlx5_ib not loaded` | 宿主机 RDMA 栈没起来 | 查节点的 MOFED 是否正常加载（`lsmod \| grep mlx5`） |
| 脚本报 `Host MOFED tree not found` | 没挂载宿主机 `/usr/src`，或节点上没有 MOFED | 检查 `driver.rdma.useHostMofed=true` 和节点上的 `/usr/src/ofa_kernel-dkms/.../Module.symvers` |
| `nvidia_peermem` 与 `nv_peer_mem` 冲突 | 两个模块同时存在，官方说只能加载一个 | 卸载旧的 `nv_peer_mem` |
| 驱动 Pod 重启后 peermem 不可用 | 模块在上一个 Pod 的容器文件系统里重建，新 Pod 需要重新构建（**推断**，未实测） | 看驱动 Pod 日志里是否又走了重建路径 |
| 内核或 MOFED 升级后失败 | `vermagic` 或符号 CRC 对不上 | 重新构建对应的驱动镜像或重建模块 |
| 多节点带宽异常低但没有报错 | peermem 没生效，数据在走系统内存 | 先按第 7 节确认模块完整，再按第 8 节做真实验证 |

[↑ 返回顶部](#top)

<a id="s10"></a>

## 10. 与 DMA-BUF 路径的关系

GPUDirect RDMA 还有另一种实现：**DMA-BUF**。它不需要 `nvidia_peermem` 这类 peer memory 模块，由 GPU 驱动把显存导出成 dma-buf，网卡驱动导入。

**官方文档的说法**（GPU Operator 文档）：把 DMA-BUF 列为**推荐**方式（安装命令里不需要任何 RDMA 参数），而 `driver.rdma.enabled=true` 被称为 "Legacy nvidia-peermem approach"。DMA-BUF 的要求写的是：开源内核模块驱动（"An Open Kernel module driver is required"）、CUDA 11.7 或更高、Linux 内核 5.12 或更高。

**本集群节点的情况：**

| 项 | 本节点 | 官方要求 |
|---|---|---|
| 内核模块类型 | 开源（`NVIDIA UNIX Open Kernel Module`，`/proc/driver/nvidia/version`） | 开源 ✔ |
| 内核版本 | `6.12.94` | ≥ 5.12 ✔ |
| CUDA | 驱动支持 CUDA 13.1 | ≥ 11.7 ✔ |
| 内核配置 | `CONFIG_DMA_SHARED_BUFFER=y`；**`CONFIG_PCI_P2PDMA` 未设置**；**`CONFIG_DMABUF_MOVE_NOTIFY` 未设置**（`/boot/config-*` 实测） | 官方页面没有把这两项列为前提；NVIDIA 导出方源码只以 `CONFIG_DMA_SHARED_BUFFER` 为编译条件，没有引用这两项（**源码**）；导入方（RDMA 子系统）是否依赖，**未验证** |

**结论与待办：** 本集群当前走的是 peermem（legacy）路径，因为自建镜像的脚本把 peermem 当成必需项。DMA-BUF 路径的实测结果见 [DMA-BUF.md 的第 8 节](DMA-BUF.md#s8)：**GPU 驱动可以把显存导出成 dma-buf**（`cuMemGetHandleForAddressRange` 返回 0，导出名 `nv_dmabuf`），**宿主机 RDMA 栈具备导入接口**（`ib_umem_dmabuf_*`、`ibv_reg_dmabuf_mr`）；但端到端注册（`ibv_reg_dmabuf_mr`）和 NCCL 都**没有验证**，所以"能否替代 peermem、性能是否相当"仍是未验证的。

[↑ 返回顶部](#top)

<a id="s11"></a>

## 11. 本集群实测小结与来源

| 项 | 结果 |
|---|---|
| 模块状态 | 已加载，版本 `590.48.01`，被 `ib_uverbs` 使用 |
| 产物类型 | 重建版（7088 字节，`depends: nvidia,ib_uverbs`，引用 `ib_register_peer_memory_client`）；镜像里的旧版是空壳（2292 字节，无 `ib_*` 引用） |
| 与 MOFED 的关系 | 对着节点的 OFED 26.01 编译；`ib_core` 等是 MOFED 的 DKMS 版本 |
| 参数 | `peerdirect_support=0`，`persistent_api_support=1` |
| 功能验证（真的读写 GPU 显存） | **未验证** |
| DMA-BUF 路径是否可用 | 导出方**实测可用**，导入接口**存在**（见 [DMA-BUF.md](DMA-BUF.md#s8)）；端到端与 NCCL **未验证** |

**来源：**

- [NVIDIA 驱动 README：GPUDirect RDMA Peer Memory Client（590.48.01）](https://download.nvidia.com/XFree86/Linux-x86_64/590.48.01/README/nvidia-peermem.html)
- [NVIDIA GPUDirect RDMA 文档](https://docs.nvidia.com/cuda/gpudirect-rdma/)
- [GPU Operator：GPUDirect RDMA 与 GPUDirect Storage](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-rdma.html)
- 驱动镜像内的源码：`/usr/src/nvidia-590.48.01/kernel-open/nvidia-peermem/`（`nvidia-peermem.c`、`nvidia-peermem.Kbuild`、`peer_mem.h`）和 `kernel-open/conftest.sh`
