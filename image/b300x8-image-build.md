# B300×8 Ubuntu 24.04 镜像制作指南

> 目标：在只有 Ubuntu 24.04、没有任何 NVIDIA 软件的 B300×8 Droplet 上，装好 RDMA 网卡驱动（DOCA/MOFED）、GPU 驱动、Fabric Manager、CUDA Toolkit 13.1、Docker + GPU 容器支持、DCGM 4.x、dcgm-exporter（容器），并逐步验证。
> 实测机器：`rx-image-builder`（201.79.38.165），Ubuntu 24.04.5，内核 6.8.0-142 → 6.8.0-146，2026-10-03 按本文逐步执行并验证。
> 版本选择：驱动固定在 580 系列（实测 580.178.04），CUDA Toolkit 13.1，DOCA 固定 2.9.3（3.x 及以上有已知兼容性问题），DCGM `datacenter-gpu-manager-4-cuda13`（实测 4.7.0），dcgm-exporter 用固定版本容器镜像监听 `:9400`。这是多 GPU / 多节点（带 NVSwitch 和 RoCE 网卡）机器的完整安装路径。
> 全文以 root 执行，命令可直接复制。

<a id="toc"></a>

## 目录

- [0. 安装前检查](#s0)
- [1. 换 `linux-generic` 内核 + 安装 DOCA（RDMA 驱动）](#s1)
- [2. 重启](#s2)
- [3. 添加 NVIDIA CUDA 仓库](#s3)
- [4. 安装 Docker](#s4)
- [5. 安装 GPU 驱动、CUDA Toolkit、容器工具包](#s5)
- [6. 安装 Fabric Manager、NVLink、IB 诊断工具，设置开机加载模块](#s6)
- [7. 安装 DCGM](#s7)
- [8. 系统调优](#s8)
- [9. 配置 Docker 的 GPU 运行时](#s9)
- [10. 重启并整体验证](#s10)
- [11. 运行 DCGM Exporter（容器）](#s11)
- [12. 版本清单、顺序依赖与注意事项](#s12)
- [13. 常见故障排查](#s13)

---

<a id="s0"></a>

## 0. 安装前检查

[↑ 返回目录](#toc)

```bash
cat /etc/os-release | head -4      # 必须是 Ubuntu 24.04
uname -r
lspci -nn | grep -Ei 'nvidia|mellanox'
dpkg -l | grep -Ei 'nvidia|cuda|doca|ofed|docker|dcgm' | wc -l
curl -sI -m5 https://developer.download.nvidia.com | head -1
curl -sI -m5 https://linux.mellanox.com | head -1
```

预期（实测）：

- 系统是 `Ubuntu 24.04.5 LTS`；`lspci` 里有 8 个 `NVIDIA Corporation Device [10de:3182]`（B300，3D controller）。
- 网卡有 16 个 `ConnectX Family mlx5Gen Virtual Function [15b3:101e]`（RoCE VF，每 GPU 2 个），和 4 个 `MT2910 Family [ConnectX-7] [15b3:1021]`（NVSwitch 管理通道，见下）。
- 已装的 nvidia/cuda/doca/docker/dcgm 包数为 `0`，只有内核自带的 `mlx5_core` 已加载（`lsmod | grep mlx`）。
- 两个下载站点都能访问（NVIDIA 站点根路径返回 404 是正常的，说明网络通）。

> **GPU 是整卡透传（PF），16 个 RoCE 网口是网卡 VF，4 个 ConnectX-7 是 NVSwitch 管理通道**：
> - 8 个 `[10de:3182]` 是 B300 物理设备 ID（PF 的 function 0），GPU 以整卡透传；
> - 16 个 `mlx5Gen Virtual Function` 是 Mellanox 网卡的 SR-IOV 虚拟功能（网卡支持 SR-IOV）；
> - 4 个 `[15b3:1021]` 是基板上 CX7 桥接设备的 4 个 PF（VPD 标 `SMDL=SW_MNG`），是 Fabric Manager / NVLSM 配置 NVSwitch 的控制通道，**不是业务网卡**：Droplet 里各呈现为一个原生 IB 设备（`port 1` Active/LinkUp），但没有 `ethN`、没有 IP、不承载业务流量。NVSwitch 本身在 B300 上不是 PCIe 设备，`lspci` 看不到它属正常。

---

<a id="s1"></a>

## 1. 换 `linux-generic` 内核 + 安装 DOCA（RDMA 驱动）

[↑ 返回目录](#toc)

**说明**

- DOCA 2.9.3 的 `doca-roce` 是元包，会拉入完整 MOFED 栈：`mlnx-ofed-kernel`（DKMS）、`rdma-core`、`ibverbs` 等。
- 固定 2.9.3，因为 DOCA 3.x 及以上与这套驱动栈有已知的兼容性问题，所以不要自行升级到 3.x。
- 默认内核是 `linux-virtual`（面向虚拟机的精简 flavor，只带 `linux-modules-*`，不带 `linux-modules-extra-*`）。MOFED 的 `mlx5_ib` 运行时引用 `macsec` 内核模块（`modinfo` 的 depends 里没有，`lsmod` 里可见 `macsec ... 1 mlx5_ib`），而 `macsec` 只编在 modules-extra 里；所以先装 `linux-generic`（它依赖 modules-extra），否则 `mlx5_ib` 加载不了、RDMA 不可用。
- 包名后的 `-` 是 apt 语法，表示在同一事务里移除该包；`linux-virtual-`、`linux-headers-virtual-`、`linux-image-virtual-` 三个包把 virtual flavor 的元包（及不再被需要的内核/头文件）一起卸掉，系统只剩 generic 一个内核族，避免两种 flavor 并存。
- 必须先于 NVIDIA 驱动安装：`nvidia-peermem` 编译时要用 MOFED 的 `Module.symvers`。

```bash
export DEBIAN_FRONTEND=noninteractive
UBUNTU_RELEASE=24.04
DOCA_RELEASE=2.9.3
BASE_URL=https://linux.mellanox.com/public/repo/doca
DOCA_URL="$BASE_URL/${DOCA_RELEASE}/ubuntu${UBUNTU_RELEASE}/x86_64/"

apt-get update
apt-get install -y curl wget gpg ca-certificates

# 导入公钥并添加扁平仓库（末尾的 "./" 表示扁平仓库）
curl -fsSL $BASE_URL/GPG-KEY-Mellanox.pub | gpg --dearmor --yes -o /etc/apt/trusted.gpg.d/GPG-KEY-Mellanox.pub
echo "deb [signed-by=/etc/apt/trusted.gpg.d/GPG-KEY-Mellanox.pub] $DOCA_URL ./" > /etc/apt/sources.list.d/doca.list
apt-get update

# 换内核
apt-get install -y linux-generic linux-virtual- linux-headers-virtual- linux-image-virtual-

# 安装 DOCA RoCE（耗时几分钟，要为每个已装内核编译 DKMS）
apt-get install -y doca-roce
```

**验证**

```bash
dpkg -l doca-roce | tail -1
dkms status
```

预期（实测）：

```
ii  doca-roce      2.9.3-0.2.2  amd64        doca-roce meta-package
mlnx-ofed-kernel/24.10.OFED.24.10.3.2.5.1, 6.8.0-142-generic, x86_64: installed
mlnx-ofed-kernel/24.10.OFED.24.10.3.2.5.1, 6.8.0-146-generic, x86_64: installed
```

> 安装日志里会出现 `EFI variables are not supported ... aborting.`，这是 DKMS 签名步骤的提示，本机没有 EFI 变量，不影响安装（实测 DKMS 状态为 installed）。

---

<a id="s2"></a>

## 2. 重启

[↑ 返回目录](#toc)

装了新内核（6.8.0-146）和 MOFED，重启后才会用上。

```bash
reboot
```

重启后验证：

```bash
uname -r
ls /sys/class/infiniband | head -3
lsmod | grep -c mlx5
ofed_info -s
```

预期（实测）：内核为 `6.8.0-146-generic`；`/sys/class/infiniband` 下有 `mlx5_0`、`mlx5_1`、`mlx5_10` 等设备；`ofed_info -s` 输出 `OFED-internal-24.10-3.2.5:`。

---

<a id="s3"></a>

## 3. 添加 NVIDIA CUDA 仓库

[↑ 返回目录](#toc)

**说明**：`cuda-keyring` 不含程序，只写入三样东西：CUDA 仓库源、公钥、仓库优先级（600）。

```bash
wget -q https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
dpkg -i cuda-keyring_1.1-1_all.deb
apt-get update
```

验证：

```bash
ls /etc/apt/sources.list.d/ | grep -i cuda
apt-cache policy nvidia-open | head -4
```

预期（实测）：`/etc/apt/sources.list.d/` 下出现 cuda 源文件，`apt-cache policy nvidia-open` 显示仓库候选版本。

---

<a id="s4"></a>

## 4. 安装 Docker

[↑ 返回目录](#toc)

**说明**：用 Ubuntu 官方仓库的 `docker.io`；后面的 `nvidia-container-toolkit` 要以它为前提。

```bash
apt-get install -y docker.io
```

验证：

```bash
docker --version
systemctl is-active docker
```

预期（实测）：`Docker version 29.1.3`，服务为 `active`。

---

<a id="s5"></a>

## 5. 安装 GPU 驱动、CUDA Toolkit、容器工具包

[↑ 返回目录](#toc)

**说明**

- `nvidia-driver-pinning-580` 不装驱动，只写 APT pin 文件，给版本以 `580` 开头的驱动相关包打 1000 分（高于 CUDA 仓库的 600），所以后面的命令不用写版本号。必须先于 `nvidia-open` 安装。
- `nvidia-open` 是元包，装开源内核模块驱动，由 DKMS 在本机编译（就是这一步编译 `nvidia`、`nvidia-peermem`，耗时几分钟，对每个已装内核各编一次）。

  机制：apt 走到包的 configure 阶段时，postinst 调用 dkms，对每个装有 `linux-headers-*` 的已装内核，用该内核自带的构建系统（头文件 + Makefile）做带外编译，把 `.ko` 装进对应内核的模块目录；DKMS 还留下钩子，日后再装新的头文件包时自动对新内核重编译（见第 12 步注意事项 2）。
- `cuda-toolkit-13-1` 提供 `nvcc`、库、头文件。
- `nvidia-container-toolkit` 让容器能用 GPU（`--gpus all`），宿主机驱动自动挂载进容器。

```bash
apt-get install -y nvidia-driver-pinning-580
apt-get install -y nvidia-open cuda-toolkit-13-1 nvidia-container-toolkit
```

验证（此时还没重启，驱动尚未加载，只检查安装和编译结果）：

```bash
dkms status | grep nvidia
dpkg -l | grep -E '^ii +(nvidia-open|cuda-toolkit-13-1|nvidia-container-toolkit) ' | awk '{print $2,$3}'
```

预期（实测）：

```
nvidia/580.178.04, 6.8.0-142-generic, x86_64: installed
nvidia/580.178.04, 6.8.0-146-generic, x86_64: installed
cuda-toolkit-13-1 13.1.2-1
nvidia-container-toolkit 1.20.1-1
nvidia-open 580.178.04-1ubuntu1
```

---

<a id="s6"></a>

## 6. 安装 Fabric Manager、NVLink、IB 诊断工具，设置开机加载模块

[↑ 返回目录](#toc)

**说明**

- NVSwitch（B300 基板上的交换芯片，本身不是 PCIe 设备）必须配置好，GPU 之间才有可用的 NVLink。`nvidia-fabricmanager` 服务同时拉起 Fabric Manager 与 NVLSM：NVLSM 配 NVSwitch 路由表，Fabric Manager 配 GPU 侧路由与分区；二者经直通的 4 个 CX-7 管理 PF（见第 0 章）管理 NVSwitch。DO 宿主没有 NVIDIA 驱动和 FM，所以这个服务必须装在 Droplet 里；配置好之前 NV18 / NVLink P2P 不工作。
- `nvlink5`：驱动分支 620 以前需要 `nvlink5-<分支>`（本文 580 驱动，装 `nvlink5`）；`infiniband-diags` 提供 `ibstat` 等工具，也是 FM 的依赖。
- `ib_umad`：FM / NVLSM 经管理 PF 做 MAD 通信需要的内核模块（FM 还依赖 OFED 的 `libibumad3`，由 DOCA 提供）。
- `nvidia_peermem`：GPUDirect RDMA 需要，没有它网卡无法直接读写 GPU 显存，会退化成经系统内存中转。
- Fabric Manager 的版本必须与驱动一致，`nvidia-driver-pinning-580` 已保证。
- 必须在 DOCA 之后安装（本文顺序已满足）。

```bash
apt-get install -y nvidia-fabricmanager infiniband-diags nvlink5

grep -qx ib_umad /etc/modules        || echo ib_umad >> /etc/modules
grep -qx nvidia_peermem /etc/modules || echo nvidia_peermem >> /etc/modules

systemctl enable nvidia-fabricmanager.service

# CUDA 加入 PATH（/etc/environment 不展开变量，必须写完整路径，单行覆盖、不要追加）
echo 'PATH=/usr/local/cuda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin' > /etc/environment
```

> 注意不要用 `echo "PATH=/usr/local/cuda/bin:$PATH" >> /etc/environment` 这种追加写法：`/etc/environment` 里已有一行 `PATH=...` 时，会变成两行 PATH，而且 `$PATH` 不会被展开。这里用一行完整路径覆盖。

验证：

```bash
systemctl is-enabled nvidia-fabricmanager
tail -2 /etc/modules
```

预期（实测）：`enabled`；`/etc/modules` 末尾有 `ib_umad` 和 `nvidia_peermem`。

---

<a id="s7"></a>

## 7. 安装 DCGM

[↑ 返回目录](#toc)

**说明**：DCGM 4.x 按 CUDA 主版本分包，CUDA 13 用 `datacenter-gpu-manager-4-cuda13`（实测 4.7.0）。纯用户态，不需要重启。

```bash
apt-get install -y --install-recommends datacenter-gpu-manager-4-cuda13
systemctl enable nvidia-dcgm
```

验证：

```bash
dcgmi --version
```

预期（实测）：`dcgmi  version: 4.7.0`。服务要等驱动加载（第 10 步重启后）才能正常使用。

---

<a id="s8"></a>

## 8. 系统调优

[↑ 返回目录](#toc)

```bash
# 关闭 NUMA balancing（GPU 负载建议）
cat > /etc/sysctl.d/20-disable-numa-blancing.conf <<'EOC'
# Disable numa balancing as recommended for GPU workloads
kernel.numa_balancing = 0
EOC

# 提高文件描述符上限（多节点 NCCL）。Debian/Ubuntu 上 * 不含 root，所以单独写 root
cat > /etc/security/limits.d/20-digitalocean-gpu-nofile.conf <<'EOC'
* soft nofile 1048576
* hard nofile 1048576
root soft nofile 1048576
root hard nofile 1048576
EOC

# 防 ARP flux（RoCE 多网口场景）
cat > /etc/sysctl.d/99-prevent-arp-flux.conf <<'EOC'
net.ipv4.conf.default.arp_announce=1
net.ipv4.conf.all.arp_announce=1
net.ipv4.conf.default.arp_ignore=2
net.ipv4.conf.all.arp_ignore=2
EOC
```

验证（重启后）：

```bash
sysctl kernel.numa_balancing
ulimit -n
sysctl net.ipv4.conf.all.arp_ignore
```

预期（实测）：`kernel.numa_balancing = 0`；`arp_ignore = 2`；新登录会话的 `ulimit -n` 为 `1048576`。

---

<a id="s9"></a>

## 9. 配置 Docker 的 GPU 运行时

[↑ 返回目录](#toc)

```bash
nvidia-ctk runtime configure --runtime=docker
systemctl restart docker
```

验证：

```bash
cat /etc/docker/daemon.json
```

预期（实测）：有 `"nvidia"` 运行时，路径为 `nvidia-container-runtime`。

---

<a id="s10"></a>

## 10. 重启并整体验证

[↑ 返回目录](#toc)

```bash
reboot
```

重启后逐项验证：

```bash
# 1. GPU 驱动
nvidia-smi -L
nvidia-smi | head -12
```

预期（实测）：8 张 `NVIDIA B300 SXM6 PC`；`Driver Version: 580.178.04`，`CUDA Version: 13.0`（这是驱动支持的最高 CUDA 版本，不是 Toolkit 版本）；单卡显存 275040MiB，功耗上限 1100W。

```bash
# 2. CUDA Toolkit
export PATH=/usr/local/cuda/bin:$PATH      # 重新登录后 /etc/environment 会自动生效
nvcc --version | tail -2
```

预期（实测）：`Cuda compilation tools, release 13.1, V13.1.115`。

```bash
# 3. 服务
systemctl is-active nvidia-fabricmanager nvidia-dcgm docker
systemctl status nvidia-fabricmanager --no-pager | sed -n 1,5p
```

预期（实测）：三个都是 `active`；Fabric Manager 的 `ExecStartPre`、`ExecStart` 均为 `status=0/SUCCESS`。

```bash
# 4. 内核模块
lsmod | grep -E 'nvidia_peermem|ib_umad|ib_uverbs'
cat /sys/module/nvidia_peermem/version
```

预期（实测）：三个模块都在；`nvidia_peermem` 版本为 `580.178.04`。

```bash
# 5. NVLink / NVSwitch
nvidia-smi topo -m | head -10
nvidia-smi nvlink -s -i 0 | head -4
```

预期（实测）：任意两张 GPU 之间都是 `NV18`；每卡有 18 条链路，每条 `53.125 GB/s`。GPU0/1 属 NUMA0（CPU 0-111），GPU4-7 属 NUMA1（CPU 112-223）；每张 GPU 与自己配对的 NIC 是 `PXB`。

```bash
# 6. RDMA
ibv_devices | head -4
ibstat | grep -c 'State: Active'
ibdev2netdev | head -5
```

预期（实测）：能列出 `mlx5_*` 设备；`ibstat` 里 `Active`（`Rate: 400`）的 4 个是直通的 CX-7 管理 PF（NVSwitch 管理通道，供 FM / NVLSM 使用，不是业务网卡），16 个 RoCE VF 默认 DOWN，配置网口后才 Up（不在本文范围）。`ibv_devices` 会打印一行 `libvmw_pvrdma-rdmav34.so` 加载警告，无害。

```bash
# 7. DCGM
dcgmi discovery -l | head -3
```

预期（实测）：`8 GPUs found (Active).`

```bash
# 8. Docker 里能用 GPU
docker run --rm --gpus all nvidia/cuda:13.0.0-base-ubuntu24.04 nvidia-smi -L
```

预期（实测）：容器内列出 8 张 B300。

---

<a id="s11"></a>

## 11. 运行 DCGM Exporter（容器）

[↑ 返回目录](#toc)

**说明**：镜像标签格式为 `<exporter 版本>-<DCGM 版本>-<系统>`。选 DCGM 版本与宿主机一致的标签：`4.4.2-4.7.0-ubuntu22.04`（容器内自带 DCGM 4.7.0，以 embedded 模式运行，不依赖宿主机的 `nvidia-dcgm` 服务）。

```bash
docker run -d --name dcgm-exporter --restart unless-stopped \
  --gpus all --cap-add SYS_ADMIN -p 9400:9400 \
  nvcr.io/nvidia/k8s/dcgm-exporter:4.4.2-4.7.0-ubuntu22.04
```

- `--restart unless-stopped`：重启后自动拉起。
- `--cap-add SYS_ADMIN`：读取部分 profiling 指标需要。
- 端口 9400 对外提供 Prometheus 指标。

查看可用标签（可选）：

```bash
T=$(curl -s "https://nvcr.io/proxy_auth?scope=repository:nvidia/k8s/dcgm-exporter:pull" | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])')
curl -s -H "Authorization: Bearer $T" https://nvcr.io/v2/nvidia/k8s/dcgm-exporter/tags/list | python3 -c 'import sys,json;print([x for x in json.load(sys.stdin)["tags"] if x.startswith("4.")][-8:])'
```

验证（容器刚启动时 exporter 还在初始化，指标是 0 行，先等 10~15 秒再查；实测启动 2 秒后查到 0 行，23 秒后是 152 行）：

```bash
sleep 15
docker ps --format '{{.Names}} {{.Status}}'
curl -s localhost:9400/metrics | grep -c '^DCGM'
curl -s localhost:9400/metrics | grep '^DCGM_FI_DEV_GPU_TEMP' | head -2
```

预期（实测）：容器 `Up`；指标共 152 行；每张 GPU 有一行温度，带 `modelName="NVIDIA B300 SXM6 PC"`、`DCGM_FI_DRIVER_VERSION="580.178.04"`，空载约 28-29°C。

> 健康检查在宿主机探测即可：`curl -sf http://localhost:9400/metrics > /dev/null || echo "dcgm-exporter DOWN"`（可放进 cron / 监控告警；有 Prometheus 时用 `up{job="dcgm"} == 0` 告警）。

---

<a id="s12"></a>

## 12. 版本清单、顺序依赖与注意事项

[↑ 返回目录](#toc)

**实测版本**（2026-10-03，rx-image-builder）：

| 组件 | 版本 |
|---|---|
| OS / 内核 | Ubuntu 24.04.5 / 6.8.0-146-generic |
| GPU | 8× B300 SXM6（单卡 275040MiB，功耗上限 1100W），compute capability 10.3（`sm_103`） |
| DOCA（`doca-roce`） | 2.9.3-0.2.2（OFED 24.10-3.2.5） |
| GPU 驱动（`nvidia-open`，开源内核模块） | 580.178.04 |
| CUDA Toolkit | 13.1.2（nvcc 13.1.115） |
| Fabric Manager / `nvlink5` | 580.178.04 |
| Docker（`docker.io`） | 29.1.3 |
| `nvidia-container-toolkit` | 1.20.1 |
| DCGM | 4.7.0（`datacenter-gpu-manager-4-cuda13`） |
| DCGM Exporter 镜像 | `nvcr.io/nvidia/k8s/dcgm-exporter:4.4.2-4.7.0-ubuntu22.04` |

**顺序依赖**

1. 内核 + DOCA 必须先于 `nvidia-open`（`nvidia-peermem` 编译要用 MOFED 的 `Module.symvers`）。
2. `nvidia-driver-pinning-580` 必须先于 `nvidia-open`。
3. Fabric Manager 的版本必须与驱动一致，装在 DOCA 之后。
4. 驱动、`nvidia_peermem`、新内核都要重启后才生效。

**注意事项**

1. **本文命令只适用于 Ubuntu 24.04**（仓库路径写死）。
2. **内核升级**：
   - `apt-get upgrade` 不会装新内核（`linux-generic` 等内核元包被 kept back），不触发重编译；新内核来自 `apt upgrade` / `apt dist-upgrade`，或 `unattended-upgrades` 自动安装的安全内核更新。
   - 新内核的 `linux-headers-<新>` 包配置完成时，DKMS 钩子自动为新内核先编译 `mlnx-ofed-kernel`、再编译 nvidia 系列模块（`nvidia-peermem` 需要 MOFED 的 `Module.symvers`，顺序不能反）；整包升级期间 SSH 实测中断约 8 分钟（openssh 先被解包、配置靠后，中间正好是 DKMS 编译），升级要在 `tmux` / `nohup` 里跑。
   - 重启前系统仍运行旧内核，重启后 GRUB 自动选最新内核；不要清理 `linux-headers-*`（重编译和回退旧内核都需要）。
3. **防火墙**：`:9400` 是 Docker 用 `-p` 发布的端口，Docker 直接写 iptables，**绕过 UFW** 的 INPUT 链。要限制来源用 DO Cloud Firewall，或把发布地址绑定到内网接口（`-p 10.x.x.x:9400:9400`）。
4. **Secure Boot**：若启用，需签名 NVIDIA 内核模块或关闭 secure boot。
5. **machine-id**：用这台机器制作自定义镜像时，最后必须清空 `/etc/machine-id`（`truncate -s 0 /etc/machine-id && rm -f /var/lib/dbus/machine-id`），否则镜像创建的机器共用同一个 machine-id；**清理后不要再重启**（重启会写入新 ID，起不到作用）。本文执行时未清理。

---

<a id="s13"></a>

## 13. 常见故障排查

[↑ 返回目录](#toc)

- **`nvidia-smi` 连不上驱动**（`couldn't communicate with the NVIDIA driver`）：

  ```bash
  lsmod | grep nvidia            # 应有 nvidia、nvidia_uvm 等；没有则 modprobe nvidia nvidia_uvm
  dkms status                    # 每个已装内核都应为 installed（nvidia 和 mlnx-ofed-kernel）
  cat /var/lib/dkms/nvidia/<版本>/<内核>/x86_64/log/make.log   # 编译失败看这里
  dmesg | grep -i nvidia | tail -20
  ```

  常见原因：内核升级后 DKMS 编译失败（缺 `build-essential` 或 `linux-headers`）；Secure Boot 启用但模块未签名。

- **NVLink P2P 不工作 / Fabric Manager 异常**：`systemctl status nvidia-fabricmanager`（`ExecStartPre`、`ExecStart` 应为 `status=0/SUCCESS`）；该服务同时拉起 FM 与 NVLSM，任一个没起来 NVLink 配置都不完整；Fabric Manager 版本必须与驱动一致；`nvidia-smi topo -m` 任意两张 GPU 之间应为 `NV18`。
- **GPU 重置（`nvidia-smi -r`）**：必须先停 `nvidia-fabricmanager`（它占用全部 GPU 的句柄）；reset 完成后必须重新启动该服务，否则 8 卡的 NVLink 都不可用。
- **容器 `--gpus all` 报错**：`dpkg -l | grep nvidia-container-toolkit` 确认已安装；改过 Docker 配置要 `systemctl restart docker` 生效（会停所有容器）；宿主机 `nvidia-smi` 先确认驱动正常。
- **dcgm-exporter 指标为空**：本文的 exporter 镜像是 embedded 模式（自带 DCGM，不依赖宿主机 `nvidia-dcgm`），先看 `docker logs dcgm-exporter` 和宿主机 `nvidia-smi`，再 `docker restart dcgm-exporter`；初始化要几秒，刚启动时 0 行属正常。
- **磁盘空间不足**：`df -h`；`docker system df`；`docker image prune -a`（不加 `--volumes`）；`du -sh /var/lib/docker/containers/*/log*`。
