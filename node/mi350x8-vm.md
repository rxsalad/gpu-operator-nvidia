# MI350X×8 虚拟机使用指南

> **适用对象**:只能登录 Guest VM(SSH / 云控制台,无宿主机权限)的用户。
> **内容**:你实际拿到的硬件、每种资源以什么方式交付给虚拟机、预装软件与版本须知、常见误区。
> **读法**:§1 规格一览(1 分钟)→ §2 开机前自检(1 分钟)→ §3 按资源使用(按需读)→ §4 软件版本 → §5 速查。
> 文中数据基于同模板机型实测;软件栈随镜像代际演进,**一切以你机器上命令的输出为准**。标注 ⚠️ 的条目是推断,不影响功能使用。

## 目录

1. [你拿到了什么](#1-你拿到了什么)
2. [开机前自检](#2-开机前自检)
3. [每种资源怎么用](#3-每种资源怎么用)
4. [预装软件与版本须知](#4-预装软件与版本须知)
5. [速查:设备判别与常见误区](#5-速查设备判别与常见误区)

---

## 1. 你拿到了什么

你拿到的 MI350X×8 虚拟机基于 KVM 运行,但核心资源——**8 张 GPU 和全部 400G RDMA 网卡——是真实硬件(直通)交付**,性能接近裸机;弹性资源——磁盘、管理网卡——是标准半虚拟化设备(virtio)。设计原则一句话:**数据面(GPU、RDMA)用直通拿性能,管理面(磁盘、管理网卡)用 virtio 拿弹性,两者物理分离。**

| 资源 | guest 里你看到 | 交付方式 | 对你意味着 |
|---|---|---|---|
| CPU | 192 vCPU,2 个 NUMA 节点 | 硬件虚拟化 | 按 GPU 的 NUMA 摆放线程(3.1) |
| 内存 | ~1.9 TiB 可用(配给 2 TiB) | 硬件虚拟化 | 无需配置 |
| GPU ×8 | 真实 MI350X 卡(型号报 MI350X VF),每卡 308.9 GB HBM | **SR-IOV VF 直通** | 近裸机;整卡算力与 HBM 独享(3.2) |
| GPU 互联 | 任意两卡 xGMI 全互联 | xGMI(不是 PCIe 设备) | 无额外管理服务需要维护(3.3) |
| RDMA 网卡 ×8 | 8 个 400 Gb/s RDMA 设备(每 GPU 1 个) | **SR-IOV VF 直通** | ROCm peer-direct 可用;端口用前需配置(3.4) |
| 硬盘 ×3 | 2T 系统盘 / config 盘 / 40T scratch | **virtio-blk** | 40T 默认未挂载、无冗余(3.5) |
| 管理网卡 ×2 | eth0(公网)/ eth1(内网) | **virtio(vhost)** | SSH/管理面用,与数据面分离(3.6) |
| 控制台 | 虚拟显卡可用,有显示画面 | 模拟平台 | 云控制台 / 串口均可(3.6) |
| IOMMU | 看不到(设备节点为空) | 宿主完成保护 | 无需配置(3.7) |

---

## 2. 开机前自检

开始工作前先跑一遍,确认机器健康(均为 root 命令,约 30 秒):

| 项 | 命令 | 健康标准 |
|---|---|---|
| 8 卡与驱动 | `rocm-smi` | 8× MI350X VF,顶部无报错 |
| GPU 互联 | `amd-smi xgmi --link-status` | 8×8 链路全部 Up |
| RDMA 设备 | `ibv_devices` | 8 个设备可见(与 8 个 DSC VF 一一对应) |
| rail 网口 | `ip -br link \| grep -E '^eth[2-9]'` | 8 个可见;未配置前为 DOWN 属正常,配置后应 UP |
| 数据盘 | `lsblk` | 有 vdc;需要使用时 vdc1 已挂载 |

任一项不达标,先不要开始工作——保留对应命令输出,用于排障。

---

## 3. 每种资源怎么用

本机设备有三种交付方式,下面每个资源都是三者之一:

- **直通**:宿主把真实物理硬件交给 VM,你装原厂驱动直接用;性能接近裸机,宿主不再使用该设备,VM 不能热迁移。
- **SR-IOV VF 直通**:设备固件从一块物理卡切出多个"子功能"(VF),每个 VF 都是真实硬件(独立队列、BAR、IOMMU 隔离),性能接近整卡;母卡(PF)留在宿主管理。本机的 GPU 与 RDMA 网卡都是这种交付方式。
- **virtio 半虚拟化**:标准化的"软件设备",guest 驱动与宿主软件后端协作;跨 VM 边界的是命令,数据零拷贝;这类盘/网卡可迁移、可快照、可改容量。

各节带**宿主侧视角(供参考)**段落,为同模板宿主机的实测——无需验证,了解机制即可。

### 3.1 CPU 与内存

**结论:192 vCPU、2 个 NUMA 节点、~1.9 TiB 可用内存;唯一的要点是 NUMA 亲和。**

- 拓扑 2×96(guest 不暴露 SMT)。CPU 与 GPU 的 NUMA 对应固定:**GPU0~3 ↔ node0(CPU 0~95),GPU4~7 ↔ node1(CPU 96~191)**。
- **要做**:用 `numactl` 把训练进程绑到所用 GPU 所在的 NUMA 节点;跨 NUMA 访问内存和 PCIe 设备都会明显变慢。
- 宿主侧视角(供参考):宿主是双路 EPYC 9575F 服务器,共 **128 物理核 / 256 逻辑线程、3.0 TiB 内存**,其中大部分分配给本 VM——**192 个 vCPU**(节点级亲和:vCPU 0~95 可运行在 node0 的全部 128 个逻辑线程上,vCPU 96~191 在 node1,不是逐核一对一绑定)和 **2 TiB 内存**(宿主预先以 1G 大页预留、按两个 NUMA 节点严格绑定,避免按需缺页开销);剩下的约 1.0 TiB 内存供宿主 OS 与管理服务使用。

### 3.2 GPU(SR-IOV VF 直通)

**结论:8 张 MI350X(每卡 308.9 GB HBM,合计 2471 GB),性能接近裸机;guest 里拿到的是每张卡的 SR-IOV VF——完整算力与完整 HBM,由本 VM 独享。**

- 确认是真卡:`lspci` 报 `1002:75b0`(VF 设备 ID,PF 为 `1002:75a0`),`rocm-smi` 报真实卡型号 **AMD Instinct MI350X VF**、HBM 308.9 GB;512 GB BAR 直映 HBM。驱动、功耗、固件状态都由 guest 里的 amdgpu 驱动管理。
- "VF"≠ vGPU / 软件模拟:它是真实硬件的 SR-IOV 切分,有独立 DMA 队列、BAR 与 IOMMU 隔离。宿主当前每卡只切 1 个 VF,整机 8 卡交给本 VM,该 VF 得到全卡 HBM;卡硬件最多支持 8 个 VF,平台未以切分形态售卖(⚠️ 按宿主数据推断)。
- VF 直通**保留了 xGMI 全互联**(任意两卡全连接,8×8 全部 Up)——这是训练实例的核心价值。
- AMD 的卡内切分(算力/HBM 分区,类似 NVIDIA MIG)是宿主侧控制面能力,guest 内不可操作;当前形态是"一卡一 VF、独享整卡"。
- 宿主侧视角(供参考):8 张卡的 PF 在宿主上绑到 `gim` 驱动(AMD GPU IOV 模块),由它创建 VF,再把 VF 逐个绑 `vfio-pci` 交给 VM;宿主完全不装 amdgpu/ROCm(无 /dev/kfd,GPU 算力全部在你这里)。PF 留宿主,保留 VF 生命周期、整卡复位、算力/HBM 分区等控制面。
- **注意事项**:
  1. guest 报的 32 GT/s ×16 只是该卡所挂链路段的上报值(含模拟平台的配置值),**不是端到端链路健康证据**(降速/降宽只有宿主侧可见);
  2. 型号字符串里的 "VF" 不影响使用:算力、HBM、互联都是真卡规模(5.2 第 3 条)。

### 3.3 xGMI(GPU 互联)

**结论:xGMI 是 GPU 之间的"交叉开关",不是 PCIe 设备——`lspci` 里永远看不到它,属正常。与 NVIDIA B300 模板(需要 Fabric Manager 服务)不同,xGMI 由硬件/固件原生建立,amdgpu 驱动与 RCCL 直接使用——**没有独立的管理服务,你不需要额外保活任何守护进程**。**

| 检查项 | 命令 | 健康标准 |
|---|---|---|
| 互联全 mesh | `amd-smi xgmi --link-status` | 8×8 链路全 Up |
| 卡状态 | `rocm-smi` | 8 卡在线,温度/功耗正常 |

- 宿主侧视角(供参考):xGMI 链路状态在宿主上由 `gim` 模块管理,可用 `amd-smi xgmi` 查看(无独立软件包);宿主没有 GPU 用户态栈,本 8 卡虚拟机运行时,算力与互联全部在你这里。
- 互联能力内建于 amdgpu 驱动与 ROCm 栈,与驱动版本配套,**不要单独替换其中一方**(4)。

### 3.4 RDMA rail 网(VF 直通)

**结论:8 个 Pensando DSC VF(每 GPU 1 个),400 Gb/s RoCE,ROCm peer-direct(GPUDirect RDMA 的对应能力)可用。与 B300 模板不同:**8 个口出厂为 DOWN、不预配业务配置,使用之前需要按平台 rail 方式配置**。**

- `ibv_devices` 共 8 个 RDMA 设备,与 8 个 DSC VF 一一对应。
- 每个 DSC VF 与同簇 GPU 配对:guest 里每张 GPU 与自己的 400GbE 口挂在同一台模拟交换机下,复刻物理接线。
- Peer-direct(网卡 DMA 直读 HBM,不经过 CPU 内存)由 amdgpu + ionic 栈原生支持,无需 nvidia_peermem 之类的额外模块;端口配置并 UP 之后,RCCL 跨机开箱即用。
- 验证:`ip -br link`(UP)、`ibv_devinfo`(状态/速率)、perftest(`ib_write_bw`)跨节点对测。
- 宿主侧视角(供参考):每簇的 DSC 是 400GbE 智能网卡(Pensando Pollara);PF(`1dd8:1002`)留宿主由 `ionic` 驱动管理(宿主 eth4~eth11,用于节点接入与 VF 管理),固件每卡创建 1 个 VF(数量由固件决定),8 个 VF 逐个直通。网卡固件版本在 guest 里 `ethtool -i` 可查。

### 3.5 硬盘(virtio-blk 半虚拟化)

**结论:3 块 virtio-blk 盘——2T 系统盘(已挂载)、config 盘(开机初始化)、40T scratch 数据盘(默认未挂载、无冗余);存储 IO 经 CPU 内存中转,没有 GPU 直通零拷贝路径。**

| 盘 | 容量 | 用途 | 你要做的 |
|---|---|---|---|
| vda | 2T | 系统盘(ext4 `/`) | 已挂载,无 |
| vdb | ~0.5 MB | cloud-init 配置盘 | 开机初始化用,无 |
| vdc | 40T | scratch 数据盘(vdc1,ext4) | **用前先 mount**;重要数据不要只放这里 |

- 盘为什么不做 NVMe 直通:迁移、快照、容量弹性、多租户计量都要求盘后端受平台控制;192 队列的 virtio-blk 并发度高,毫秒级存储下开销占比小。
- 宿主侧视角(供参考):宿主共 8 块 NVMe SSD(每块 7.68 TB)——2 块组成 RAID1,承载宿主 OS 和本 VM 的 2T 系统盘(有冗余);6 块组成 RAID0(41.9 TB),承载 40T scratch(无冗余、无热备)。QEMU 的 virtio-blk 以阵列上切出的卷为后端,guest 只看到标准块设备,看不出底下是哪种 RAID。
- 所以**系统盘有冗余,40T scratch 没有**:scratch 定位是实例临时盘,**重要数据要另做备份**。
- 存储 IO 路径是"存储 → CPU 内存 → HBM"(virtio 盘无 GPU 可直接寻址的路径)——**规划 checkpoint / 数据集 IO 时,按"经 CPU 内存中转"设计预期**。

### 3.6 管理网卡与控制台

**结论:eth0(公网)/ eth1(内网)是 virtio(vhost)网卡,承载 SSH、云元数据等控制面流量,与 400G rail 数据面物理分离;虚拟显卡(virtio-gpu)可用,有控制台画面。**

- 排障可以直接使用云控制台画面;串口同样可用。
- 宿主侧视角(供参考):eth0/eth1 背后没有真实物理网口,是 QEMU vhost 后端(每口 96 队列)接入宿主的虚拟网络;400G rail 与管理网是完全分开的两条路径。

### 3.7 虚拟化边界:IOMMU

**结论:guest 里没有 IOMMU 设备节点——按设计如此,不是缺配置。直通设备的 DMA 隔离由宿主机 IOMMU 完成:每个设备只能碰到分给本 VM 的内存,guest 是受益方。**

- 宿主侧视角(供参考):宿主启用 AMD IOMMU,16 个直通设备(8 个 GPU VF + 8 个 DSC VF)各自处于独立 IOMMU 组(宿主实测共 264 组;GPU 的 PF/VF 各自独占一组);hypervisor 为本 VM 建立 I/O 页表——设备 DMA 只能落到本 VM 的内存,越界立即拦截。
- guest 内无需(也无法)做任何 IOMMU 配置。
- 两个推论:不能做嵌套直通(把设备再透传一层);依赖 guest 内完整地址翻译能力的特性(GPU 直通存储路径等)相应受限。

---

## 4. 预装软件与版本须知

**结论:这是一个训练就绪(ready-to-train)栈——GPU 驱动、ROCm 工具链、RDMA 栈全部预装;你的工作是验证,不是安装。**

| 层 | 预装内容 | 你需要知道的 |
|---|---|---|
| OS / 内核 | Ubuntu 24.04 LTS(本机实测 24.04.5);kernel linux-generic 系列;DKMS | 内核用 linux-generic 系列(RDMA 栈依赖的 `macsec` 模块只在该系列里)。**运行中 `apt upgrade` 若带新内核,会触发 DKMS 重编译(ofed → ionic / amdgpu,顺序已预置),SSH 可能中断数分钟——在 tmux/nohup 里执行** |
| GPU 驱动 | amdgpu 内核驱动(DKMS)+ ROCm 用户态,amdgpu-install(31.40 系列)一体安装 | amdgpu 驱动与 ROCm 运行时版本配套,**升级要以 amdgpu-install 整体操作,不要手工替换单个包**。版本随镜像代际演进(本机实测 6.19.14)——**以你的 `cat /sys/module/amdgpu/version` 为准** |
| GPU 系统 | ROCm 7.14(运行时、rocBLAS/RCCL 等库、amd-smi / rocm-smi) | 框架自带的 ROCm/HIP 运行时不能超过驱动支持;互联(xGMI)由驱动 + RCCL 原生管理,无 fabricmanager 对应物(3.3) |
| 网络 / RDMA | DOCA 2.9.3(`doca-roce`,RoCE 基座):libibverbs/librdmacm + perftest;ionic 驱动(DKMS)+ libionic1(Pensando DSC) | ionic 与 amdgpu 均为 DKMS,内核更新时自动重编译。DOCA 固定 2.9.3(3.x 有兼容性问题,⚠️ 脚本作者口径)。**DSC 口的业务配置不预配,用前按 3.4 配置** |
| 存储 | ext4 | 40T scratch 默认未挂载(3.5) |
| 可观测 | amd-smi / rocm-smi | GPU 监控与诊断用这两个工具(加 `dmesg`);没有预装独立的指标导出服务,对外监控需基于其输出自建 |
| 容器运行时 | 未预装 | 需要时自行安装(如 Docker);GPU 容器要把 `/dev/kfd` 与 `/dev/dri` 设备挂进容器 |

**版本三数字对照**(排查"ROCm / 驱动版本不匹配"类报错先看这个):

| 数字 | 命令 | 含义 |
|---|---|---|
| amdgpu 内核驱动(如 6.19.14) | `cat /sys/module/amdgpu/version` | 驱动本身(内核模块,DKMS 随内核编译) |
| ROCm 运行时(如 7.14) | `rocm-smi` 头部 / `rocminfo` | 用户态工具链;框架自带的 ROCm 运行时须与其配套 |
| ionic 驱动(如 25.12.15.001) | `modinfo ionic \| grep version` | DSC 网卡内核模块,同样 DKMS 随内核编译 |

---

## 5. 速查:设备判别与常见误区

### 5.1 设备是真硬件还是软件?

一句话:**设备的"对面"是一段软件(QEMU 后端),还是一块硅片(真卡)?** 最硬的证据是固件可读性。

| 判据 | virtio | 直通 |
|---|---|---|
| vendor:device | `1af4:*` | `1002`(AMD GPU)/ `1dd8`(AMD Pensando) |
| lspci 型号 | "Red Hat, Inc. Virtio 1.0 ..." | AMD/ATI / Pensando 真实型号 |
| 链路速率 | 2.5 GT/s ×1(合成) | 上报值(不是端到端证据) |
| 固件 | 不可见 | 卡型号、HBM 容量、网卡固件可读(rocm-smi / ethtool) |
| 驱动 | virtio_blk / virtio_net | amdgpu / ionic |
| 盘侧线索 | `lsblk` MODEL 空、ROTA=1 | 真实型号、ROTA=0 |

### 5.2 常见误区

| # | 如果你以为 | 实际上 |
|---|---|---|
| 1 | guest 没有 IOMMU = 没有 DMA 保护 | 保护由宿主 IOMMU 完成,guest 是受益方(3.7) |
| 2 | lspci 找不到 GPU 互联 = 没有互联 | xGMI 不是 PCIe 设备;用 `amd-smi xgmi` 看(3.3) |
| 3 | 型号带 "VF"(MI350X VF)= vGPU / 软件模拟 | 真实硬件的 SR-IOV 切分,算力与 HBM 是真卡规模(3.2) |
| 4 | 查不到 `sriov_*` = 卡不支持 SR-IOV | VF 本身不暴露该属性,PF 能力也可能不透出,不能反推(3.2) |
| 5 | guest 里 32 GT/s ×16 = 链路健康 | 只是该段上报值(含模拟平台配置值);降速/降宽只有宿主侧可见(3.2) |
| 6 | eth2~eth9 DOWN = 网卡坏了 | 是未做业务配置;配置后应 UP(3.4) |
| 7 | 8 个 DSC 口是普通业务网卡 | 它们是 GPU 数据面(与 8 卡一一对应);业务流量走 eth0/eth1(3.4) |
| 8 | 40T scratch 是冗余盘 | 宿主侧 RAID0 无冗余;重要数据必须另做备份(3.5) |
| 9 | `lsblk` ROTA=1 / MODEL 空 = 机械盘 | 那是虚拟盘的第一个线索(3.5) |
| 10 | xGMI 要像 NVSwitch 那样有 Fabric Manager 服务 | AMD 互联无独立管理服务,amdgpu + RCCL 原生支持(3.3) |
| 11 | 这台 VM 可以热迁移 | 16 个直通设备的实例,平台不按迁移场景提供(⚠️ 推断) |

---
