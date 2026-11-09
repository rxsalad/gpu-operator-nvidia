# H200×1 Ubuntu 24.04 镜像制作指南

> 目标：在只有 Ubuntu 24.04、GPU 已透传的 H200×1 Droplet 上，装好 NVIDIA 开源驱动（580 系列）、CUDA Toolkit 13.0、Docker + GPU 容器支持、DCGM 4.x、dcgm-exporter（容器），并完成安装与验证。
> 实测机器：`rx-image-builder`（134.199.198.17），Ubuntu 24.04.4，内核 6.8.0-124-generic，单 H200 SXM 141GB 以**整卡（PF）透传**给虚拟机，24 核 / 235 GiB；2026-09-17/18 按本文逐步执行并验证，2026-09-30 复核关键结论。
> 版本选择：驱动固定在 580 系列（实测 580.178.04），CUDA Toolkit 13.0，DCGM `datacenter-gpu-manager-4-cuda13`（实测 4.7.0），dcgm-exporter 用 Docker 容器监听 `:9400`。单卡机器：无 DOCA、无 Fabric Manager、无 NVSwitch、无 RoCE 配置。
> 全文以 root 执行，命令可直接复制。

<a id="toc"></a>

## 目录

- [0. 安装前检查](#s0)
- [1. 添加 CUDA 仓库](#s1)
- [2. 安装 Docker](#s2)
- [3. 安装驱动、CUDA Toolkit、容器工具包](#s3)
- [4. 配置 CUDA 环境变量](#s4)
- [5. 安装 DCGM](#s5)
- [6. 配置 Docker 日志轮转](#s6)
- [7. 重启](#s7)
- [8. 整体验证](#s8)
- [9. 运行 dcgm-exporter（容器）](#s9)
- [10. 端到端推理验证（可选）](#s10)
- [11. 版本清单、顺序依赖与注意事项](#s11)
- [12. 常见故障排查](#s12)

---

<a id="s0"></a>

## 0. 安装前检查

[↑ 返回目录](#toc)

```bash
cat /etc/os-release | head -4
uname -r
lspci -nnk | grep -iE 'vga|3d|display' | grep -i nvidia
dpkg -l | grep -cE 'nvidia|cuda'
curl -sI -m5 https://developer.download.nvidia.com | head -1
```

预期（实测）：

- 系统是 `Ubuntu 24.04.4 LTS`，内核 `6.8.0-124-generic`。
- `lspci` 有 `83:00.0 3D controller [0302]: NVIDIA Corporation GH100 [H200 SXM 141GB] [10de:2335] (rev a1)`，`Kernel modules: nvidiafb`，还没有 `Kernel driver in use`（驱动未安装）。
- 已有 nvidia/cuda 包数为 `0`（全新 Cloud Image 通常如此，若有残留先按本节末尾清理）。
- NVIDIA 下载站点可访问（根路径返回 404 是正常的，说明网络通）。

> **GPU 是整卡透传（PF），不是 SR-IOV VF**：`lspci` 那行 `83:00.0 ... [10de:2335]` 是物理设备 ID（PF 的 function 0），虚拟机内可见全部 143771MiB 显存和完整的 NVLink 链路控制器。NVIDIA 数据中心 GPU 不提供 SR-IOV（vGPU 是另一套专有软件方案）；`VFIO` 只是内核的透传机制，与 SR-IOV 的 VF 无关。

如有已有包（计数不为 0），先清理：

```bash
pkg=$(dpkg -l | grep -E "cuda|nvidia" | awk '{print $2}')
apt-get remove --purge -y ${pkg}
```

全新 Cloud Image 通常没有预装 CUDA/NVIDIA，此步一般是无操作。

---

<a id="s1"></a>

## 1. 添加 CUDA 仓库

[↑ 返回目录](#toc)

**说明**：`cuda-keyring` 不含程序，只写入三样东西：CUDA 仓库源、GPG 密钥、仓库优先级（600）。

```bash
# 全程免交互，避免 apt 中途停下等确认
export DEBIAN_FRONTEND=noninteractive

wget -q https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
dpkg -i cuda-keyring_1.1-1_all.deb
apt-get update
```

> 版本号 `1.1-1` 是 NVIDIA 给这个密钥包打的，与 CUDA 版本、驱动版本无关。目录里只保留当前版本，在 NVIDIA 不发新版的前提下写死即可。

验证：

```bash
ls /etc/apt/sources.list.d/ | grep -i cuda
apt-cache policy nvidia-open | head -4
```

预期：有 `cuda-ubuntu2404-x86_64.list`；`nvidia-open` 有候选版本（仓库里 580.x 和 615.x 都在，装哪个由下一步的 pin 决定）。

---

<a id="s2"></a>

## 2. 安装 Docker

[↑ 返回目录](#toc)

**说明**：用 Ubuntu 官方仓库的 `docker.io`，装完服务自动启动，无需手动 `systemctl start docker`。

```bash
apt-get install -y docker.io
```

安装后服务自动启动，无需手动 `systemctl start docker`。

验证：

```bash
docker --version
systemctl is-active docker      # active
```

---

<a id="s3"></a>

## 3. 安装驱动、CUDA Toolkit、容器工具包

[↑ 返回目录](#toc)

**说明**

- `nvidia-driver-pinning-580` 不装驱动，只写 APT pin 文件，把版本号以 `580` 开头的驱动相关包设为优先级 1000（高于 CUDA 仓库的 600），后面的命令不用写版本号，`apt upgrade` 也不会跨驱动大版本。**必须先于 `nvidia-open` 安装。**
- pin 只覆盖驱动本体、配套工具、`cuda-drivers`/`nvidia-open` 元包和 fabricmanager 等多 GPU 组件；`nvidia-driver`（专有）、`nvidia-headless-open` **不在** pin 内，直接装会拉到 615，与已装的 580 用户态库不一致。本机不要装它们。
- `nvidia-open` 装开源内核模块驱动（H200 属 Turing 及更新架构，适用开源模块）。**DKMS 在这条 apt 安装期间自动完成编译**，耗时几分钟，**无需手动 `dkms build`**。

  机制：`nvidia-open` 依赖 DKMS 包 `nvidia-dkms-580-open`（携带驱动源码与构建脚本）；apt 走到包的 configure 阶段时，postinst 调用 dkms，对每个装有 `linux-headers-*` 的已装内核，用该内核自带的构建系统（头文件 + Makefile，即 `make -C /lib/modules/<内核>/build`）做带外编译，把 `.ko` 装进对应内核的模块目录。DKMS 还留下钩子 `/etc/kernel/header_postinst.d/dkms`，日后再装新的头文件包时自动对新内核重编译（见第 11 步注意事项 4）。
- `cuda-toolkit-13-0` 提供 `nvcc`、库和头文件。驱动 580 支持的最高 CUDA 是 13.0（`nvidia-smi` 里 `CUDA Version: 13.0` 是驱动支持的最高版本，不是 Toolkit 版本）。
- `nvidia-container-toolkit` 让容器能用 GPU（`--gpus all`），宿主机驱动自动挂载进容器，容器内无需装驱动。

```bash
apt-get install -y nvidia-driver-pinning-580
apt-get install -y nvidia-open cuda-toolkit-13-0 nvidia-container-toolkit
```

验证（此时驱动尚未加载，只检查安装和 DKMS 编译结果）：

```bash
dkms status | grep nvidia
apt-cache policy nvidia-open | head -3
```

预期（实测）：

```
nvidia/580.178.04, 6.8.0-124-generic, x86_64: installed
nvidia-open:
  Installed: 580.178.04-1ubuntu1
  Candidate: 580.178.04-1ubuntu1
```

`apt-cache policy nvidia-open` 往下翻，580 版本是 1000 分（被 pin 抬高）、615.x 是 600 分，说明 pin 生效。

---

<a id="s4"></a>

## 4. 配置 CUDA 环境变量

[↑ 返回目录](#toc)

**说明**：`/etc/environment` 不展开变量（`$PATH` 不会被解析），必须写完整路径，所以这里是整行覆盖而不是追加。

```bash
# /etc/environment 不支持变量展开，这里写的是完整路径（上一行说明）
echo 'PATH=/usr/local/cuda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin' > /etc/environment
```

验证：

```bash
cat /etc/environment
```

预期：一行以 `/usr/local/cuda/bin:` 开头的 `PATH=...`。重启后新登录会话生效（当前会话可 `export PATH=/usr/local/cuda/bin:$PATH`）。

---

<a id="s5"></a>

## 5. 安装 DCGM

[↑ 返回目录](#toc)

**说明**：DCGM 4.x 按 CUDA 主版本分包，CUDA 13 用 `datacenter-gpu-manager-4-cuda13`（实测 4.7.0）。纯用户态，不需要重启。**不要用 3.x 旧包** `datacenter-gpu-manager`：它的 `dcgmi diag` 报 `Detected unsupported Cuda version`（不认识 CUDA 13，与开源驱动无关）。

```bash
# 若装有旧版 3.x 先卸载（全新系统是无操作）
apt-get remove --purge -y datacenter-gpu-manager

apt-get install -y --install-recommends datacenter-gpu-manager-4-cuda13
systemctl enable nvidia-dcgm
```

验证（功能验证 `discovery`/`diag` 在重启后做，见第 8 步）：

```bash
dcgmi --version                    # 4.7.0
systemctl is-enabled nvidia-dcgm   # enabled
```

---

<a id="s6"></a>

## 6. 配置 Docker 日志轮转

[↑ 返回目录](#toc)

**说明**：容器日志默认无限增长，vLLM、dcgm-exporter 长期运行会占大量磁盘，配置单容器 10MB × 3 个文件（上限 30MB）。只对**新建容器**生效，所以放在启动任何容器之前做。`systemctl restart docker` 会停止运行中的容器，此时还没有容器，安全。

```bash
mkdir -p /etc/docker
cat > /etc/docker/daemon.json <<'EOF'
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
EOF
systemctl restart docker
```

验证：

```bash
docker info | grep -i 'logging driver'   # json-file
systemctl is-active docker               # active
```

---

<a id="s7"></a>

## 7. 重启

[↑ 返回目录](#toc)

```bash
reboot
```

**编译和加载是两回事**：第 3 步的 apt 安装期间 DKMS 已自动编译好模块（`.ko` 已在模块目录里），但运行中的内核**不会自动加载**新编的模块。重启就是"加载"这一步——加载 `nvidia` 并绑定 PCI 设备，驱动才可用，DCGM 服务此时也才真正可用。

> 严格说镜像制作可以省掉这次重启：编好的 `.ko` 已在镜像里，由镜像创建的新 Droplet 首次开机时内核直接加载（不编译）。但建议先重启、完整跑一遍第 8 步验证，再做镜像。

---

<a id="s8"></a>

## 8. 整体验证

[↑ 返回目录](#toc)

重启后逐项执行（各项均给出实测预期）：

```bash
# 1. 驱动
nvidia-smi -L
nvidia-smi | head -6
```

预期（实测）：`GPU 0: NVIDIA H200 (UUID: GPU-6ac5a736-...)`；表头 `Driver Version: 580.178.04`、`CUDA Version: 13.0`（驱动支持的最高版本，不是 Toolkit 版本）；显存 `143771MiB`，功耗上限 `700W`；`Persistence-M On`（`nvidia-persistenced` 安装后自动常驻）；`Volatile Uncorr. ECC 0`（无显存 ECC 错误，正常）。

```bash
# 2. PCI 绑定与内核模块
lspci -nnk -s 83:00.0 | grep 'Kernel driver'
lsmod | grep nvidia
```

预期：`Kernel driver in use: nvidia`；`nvidia`、`nvidia_uvm`、`nvidia_modeset`、`nvidia_drm` 都在。（列表里若有 `ecc`，那是内核通用 ECC 库模块，与显存 ECC 无关，显存 ECC 看 `nvidia-smi`。）

```bash
# 3. CUDA Toolkit（新登录后 /etc/environment 已生效）
nvcc --version | tail -2
```

预期：`Cuda compilation tools, release 13.0, V13.0.88`。

```bash
# 4. 服务
systemctl is-active docker nvidia-dcgm nvidia-persistenced
```

三个都是 `active`。

```bash
# 5. Docker GPU 透传
docker run --rm --gpus all nvidia/cuda:12.8.0-base-ubi9 nvidia-smi -L
```

预期：`GPU 0: NVIDIA H200`（驱动版本由宿主机决定，与容器镜像的 CUDA 运行时版本无关）。

> `nvidia/cuda:13.0-base` 在 Docker Hub 上没有发布，透传验证可用任意 `nvidia/cuda` 基础镜像。
> 用 `--gpus all` 不需要把 Docker 默认运行时改成 nvidia（实测 Default Runtime 为 `runc` 时照样可用）；只有要用 `--runtime=nvidia` 时才需要 `nvidia-ctk runtime configure --runtime=docker` 再 `systemctl restart docker`。

```bash
# 6. DCGM
dcgmi discovery -l | head -3
dcgmi diag -r 1
dcgmi nvlink -s
```

预期：`1 GPU found (Active)`；diag 结果 `software: Pass`、`GPU0: Pass`；NVLink 18 条链路全部 `U`。

> 18 个 `U` 是 GPU 本地 NVLink 链路控制器的状态：单卡 VM 没有对端 GPU、没有透传 NVSwitch，链路 Up 但不存在实际的 NVLink 通信。

---

<a id="s9"></a>

## 9. 运行 dcgm-exporter（容器）

[↑ 返回目录](#toc)

**说明**

- exporter 默认读取**宿主机**的 DCGM 数据（连接 `localhost:5555` 的 nv-hostengine），所以要 `--network host`，且宿主机 `nvidia-dcgm` 必须运行。
- 监听 `*:9400`（builder 上 `ss -tlnp` 实测）。UFW 默认未启用，任何能到达该主机的来源都能读指标；生产环境要限制来源（见第 11 步注意事项）。
- 演示用的 `:latest` 标签不建议用于生产，应固定版本 tag。

```bash
docker run -d --name dcgm-exporter \
  --gpus all \
  --network host \
  --restart unless-stopped \
  nvcr.io/nvidia/k8s/dcgm-exporter:latest
```

验证（exporter 初始化要几秒，先等再查）：

```bash
sleep 10
docker ps --format '{{.Names}} {{.Status}}'
curl -s localhost:9400/metrics | grep -c '^DCGM_FI'
curl -s localhost:9400/metrics | grep '^DCGM_FI_DEV_GPU_TEMP'
```

预期（实测）：容器 `Up`；数十条 `DCGM_FI` 指标；温度指标带 `modelName="NVIDIA H200"`、`hostname=...` 等标签，Prometheus 可直接按标签分组查询。

> 容器里没有 `curl`/`wget`（实测 `executable file not found`），**不要**用 curl 做 `--health-cmd`。健康检查在宿主机做：
>
> ```bash
> curl -sf http://localhost:9400/metrics > /dev/null || echo "dcgm-exporter DOWN"
> ```
>
> 可放进 cron / systemd timer / 监控告警；有 Prometheus 时可用 `up{job="dcgm"} == 0` 告警。

---

<a id="s10"></a>

## 10. 端到端推理验证（可选）

[↑ 返回目录](#toc)

下载模型（约 15.27 GiB）到 `hf-models` volume，跑 vLLM 验证「GPU + 容器 + 推理」全链路。

```bash
docker volume create hf-models
docker run -d --name vllm-test --gpus all --shm-size 16g -p 8000:8000 \
  -v hf-models:/root/.cache/huggingface \
  --restart unless-stopped \
  vllm/vllm-openai:v0.21.0-cu129-ubuntu2404 \
  --model Qwen/Qwen3-8B \
  --no-enable-prefix-caching \
  --tensor-parallel-size 1 \
  --host 0.0.0.0 --port 8000
```

单卡，`--tensor-parallel-size 1`。首次运行等待模型下载（耗时取决于带宽），模型加载约 14 秒。

验证：

```bash
docker logs vllm-test 2>&1 | grep -E 'Model loading took|Application startup complete'
curl -sf http://localhost:8000/health && echo " vLLM OK"
curl http://localhost:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"Qwen/Qwen3-8B","prompt":"中国的首都是哪里？","max_tokens":64}'
```

预期（实测）：日志 `Model loading took 15.27 GiB memory and 13.83 seconds`；推理接口返回正常回答；运行中 `nvidia-smi` 显存约 132 GB（vLLM 按 `gpu_memory_utilization` 预占 KV cache，不是权重大小），功耗约 124W，温度约 42°C。

> 给 vLLM 加容器级健康检查：`--health-cmd "curl -sf http://localhost:8000/health || exit 1"`（前提是镜像里有 `curl`，先用 `docker exec vllm-test curl --version` 确认；没有则用 python3 urllib 探测）。Docker 不会因 unhealthy 自动重启容器（`--restart` 只响应进程退出），健康状态只用于观测和告警。

---

<a id="s11"></a>

## 11. 版本清单、顺序依赖与注意事项

[↑ 返回目录](#toc)

**实测版本**（2026-09-17/18，rx-image-builder）：

| 组件 | 版本 |
|---|---|
| OS / 内核 | Ubuntu 24.04.4 / 6.8.0-124-generic |
| GPU | H200 SXM 141GB（143771MiB），PCIe Gen5 x16，compute capability 9.0（`sm_90`） |
| GPU 驱动（`nvidia-open`，开源内核模块） | 580.178.04 |
| CUDA Toolkit | 13.0（nvcc V13.0.88） |
| Docker（`docker.io`） | Ubuntu 仓库默认版本 |
| `nvidia-container-toolkit` | 仓库默认版本 |
| DCGM | 4.7.0（`datacenter-gpu-manager-4-cuda13`） |
| dcgm-exporter 镜像 | `nvcr.io/nvidia/k8s/dcgm-exporter:latest`（生产固定 tag） |

**顺序依赖**

1. `cuda-keyring` 先于所有 NVIDIA 包。
2. `nvidia-driver-pinning-580` 先于 `nvidia-open`。
3. Docker 日志轮转配置（`daemon.json`）先于启动容器（只影响新建容器）。
4. 驱动要重启后才生效（或由镜像创建的新 Droplet 首次开机加载）。
5. dcgm-exporter 依赖宿主机 `nvidia-dcgm` 服务（`--network host` 下连 `localhost:5555`）。

**注意事项**

1. **不要装 `nvidia-driver` / `nvidia-headless-open`**：不在 580 pin 范围内，直接装会拉到 615，与已装的 580 用户态库、DCGM 不一致。
2. **PyTorch / vLLM 的 wheel 或镜像自带 CUDA runtime**，通常不依赖系统 Toolkit 版本；确需 12.x 的 `nvcc` 时，可与 13.0 并存安装 `cuda-toolkit-12-x`，不必降级。
3. **防火墙**：UFW 默认未启用，`:9400` 监听所有接口。Docker 用 `-p` 发布的端口（如 vLLM 的 8000）由 Docker 直接写 iptables，**绕过 UFW** 的 INPUT 链，只有 `--network host` 的容器受 UFW 约束。要限制来源用 DO Cloud Firewall，或把发布地址绑定到内网接口（`-p 10.x.x.x:8000:8000`）。
4. **内核升级**：
   - `apt-get upgrade` 不会装新内核（`linux-generic` 等内核元包被 kept back），不触发重编译；新内核来自 `apt upgrade` / `apt dist-upgrade`，或 `unattended-upgrades` 自动安装的安全内核更新（builder 上 6.8.0-142 就是后者装的）。
   - 新内核的 `linux-headers-<新>` 包配置完成时，DKMS 钩子自动为新内核重编译 nvidia 模块（几分钟）；整包升级期间 SSH 实测中断约 8 分钟（openssh 先被解包、配置靠后，中间正好是 DKMS 编译），升级要在 `tmux` / `nohup` 里跑。
   - 重启前系统仍运行旧内核，重启后 GRUB 自动选最新内核；不要清理 `linux-headers-*`（重编译和回退旧内核都需要）。
5. **Secure Boot**：若启用，需签名 NVIDIA 内核模块或关闭 secure boot。

---

<a id="s12"></a>

## 12. 常见故障排查

[↑ 返回目录](#toc)

- **`nvidia-smi` 连不上驱动**（`couldn't communicate with the NVIDIA driver`）：

  ```bash
  lsmod | grep nvidia            # 应有 nvidia、nvidia_uvm 等；没有则 modprobe nvidia nvidia_uvm
  dkms status                    # 内核升级后该内核应为 installed
  cat /var/lib/dkms/nvidia/<版本>/<内核>/x86_64/log/make.log   # 编译失败看这里
  dmesg | grep -i nvidia | tail -20
  ```

  常见原因：内核升级后 DKMS 编译失败（缺 `build-essential` 或 `linux-headers`）；Secure Boot 启用但模块未签名。

- **容器 `--gpus all` 报错**：`dpkg -l | grep nvidia-container-toolkit` 确认已安装；改过 Docker 配置要 `systemctl restart docker` 生效（会停所有容器）；宿主机 `nvidia-smi` 先确认驱动正常。
- **dcgm-exporter 指标为空**：`systemctl status nvidia-dcgm`；`systemctl restart nvidia-dcgm`；`dcgmi discovery -l` 应列出 GPU，无输出说明 DCGM 无法通信。
- **磁盘空间不足**：`df -h`；`docker system df`；`docker image prune -a`（不加 `--volumes`）；`du -sh /var/lib/docker/containers/*/log*`（第 6 步已配日志轮转，新容器日志上限 30MB）。
