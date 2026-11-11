<a id="top"></a>

# DMA-BUF 详解

> 本文介绍 Linux 的 **DMA-BUF** 框架：概念、产业标准与接口、各厂家的支持情况，以及它与 `nvidia_peermem`（旧的 GPUDirect RDMA 路径）的关系。
>
> **证据标记：** **实测** = 在 `rs-mkc1-operator-advance`（B300×8 节点，驱动 `590.48.01`，内核 `6.12.94`，节点预装 OFED 26.01）上亲自执行并看到结果；**源码** = 读了驱动镜像里 `/usr/src/nvidia-590.48.01/kernel-open/` 的源码；**官方** = NVIDIA、Linux 内核、Khronos、Intel 等的公开文档（来源列在文末）；**◐** = 只来自搜索结果摘要、第三方文章或 issue，**没有逐页核对**，仅供参考；没有证据的写"未验证"。
>
> 相关文档：[nvidia_peermem.md](nvidia_peermem.md)（peermem 路径）、[advance.md](advance.md)（部署过程）。

## 目录

| 章节 | 内容 |
|---|---|
| [1. 一句话](#s1) | |
| [2. 背景与核心概念](#s2) | 为什么需要它；exporter / importer、fd、attach / map、同步、动态导入 |
| [3. 历史与标准化](#s3) | 内核历史；"产业标准"指什么；各层接口一览 |
| [4. 在 GPUDirect RDMA 中的用法](#s4) | 从 CUDA 显存到 `ibv_reg_dmabuf_mr` 的完整链路 |
| [5. 与 nvidia_peermem 的对比](#s5) | |
| [6. NVIDIA 的实现细节](#s6) | 本节点驱动源码里的导出方实现 |
| [7. 各厂家支持情况](#s7) | NVIDIA、Mellanox、AMD、Intel、Habana、AWS、Broadcom、图形栈 |
| [8. 本集群实测](#s8) | 能导出吗？栈里有接口吗？还差什么？ |
| [9. 如何查看与验证](#s9) | 命令清单 |
| [10. 排障](#s10) | |
| [11. 小结与来源](#s11) | |

---

<a id="s1"></a>

## 1. 一句话

**DMA-BUF 是 Linux 内核里一套"在不同设备驱动之间共享缓冲区"的通用框架：一个驱动把缓冲区导出成一个文件描述符（fd），另一个驱动凭这个 fd 导入，二者共享同一块内存，不需要拷贝。** 在 GPUDirect RDMA 里，GPU 驱动是导出方，RDMA 网卡驱动是导入方：网卡拿到 GPU 显存的总线地址后，直接对显存做 RDMA。

和 `nvidia_peermem` 的区别在于：peermem 依赖 MOFED 私有的 peer memory 接口；DMA-BUF 用的是**主线内核自带的通用接口**，不依赖某一家厂商的内核模块。

[↑ 返回顶部](#top)

<a id="s2"></a>

## 2. 背景与核心概念

### 2.1 它要解决的问题

一块缓冲区往往要被多个设备依次使用：GPU 渲染、视频编码器压缩、显示控制器扫描输出、网卡发送。如果每对设备之间都要拷贝一次，既慢又浪费内存带宽。DMA-BUF 提供一个统一的"缓冲区共享"抽象，让这块内存**不动，只交接使用权**。内核文档的概括："The dma-buf subsystem enables hardware DMA buffer sharing across device drivers and subsystems."（**官方**）

最早的使用场景是显卡之间、显卡与视频/显示设备之间共享图形缓冲区（DRM PRIME，见 [3.1](#s3)）；后来被用到 GPU 与网卡、GPU 与存储之间的点对点 DMA。

### 2.2 核心概念

| 概念 | 含义 |
|---|---|
| **exporter（导出方）** | 持有真实缓冲区的驱动。实现 `struct dma_buf_ops` 里的操作，决定缓冲区怎么分配、怎么映射 |
| **importer（导入方）** | 想使用这块缓冲区的另一个驱动，不关心缓冲区怎么分配的 |
| **`struct dma_buf`** | 表示被共享的缓冲区对象，带一个文件描述符、一份 attachment 列表和一组 ops |
| **fd（文件描述符）** | 缓冲区在用户空间的"句柄"。fd 可以传给别的进程或别的库，谁拿到 fd，谁就能导入这块缓冲区。内核文档里还说 fd 支持 `poll()`（反映隐式同步的信号状态）和 `DMA_BUF_IOCTL_SYNC`（CPU 访问前后的一致性包围） |
| **attachment** | 一个设备"连接"到缓冲区：importer 调用 `dma_buf_attach()`，exporter 的 `attach()` 回调检查这个设备能不能用 |
| **map / unmap** | importer 调用 `dma_buf_map_attachment()` 得到一份 scatter-gather 表（`sg_table`），里面是该设备可以用来做 DMA 的地址；用完 `dma_buf_unmap_attachment()` |
| **CPU 访问** | `dma_buf_vmap()`、`dma_buf_mmap()`，用 `dma_buf_begin/end_cpu_access()` 包围以保证一致性 |
| **dma-fence / dma-resv** | 同步原语：dma-fence 表示一次异步 DMA 操作的完成；dma-resv 是挂在缓冲区上的一组 fence，用于隐式同步（谁在读、谁在写） |
| **动态导入（dynamic importer）与 `move_notify`** | 动态导入方用 `dma_buf_dynamic_attach()` 附着，并提供回调：当导出方要搬动缓冲区的底层存储时，会通知导入方作废它缓存的映射结果。内核文档："the dynamic importer is expected to invalidate any caches it has of the mapping result." 不愿被搬动的导入方可以用 `dma_buf_pin()` 把缓冲区钉住 |

（以上表中的 API 与引文来自内核文档《Buffer Sharing and Synchronization》，**官方**；该页没有讨论 sysfs/debugfs 接口和内核版本历史。）

### 2.3 一次共享的基本流程

```
导出方驱动                             导入方驱动
──────────                             ──────────
创建缓冲区
dma_buf_export() → 得到 dma_buf、fd
        ── 把 fd 交给用户空间 / 另一个库 ──→
                                       dma_buf_get(fd)
                                       dma_buf_attach() / dma_buf_dynamic_attach()
        ←── attach() 回调：检查这个设备能不能用 ──
                                       dma_buf_map_attachment() → sg_table（DMA 地址）
        ←── map_dma_buf() 回调：为该设备生成映射 ──
                                       设备按这些 DMA 地址读写
                                       dma_buf_unmap_attachment() / dma_buf_detach()
```

### 2.4 它与 PCI P2PDMA 的关系

PCI P2PDMA 是内核里"两个 PCIe 设备之间直接 DMA、不经过 CPU 内存"的支持（`CONFIG_PCI_P2PDMA`）。内核 P2PDMA 文档说明了两种实现方式：一种是给设备内存建立带 `struct page` 的 `ZONE_DEVICE` 页；另一种是在**没有 `struct page`** 的场景下（比如 GPU 显存、BAR 空间）由驱动把 MMIO 包装成 DMA-BUF，"Lifecycle is controlled by DMABUF `move_notify()`"（**官方**）。文档同时说明：PCIe 规范没有定义跨层级域的转发，内核默认会阻止这类路由，另有一份允许列表。所以 P2P 能否生效，还取决于 PCIe 拓扑、IOMMU、ACS 等硬件和平台因素（本文没有在本节点上验证这些对 GPU 到网卡路径的影响）。

[↑ 返回顶部](#top)

<a id="s3"></a>

## 3. 历史与标准化

### 3.1 内核里的历史

- **引入：** 由 Sumit Semwal（Linaro）提交，提交说明是 "dma-buf: Introduce dma buffer sharing mechanism"；"dma-buf" 代码在 Linux 3.3/3.4 期间进入内核（**官方/搜索结果**，具体版本以内核历史为准）。最初的目的是让不同设备共享缓冲区，DRM 子系统基于它做了 **PRIME**（最早为 NVIDIA Optimus 这类多 GPU 笔记本设计的跨设备缓冲区共享）。
- **动态导入与 `move_notify`：** 后来加入，使导出方可以在需要时搬动缓冲区并通知导入方（内核文档有描述；本文没有核实它进入内核的具体版本）。
- **进入 RDMA：** 2020 年 Intel 的工程师向内核提交补丁，让 RDMA 网卡可以直接注册 GPU 等设备的 dma-buf 内存。Phoronix 当时的报道（2020 年 10 月 5 日）写道："Intel selected the DMA-BUF interface for the RDMA P2P focus due to already being supported by GPU drivers and they feeling it is better tailored for this purpose than the likes of Heterogeneous Memory Management, PCI P2P DMA, and alternatives."（**官方/新闻**）；同一位工程师（Jianxin Xiong，Intel）在 OpenFabrics 2020、2021 年会上有专题报告（**搜索结果**，标题为 "RDMA WITH GPU MEMORY VIA DMA-BUF"、"PROGRESS OF UPSTREAM GPU RDMA SUPPORT"）。
- **需要的最低版本：** Intel oneCCL 文档要求 **Linux 内核 ≥ 5.12、rdma-core ≥ 34.0**（**官方**）；NVIDIA 的 GPU Operator 文档同样写 "Linux Kernel 5.12 or higher"（**官方**）。

### 3.2 "产业标准"指什么

需要先说清楚：**DMA-BUF 本身不是 ISO、IEEE、Khronos 或 PCI-SIG 制定的标准，它是 Linux 内核社区的一套 API 和 ABI（用户空间看到的是 fd 和 ioctl）。** 它的"标准"地位来自两方面：内核社区把它作为跨驱动共享缓冲区的**事实标准**，以及多个标准组织和开源项目在它之上定义了自己的接口：

| 层面 | 接口 / 标准 | 制定方 | 说明 |
|---|---|---|---|
| 内核 | `struct dma_buf`、`dma_buf_ops`、`dma_buf_attach/map`、dma-fence、dma-resv | Linux 内核社区 | 本体 |
| 内核（PCIe） | `CONFIG_PCI_P2PDMA` | Linux 内核社区 | 点对点 DMA 的底层支持 |
| 图形 | `EGL_EXT_image_dma_buf_import`、`EGL_EXT_image_dma_buf_import_modifiers` | Khronos | 把 dma-buf 导入成 EGLImage（**官方**） |
| 图形 | `VK_EXT_external_memory_dma_buf`、`VK_EXT_image_drm_format_modifier` | Khronos | Vulkan 里导入/导出 dma-buf（**官方**，该扩展描述为可"import a dma_buf as VkDeviceMemory"并"export VkDeviceMemory as a dma_buf"） |
| 显示协议 | Wayland `linux-dmabuf-v1` | freedesktop.org / Wayland | 把一个或多个 dma-buf fd 变成 `wl_buffer`（**官方**） |
| RDMA | `ibv_reg_dmabuf_mr()`；mlx5 的 `mlx5dv_reg_dmabuf_mr()` | rdma-core / 内核 RDMA 子系统 | 用 dma-buf 的 fd 注册 RDMA 内存区（**官方** man page；本节点库里也有这两个符号，**实测**） |
| 计算 | CUDA 驱动 API `cuMemGetHandleForAddressRange(..., CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD, ...)` | NVIDIA | 把 CUDA 显存导出成 dma-buf fd（**官方**） |
| 计算 | HSA/ROCr `hsa_amd_portable_export_dmabuf()` | AMD | ◐ 来自搜索结果摘要 |
| 通信库 | NCCL `NCCL_DMABUF_ENABLE`（自 NCCL 2.17 起）；libfabric/OFI 的 verbs provider；UCX | NVIDIA、OpenFabrics 等 | NCCL 变量见**官方**文档；libfabric 见 Intel oneCCL 文档 |

参与制定和推动的组织包括：Linux 内核社区（dri-devel、linux-media、linux-rdma 邮件列表）、Khronos Group（EGL、Vulkan）、freedesktop.org（Wayland）、OpenFabrics Alliance（RDMA 与 libfabric）。

[↑ 返回顶部](#top)

<a id="s4"></a>

## 4. 在 GPUDirect RDMA 中的用法

```
应用 / NCCL / UCX
   │ ① cuMemAlloc 分配 GPU 显存
   │ ② cuMemGetHandleForAddressRange(&fd, ptr, size, CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD, 0)
   │       → NVIDIA 驱动把这段显存导出成 dma-buf，返回 fd
   │ ③ ibv_reg_dmabuf_mr(pd, offset, length, iova, fd, access)
   ▼
libibverbs / rdma-core（用户态）
   │ ④ 通过 uverbs 发给内核
   ▼
内核 RDMA 子系统（ib_uverbs）：ib_umem_dmabuf_get() 等
   │ ⑤ dma_buf_get(fd) → dma_buf_attach / dynamic_attach → dma_buf_map_attachment
   ▼
NVIDIA 驱动（exporter）：attach 检查 PCIe 拓扑 → map_dma_buf 生成网卡可用的 DMA 地址
   ▼
mlx5_ib（importer 的设备）：把这些地址写进网卡的地址翻译表 → 得到 MR（lkey/rkey）
   ▼
之后网卡直接对 GPU 显存做 RDMA 读写
```

**API 细节**（`ibv_reg_dmabuf_mr` 的 man page，**官方**）：

```c
struct ibv_mr *ibv_reg_dmabuf_mr(struct ibv_pd *pd, uint64_t offset,
                                 size_t length, uint64_t iova,
                                 int fd, int access);
```

`fd` 标识 dma-buf，`offset` 和 `length` 是 MR 在 dma-buf 内的起点和大小，`iova` 是通过 lkey/rkey 访问时 MR 的虚拟基地址（要求与 `offset` 有相同的页内偏移），`access` 只支持 `IBV_ACCESS_LOCAL_WRITE`、`REMOTE_WRITE`、`REMOTE_READ`、`REMOTE_ATOMIC`、`RELAXED_ORDERING`。该页没有写内核版本要求。

**与普通 `ibv_reg_mr` 的区别：** 普通注册传的是一个虚拟地址，内核要靠"这个地址属于谁"来识别它是不是 GPU 显存，这正是 peermem 用 peer memory 接口回答的问题；dma-buf 注册直接传一个 fd，**归属关系由 fd 本身表达**，网卡驱动不需要知道对方是 NVIDIA、AMD 还是别的厂商。

[↑ 返回顶部](#top)

<a id="s5"></a>

## 5. 与 nvidia_peermem 的对比

| | `nvidia_peermem`（peer memory / PeerDirect） | DMA-BUF |
|---|---|---|
| 接口位置 | MOFED 的 `ib_core` 里私有的 `ib_register_peer_memory_client` | 主线内核的 dma-buf 框架 + RDMA 子系统的 `ib_umem_dmabuf` |
| 是否依赖 MOFED | **依赖**（官方 README："The kernel must have the required support for RDMA peer memory either through additional patches to the kernel or via Mellanox OFED package (MOFED)"，即主线内核本身没有这套接口，**推断**） | 内核 ≥ 5.12 的主线 RDMA 栈即带有接口；MOFED 也提供（本节点的 MOFED 版本里有 `ib_umem_dmabuf_*`，**实测**） |
| 需要的 GPU 驱动 | 开源或闭源内核模块都可以（驱动 README 没限定） | **必须是开源内核模块**（GPU Operator 文档："An Open Kernel module driver is required"） |
| 编译 | 要对着 MOFED 的符号 CRC 单独编译，MOFED 或内核升级后要重建（见 [nvidia_peermem.md 的第 5 节](nvidia_peermem.md#s5)） | 没有额外的内核模块可编译 |
| 失效/回收 | 靠 peer memory client 的回调 | 靠 dma-buf 框架（动态导入可用 `move_notify`） |
| 厂商中立性 | 每家 GPU 要写自己的 peer memory client | 接口统一，GPU 与网卡驱动互不关心对方是谁 |
| NVIDIA 的态度 | GPU Operator 文档称之为 "Legacy nvidia-peermem approach" | GPU Operator 文档把它作为**推荐**方式；安装命令里不需要 `driver.rdma.*` 参数 |
| 通信库 | NCCL 等使用 | NCCL ≥ 2.17 有 `NCCL_DMABUF_ENABLE`（**官方**） |

[↑ 返回顶部](#top)

<a id="s6"></a>

## 6. NVIDIA 的实现细节

以下来自本节点驱动 `590.48.01` 的源码 `kernel-open/nvidia/nv-dmabuf.c`（**源码**）。

**编译条件：** 整个导出实现被 `#if defined(CONFIG_DMA_SHARED_BUFFER)` 包住；源码里**没有出现** `CONFIG_PCI_P2PDMA`、`CONFIG_DMABUF_MOVE_NOTIFY`、`move_notify` 等字样。本节点内核 `CONFIG_DMA_SHARED_BUFFER=y`（**实测**）。

**导出方的操作表**（`nv_dma_buf_ops`）只实现了：`attach`、`map_dma_buf`、`unmap_dma_buf`、`release`、`mmap`，另外为兼容旧内核加了几个空桩（`map`、`unmap`、`map_atomic`、`unmap_atomic`）。没有实现 `pin`/`unpin` 之类动态导出相关的回调。

**`attach` 里的检查：**

| 条件 | 结果 |
|---|---|
| 映射类型 `FORCE_PCIE` 时，`nv_pci_is_valid_topology_for_direct_pci()` 不通过 | 返回 `-ENOTSUPP`，日志 `NVRM: dma-buf attach failed: topology not supported for mapping type FORCE_PCIE` |
| 映射类型为默认（`DEFAULT`）时，`nv_grdma_pci_topology_supported()` 不通过 | 返回 `-ENOTSUPP`，日志 `NVRM: dma-buf attach failed: PCI topology not supported for dma-buf` |
| 导入方是动态导入（`importer_ops != NULL`）、**没有声明 `peer2peer`**、且显存**没有 `struct page`** | 返回 `-ENOTSUPP`，日志 `NVRM: dma-buf attach failed: importer unable to handle MMIO without struct page` |

第三条说明：GPU 显存（x86 上经 BAR 暴露）没有 `struct page`，所以动态导入方必须声明自己能处理这类 P2P MMIO，否则被拒绝。RDMA 子系统的 dma-buf 导入方是否声明了 `peer2peer`，本文没有在本节点核对（**未验证**）。

**映射：** 显存带 `struct page` 且映射类型为默认时用页映射（`nv_dma_buf_map_pages`），否则用 PFN 映射（`nv_dma_buf_map_pfns`）。映射类型有 `DEFAULT` 与 `FORCE_PCIE` 两种；源码注释提到某些一致性平台上请求 `FORCE_PCIE` 时，点对点预期会绕过 IOMMU。

**功能开关：** 创建 dma-buf 时会检查 `nv->dma_buf_supported`，不满足返回 `NV_ERR_NOT_SUPPORTED`。

**用户态入口：** CUDA 驱动 API `cuMemGetHandleForAddressRange(..., CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD, ...)`，调用前应检查设备属性 `CU_DEVICE_ATTRIBUTE_DMA_BUF_SUPPORTED`（**官方**：对 `cuMemAlloc()` / `cuMemAddressReserve()` 得到的设备内存，该属性表示支持 `dma_buf` 导出；另有 `CU_DEVICE_ATTRIBUTE_HOST_ALLOC_DMA_BUF_SUPPORTED` 表示页锁定的主机内存支持导出）。

[↑ 返回顶部](#top)

<a id="s7"></a>

## 7. 各厂家支持情况

"依据"一列：**官方**/**源码**/**实测** 为可靠依据；**◐** 为搜索结果摘要或第三方来源，未逐页核对。

### 7.1 GPU / 加速器（导出方）

| 厂商 | 支持情况 | 依据 |
|---|---|---|
| **NVIDIA** | 开源内核模块（OpenRM）支持把设备内存导出为 dma-buf；CUDA 11.7 或更高；用 `cuMemGetHandleForAddressRange` 导出；GPU Operator 文档推荐 DMA-BUF，把 peermem 称为 legacy。本节点驱动 `590.48.01` 实测可导出（见第 8 节） | **官方**（GPU Operator 文档、CUDA 文档）、**源码**、**实测** |
| **AMD** | ROCm 用 `hsa_amd_portable_export_dmabuf()` 把 GPU 显存导出为 dma-buf；ROCm 7.0.0 增加了 `hsa_amd_portable_export_dmabuf_v2`（带 `HSA_AMD_DMABUF_MAPPING_TYPE_PCIE` 标志）；RCCL 有 `regMrDmaBuf` 做 dma-buf 内存注册；UCX 有 "Enable dmabuf by default with peermem fallback" 的 ROCm 相关改动 | ◐（搜索结果摘要：ROCm 变更日志、RCCL 文档、UCX 的 GitHub PR） |
| **Intel GPU** | Intel oneCCL 文档说明可通过 Linux dmabuf 在 Intel GPU 显存和网卡之间传输数据（标注为 experimental），要求内核 ≥ 5.12、rdma-core ≥ 34.0、Level Zero 开发包，设 `FI_PROVIDER=verbs` 等变量。RDMA dma-buf 的内核补丁最早由 Intel 工程师推动 | **官方**（oneCCL 文档、Phoronix 报道） |
| **Intel Gaudi（Habana）** | 使用 dma-buf 实现与网卡的 peer-direct 内存访问，并通过 libfabric 让 HCCL 使用 | ◐（Intel/Habana 相关文章的搜索结果摘要） |

### 7.2 网卡 / 互联（导入方）

| 厂商 | 支持情况 | 依据 |
|---|---|---|
| **NVIDIA / Mellanox（ConnectX，mlx5）** | 内核：`mlx5_ib_reg_user_mr_dmabuf`；RDMA 核心：`ib_umem_dmabuf_get`、`ib_umem_dmabuf_get_pinned`、`ib_umem_dmabuf_map_pages`（在 `ib_uverbs` 里）；用户态：`ibv_reg_dmabuf_mr`（libibverbs，版本符号 `IBVERBS_1.12`）、`mlx5dv_reg_dmabuf_mr`（libmlx5，符号 `MLX5_1.25`）。本节点（OFED 26.01，libibverbs 2601.0.7）上都存在 | **实测**（`/proc/kallsyms`、`nm -D`）、**官方**（man page） |
| **AWS EFA** | AWS 官方 EFA 页面说明 GPUDirect RDMA 在**选定**的 Nitro v4 及以上实例上可用（如 p5、p5e、p5en、p6-b200、p6-b300 等），但**该页没有提到 dma-buf**；第三方资料称新 AMI 在内核 ≥ 5.12 上用 dma-buf 做 GPUDirect RDMA | **官方**（实例支持范围）；dma-buf 部分为 ◐ |
| **Broadcom（bnxt_re）** | 搜索结果显示 Broadcom 的 RoCE 驱动有 dmabuf 支持相关更新 | ◐ |
| 其他网卡（Cornelis、Chelsio 等） | 本文没有查证 | 未验证 |

### 7.3 通信库与上层软件

| 项目 | 支持情况 | 依据 |
|---|---|---|
| NCCL | `NCCL_DMABUF_ENABLE`，自 NCCL 2.17 起控制是否对 GPU 内存使用 DMABUF；默认值与具体要求，文档摘录里没有给全 | **官方**（变量存在与起始版本）；默认值未核实 |
| libfabric / OFI | oneCCL 经 OFI 的 verbs provider 使用 dmabuf | **官方**（oneCCL 文档） |
| UCX | 有 "dmabuf 优先、peermem 回退" 的相关改动 | ◐ |

### 7.4 图形、显示与多媒体

| 项目 | 支持情况 | 依据 |
|---|---|---|
| Khronos EGL | `EGL_EXT_image_dma_buf_import`、`EGL_EXT_image_dma_buf_import_modifiers` | **官方** |
| Khronos Vulkan | `VK_EXT_external_memory_dma_buf`、`VK_EXT_image_drm_format_modifier` | **官方** |
| Wayland | `linux-dmabuf-v1` 协议；合成器用上面的 Vulkan/EGL 扩展导入客户端提供的 dma-buf | **官方** |
| DRM PRIME | 内核 DRM 子系统用 dma-buf 做跨设备缓冲区共享，是 dma-buf 最早的使用者 | **官方/搜索结果** |

[↑ 返回顶部](#top)

<a id="s8"></a>

## 8. 本集群实测

目标：回答"这个 B300 节点上 DMA-BUF 路径能不能用"。分三层看（**实测**，2026-10-04）。

### 8.1 导出方：GPU 驱动能导出吗？——可以

在驱动容器里（有 `libcuda`、`gcc`）写一个小程序，用 `dlopen` 加载 `libcuda`，分配 2 MiB 显存，调用 `cuMemGetHandleForAddressRange`（类型 `DMA_BUF_FD`）：

```
cuMemGetHandleForAddressRange symbol: present
CUDA driver API version: 13010
cuMemAlloc 2MiB rc=0 ptr=0x7ff087000000
cuMemGetHandleForAddressRange(DMA_BUF_FD) rc=0 fd=73
fd -> /dmabuf:
```

返回码为 0，拿到的 fd 在 `/proc/self/fd` 里是 `/dmabuf:`，确认它是一个真正的 dma-buf。**这说明 `590.48.01` 的开源驱动在本节点上可以把 GPU 显存导出成 dma-buf。**

### 8.2 导入方：RDMA 栈里有接口吗？——有

| 检查 | 结果 |
|---|---|
| 内核符号（`/proc/kallsyms`） | `mlx5_ib_reg_user_mr_dmabuf [mlx5_ib]`、`ib_umem_dmabuf_get`、`ib_umem_dmabuf_get_pinned`、`ib_umem_dmabuf_map_pages [ib_uverbs]` 等共 48 条相关符号 |
| 用户态库 | `libibverbs.so.1`（2601.0.7）里有 `ibv_reg_dmabuf_mr@@IBVERBS_1.12`；`libmlx5.so.1` 里有 `mlx5dv_reg_dmabuf_mr@@MLX5_1.25` |
| 内核模块来源 | `ib_core`、`mlx5_ib` 等都在 `/lib/modules/.../updates/dkms/`，是 MOFED 的构建 |
| 内核配置 | `CONFIG_DMA_SHARED_BUFFER=y`、`CONFIG_UDMABUF=y`、`CONFIG_DMABUF_HEAPS=y`；`CONFIG_PCI_P2PDMA` **未设置**；`CONFIG_DMABUF_MOVE_NOTIFY` **未设置**；`CONFIG_DMABUF_SYSFS_STATS`、`CONFIG_DMABUF_DEBUG` 未设置 |

### 8.3 还没有验证的

- **端到端：** 没有真的对 GPU 显存调用 `ibv_reg_dmabuf_mr`，也没有跑过启用 `NCCL_DMABUF_ENABLE` 的多节点 NCCL。导出成功、接口存在，**不等于**整条路径能通。
- **内核配置缺项是否有影响：** 官方页面没有把 `CONFIG_PCI_P2PDMA`、`CONFIG_DMABUF_MOVE_NOTIFY` 列为前提；NVIDIA 导出方源码里也没有引用它们（见第 6 节）；但导入方（RDMA 子系统）一侧是否依赖，本文没有核实。只有端到端测试才能回答。
- **PCIe 拓扑：** 导出方 `attach` 会检查拓扑；GPU 与网卡之间（`PXB`）能否通过检查，要靠端到端测试确认。
- **单节点：** 集群只有一个 GPU 节点，没有做跨节点验证。

**对我们自建镜像的含义**（见 [advance.md 的 6.1](advance.md#ch6)）：我们的 `nvidia-driver` 脚本把 peermem 当成必需项，加载失败即让 Pod 崩溃，并且要求宿主机 MOFED 存在。如果改用 DMA-BUF 路径，不仅 helm 参数要调整，脚本里 `load_peermem` 和 MOFED 重建的逻辑也要改，这是后续工作，本文没有做。

[↑ 返回顶部](#top)

<a id="s9"></a>

## 9. 如何查看与验证

### 9.1 内核与系统

| 目的 | 命令 | 本节点输出 / 解读 |
|---|---|---|
| 内核是否支持 dma-buf | `grep -E 'CONFIG_DMA_SHARED_BUFFER\|CONFIG_PCI_P2PDMA\|CONFIG_DMABUF' /boot/config-$(uname -r)` | `CONFIG_DMA_SHARED_BUFFER=y`；`CONFIG_PCI_P2PDMA` 未设置（见 8.2） |
| 系统里当前有哪些 dma-buf | `cat /sys/kernel/debug/dma_buf/bufinfo`（需要 debugfs，root） | 平时是 `Total 0 objects`；持有一块 NVIDIA 导出的 2 MiB 缓冲区时见下面的例子 |
| 进程持有的 dma-buf fd | `ls -l /proc/<pid>/fd \| grep dmabuf`；`cat /proc/<pid>/fdinfo/<fd>` | fd 显示为 `/dmabuf:`；fdinfo 里有 `size`、`count`、`exp_name` |
| sysfs 统计 | `/sys/kernel/dmabuf/buffers`（需要 `CONFIG_DMABUF_SYSFS_STATS`） | 本节点未开启，目录不存在 |

**实测例子：** 一个进程导出 2 MiB 显存并持有 fd 期间：

```bash
# 进程内读 fdinfo
$ cat /proc/self/fdinfo/73
flags:  02000002
ino:    3
size:   2097152
count:  1
exp_name:       nv_dmabuf          # 导出方的名字：NVIDIA 驱动

# 宿主机上看 debugfs
root@b300x8-pool-3o8fhq:~# cat /sys/kernel/debug/dma_buf/bufinfo
size      flags    mode     count    exp_name   ino      name
02097152  00000002 00080007 00000001 nv_dmabuf  00000003 <none>
        Attached Devices:
Total 0 devices attached
Total 1 objects, 2097152 bytes
```

`exp_name` 是 `nv_dmabuf`，说明这块 dma-buf 由 NVIDIA 驱动导出；`Total 0 devices attached` 说明还没有任何导入方（网卡）附着。

### 9.2 GPU 驱动与 CUDA

| 目的 | 方法 | 说明 |
|---|---|---|
| 驱动是不是开源内核模块 | `cat /proc/driver/nvidia/version` | 本节点：`NVIDIA UNIX Open Kernel Module for x86_64  590.48.01` |
| 能不能导出 | 查设备属性 `CU_DEVICE_ATTRIBUTE_DMA_BUF_SUPPORTED`，或像 8.1 那样直接调用 `cuMemGetHandleForAddressRange` | 本节点实测导出成功；程序要用 `dlopen`/CUDA 头文件自己写，驱动镜像里有 `libcuda` 和 `gcc` |
| 导出失败的原因 | `dmesg \| grep 'NVRM: dma-buf'` | 见第 10 节 |

### 9.3 RDMA 栈

| 目的 | 命令 | 本节点输出 / 解读 |
|---|---|---|
| 内核是否有 dma-buf MR 支持 | `grep -E 'ib_umem_dmabuf\|reg_user_mr_dmabuf' /proc/kallsyms` | 有（见 8.2） |
| 用户态库是否有 API | `nm -D /usr/lib/x86_64-linux-gnu/libibverbs.so.1 \| grep dmabuf` | `ibv_reg_dmabuf_mr`、`ibv_cmd_reg_dmabuf_mr` |
| mlx5 provider | `nm -D /usr/lib/x86_64-linux-gnu/libmlx5.so.1 \| grep dmabuf` | `mlx5dv_reg_dmabuf_mr` |

### 9.4 端到端（本集群**未执行**）

| 方法 | 思路 |
|---|---|
| 小程序 | 用 CUDA 分配显存 → `cuMemGetHandleForAddressRange` 取 fd → `ibv_reg_dmabuf_mr` 注册；成功则说明导入方也认；失败看 `dmesg` 里的 `NVRM: dma-buf attach failed` |
| NCCL | 设置 `NCCL_DMABUF_ENABLE=1` 与 `NCCL_DEBUG=INFO` 跑多节点 all-reduce，看日志里是否使用 dma-buf，并对比带宽（日志措辞以实际版本为准） |
| 对比 | 同一测试分别用 dma-buf 与 peermem 两种路径，比较带宽和稳定性 |

[↑ 返回顶部](#top)

<a id="s10"></a>

## 10. 排障

| 现象 | 可能原因 | 依据 / 处理 |
|---|---|---|
| `cuMemGetHandleForAddressRange` 返回错误 | 驱动不是开源内核模块；GPU/平台不支持；CUDA 版本过低（需要 ≥ 11.7）；分配方式不被支持（官方：属性只覆盖 `cuMemAlloc` / `cuMemAddressReserve` 的内存） | 先查 `CU_DEVICE_ATTRIBUTE_DMA_BUF_SUPPORTED` |
| `dmesg` 里有 `NVRM: dma-buf attach failed: PCI topology not supported for dma-buf` | GPU 与导入设备（网卡）的 PCIe 拓扑不被导出方允许 | **源码**；看 `nvidia-smi topo -m`，同一 PCIe 交换机下（`PIX`/`PXB`）最容易通过；跨 NUMA（`SYS`）最差 |
| `NVRM: dma-buf attach failed: importer unable to handle MMIO without struct page` | 导入方是动态导入但没有声明 `peer2peer`，而 GPU 显存没有 `struct page` | **源码**；导入方的实现问题，换导入驱动或升级 |
| `NVRM: dma-buf attach failed: topology not supported for mapping type FORCE_PCIE` | 请求了 `FORCE_PCIE` 映射，但拓扑不满足 | **源码** |
| `ibv_reg_dmabuf_mr` 不存在或返回错误 | rdma-core 太旧（需 ≥ 34.0）；内核太旧（需 ≥ 5.12）；网卡驱动不支持 dma-buf MR | 见 7.2、9.3 |
| 内核没有 `CONFIG_DMA_SHARED_BUFFER` | 导出实现被整体编译掉 | **源码** |
| 多节点带宽低且没有报错 | 没走 dma-buf 也没走 peermem，数据在经系统内存 | 先按 9 节确认两侧的支持，再做端到端测试 |
| 同时可用 dma-buf 与 peermem 时用哪个 | NCCL 等库的选择逻辑，本文没有核实 | 未验证；用 `NCCL_DEBUG=INFO` 看实际选择 |

[↑ 返回顶部](#top)

<a id="s11"></a>

## 11. 小结与来源

**小结：**

- DMA-BUF 是 Linux 内核的**通用缓冲区共享框架**，是事实上的跨驱动标准；Khronos（EGL、Vulkan）、Wayland、rdma-core、CUDA、ROCm、NCCL、libfabric 都在它之上定义了接口。
- 在 GPUDirect RDMA 里，它是比 `nvidia_peermem` **更新、更通用**的路径，NVIDIA 的 GPU Operator 文档已把它列为推荐方式，要求开源内核模块驱动、CUDA ≥ 11.7、内核 ≥ 5.12。
- 本集群 B300 节点上：GPU 驱动**可以导出** dma-buf（实测，导出名 `nv_dmabuf`）；MOFED 的 RDMA 栈**具备导入接口**（实测）；但端到端注册和 NCCL 都**没有验证**，内核配置里 `CONFIG_PCI_P2PDMA`、`CONFIG_DMABUF_MOVE_NOTIFY` 未设置是否有影响也**未验证**。

**来源：**

- [Linux 内核文档：Buffer Sharing and Synchronization（dma-buf）](https://docs.kernel.org/driver-api/dma-buf.html)
- [Linux 内核文档：PCI Peer-to-Peer DMA Support](https://docs.kernel.org/driver-api/pci/p2pdma.html)
- [Linux 内核文档：Exchanging pixel buffers](https://docs.kernel.org/userspace-api/dma-buf-alloc-exchange.html)
- [ibv_reg_mr(3) / ibv_reg_dmabuf_mr 的 man page](https://man7.org/linux/man-pages/man3/ibv_reg_mr.3.html)
- [GPU Operator 文档：GPUDirect RDMA 与 GPUDirect Storage](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-rdma.html)
- [NVIDIA：GPUDirect RDMA 文档](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html)
- [CUDA 驱动 API：Memory Management](https://docs.nvidia.com/cuda/cuda-driver-api/cuda_driver_api/group__CUDA__MEM.html)
- [NCCL 环境变量文档](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html)
- [Intel oneCCL：Enabling OFI/verbs/dmabuf Support](https://www.intel.com/content/www/us/en/docs/oneccl/developer-guide-reference/2021-9/enabling-ofi-verbs-dmabuf-support.html)
- [Phoronix：Intel Continues Bringing Up DMA-BUF Support For RDMA](https://www.phoronix.com/news/Intel-DMA-BUF-RDMA-v3)
- [OpenFabrics 2020：RDMA WITH GPU MEMORY VIA DMA-BUF（Jianxin Xiong，Intel）](https://www.openfabrics.org/wp-content/uploads/2020-workshop-presentations/303.-OFI-GPU-DMA-BUF-OFA2020v2.pdf)
- [OpenFabrics 2021：PROGRESS OF UPSTREAM GPU RDMA SUPPORT（Jianxin Xiong，Intel）](https://www.openfabrics.org/wp-content/uploads/2021-workshop-presentations/303_Xiong_DMA-BUF.pdf)
- [AWS：Elastic Fabric Adapter](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html)
- [Khronos：VK_EXT_external_memory_dma_buf](https://docs.vulkan.org/refpages/latest/refpages/source/VK_EXT_external_memory_dma_buf.html)
- [Wayland 文档：Architecture](https://wayland.freedesktop.org/docs/book/Architecture.html)
- 驱动镜像内的源码：`/usr/src/nvidia-590.48.01/kernel-open/nvidia/nv-dmabuf.c`
- ◐ 搜索结果摘要（AMD ROCm 变更日志与 RCCL 文档、UCX 的 GitHub PR、Habana/Gaudi 与 Broadcom 相关页面）：未逐页核对，仅供参考
