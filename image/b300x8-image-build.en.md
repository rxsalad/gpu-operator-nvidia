# B300×8 Ubuntu 24.04 Image Build Guide

> Goal: on a B300×8 Droplet with only Ubuntu 24.04 and no NVIDIA software at all, install the RDMA NIC drivers (DOCA/MOFED), the GPU driver, Fabric Manager, CUDA Toolkit 13.1, Docker + GPU container support, DCGM 4.x, and dcgm-exporter (container), and verify each step.
> Test machine: `rx-image-builder` (201.79.38.165), Ubuntu 24.04.5, kernel 6.8.0-142 → 6.8.0-146; executed and verified step by step per this document on 2026-10-03.
> Version choices: driver pinned to the 580 series (measured 580.178.04), CUDA Toolkit 13.1, DOCA pinned to 2.9.3 (3.x and above have known compatibility issues), DCGM `datacenter-gpu-manager-4-cuda13` (measured 4.7.0), dcgm-exporter as a fixed-version container image listening on `:9400`. This is the complete install path for a multi-GPU / multi-node (NVSwitch + RoCE NIC) machine.
> Everything here runs as root; commands can be copied and run as-is.

<a id="toc"></a>

## Table of Contents

- [0. Pre-installation checks](#s0)
- [1. Switch to the `linux-generic` kernel + install DOCA (RDMA driver)](#s1)
- [2. Reboot](#s2)
- [3. Add the NVIDIA CUDA repo](#s3)
- [4. Install Docker](#s4)
- [5. Install GPU driver, CUDA Toolkit, and container toolkit](#s5)
- [6. Install Fabric Manager, NVLink, and IB diagnostic tools, and configure modules loaded at boot](#s6)
- [7. Install DCGM](#s7)
- [8. System tuning](#s8)
- [9. Configure the Docker GPU runtime](#s9)
- [10. Reboot and full verification](#s10)
- [11. Run the DCGM Exporter (container)](#s11)
- [12. Version inventory, ordering dependencies, and caveats](#s12)
- [13. Common troubleshooting](#s13)

---

<a id="s0"></a>

## 0. Pre-installation checks

[↑ Back to TOC](#toc)

```bash
cat /etc/os-release | head -4      # must be Ubuntu 24.04
uname -r
lspci -nn | grep -Ei 'nvidia|mellanox'
dpkg -l | grep -Ei 'nvidia|cuda|doca|ofed|docker|dcgm' | wc -l
curl -sI -m5 https://developer.download.nvidia.com | head -1
curl -sI -m5 https://linux.mellanox.com | head -1
```

Expected (measured):

- The system is `Ubuntu 24.04.5 LTS`; `lspci` shows 8× `NVIDIA Corporation Device [10de:3182]` (B300, 3D controller).
- The NICs include 16× `ConnectX Family mlx5Gen Virtual Function [15b3:101e]` (RoCE VF, 2 per GPU) and 4× `MT2910 Family [ConnectX-7] [15b3:1021]` (NVSwitch management channel, see below).
- The count of installed nvidia/cuda/doca/docker/dcgm packages is `0`; only the kernel-bundled `mlx5_core` is loaded (`lsmod | grep mlx`).
- Both download sites are reachable (a 404 from the NVIDIA site's root path is normal and just confirms connectivity).

> **GPUs are whole-device passthrough (PF); the 16 RoCE ports are NIC VFs; the 4 ConnectX-7s are the NVSwitch management channel**:
> - The 8 `[10de:3182]` entries are the B300 physical device IDs (function 0 of the PF); the GPUs are passed through as whole devices;
> - The 16 `mlx5Gen Virtual Function` entries are the SR-IOV virtual functions of the Mellanox NICs (the NICs support SR-IOV);
> - The 4 `[15b3:1021]` entries are the 4 PFs of the CX7 bridge device on the baseboard (VPD label `SMDL=SW_MNG`); they are the control channel over which Fabric Manager / NVLSM configures the NVSwitch and are **not workload NICs**: inside the Droplet each appears as a native IB device (`port 1` Active/LinkUp), but has no `ethN`, no IP, and carries no workload traffic. The NVSwitch itself is not a PCIe device on the B300, so it being absent from `lspci` is expected.

---

<a id="s1"></a>

## 1. Switch to the `linux-generic` kernel + install DOCA (RDMA driver)

[↑ Back to TOC](#toc)

**Note**

- `doca-roce` in DOCA 2.9.3 is a meta-package that pulls in the full MOFED stack: `mlnx-ofed-kernel` (DKMS), `rdma-core`, `ibverbs`, and more.
- Pinned to 2.9.3 because DOCA 3.x and above have known compatibility issues with this driver stack, so do not upgrade to 3.x on your own.
- The default kernel is `linux-virtual` (a stripped flavor for VMs; it ships only `linux-modules-*`, not `linux-modules-extra-*`). MOFED's `mlx5_ib` references the `macsec` kernel module at runtime (not listed in `modinfo`'s depends, but visible in `lsmod` as `macsec ... 1 mlx5_ib`), and `macsec` is built only into modules-extra. So install `linux-generic` first (it depends on modules-extra); otherwise `mlx5_ib` cannot be loaded and RDMA is unavailable.
- The trailing `-` after a package name is apt syntax meaning "remove that package in the same transaction"; the three packages `linux-virtual-`, `linux-headers-virtual-`, `linux-image-virtual-` remove the virtual flavor's meta-packages (and the kernels/headers no longer needed) in one go, leaving the system with only the single generic kernel family and avoiding the two flavors coexisting.
- It must be installed before the NVIDIA driver: the `nvidia-peermem` build needs MOFED's `Module.symvers`.

```bash
export DEBIAN_FRONTEND=noninteractive
UBUNTU_RELEASE=24.04
DOCA_RELEASE=2.9.3
BASE_URL=https://linux.mellanox.com/public/repo/doca
DOCA_URL="$BASE_URL/${DOCA_RELEASE}/ubuntu${UBUNTU_RELEASE}/x86_64/"

apt-get update
apt-get install -y curl wget gpg ca-certificates

# Import the GPG key and add the flat repo (trailing "./" means flat repo)
curl -fsSL $BASE_URL/GPG-KEY-Mellanox.pub | gpg --dearmor --yes -o /etc/apt/trusted.gpg.d/GPG-KEY-Mellanox.pub
echo "deb [signed-by=/etc/apt/trusted.gpg.d/GPG-KEY-Mellanox.pub] $DOCA_URL ./" > /etc/apt/sources.list.d/doca.list
apt-get update

# Switch kernel
apt-get install -y linux-generic linux-virtual- linux-headers-virtual- linux-image-virtual-

# Install DOCA RoCE (takes a few minutes; DKMS compiles for each installed kernel)
apt-get install -y doca-roce
```

**Verification**

```bash
dpkg -l doca-roce | tail -1
dkms status
```

Expected (measured):

```
ii  doca-roce      2.9.3-0.2.2  amd64        doca-roce meta-package
mlnx-ofed-kernel/24.10.OFED.24.10.3.2.5.1, 6.8.0-142-generic, x86_64: installed
mlnx-ofed-kernel/24.10.OFED.24.10.3.2.5.1, 6.8.0-146-generic, x86_64: installed
```

> The installation log will show `EFI variables are not supported ... aborting.` — this is a notice from the DKMS signing step; this machine has no EFI variables and it does not affect the installation (measured DKMS status is installed).

---

<a id="s2"></a>

## 2. Reboot

[↑ Back to TOC](#toc)

The new kernel (6.8.0-146) and MOFED are only picked up after a reboot.

```bash
reboot
```

Verify after the reboot:

```bash
uname -r
ls /sys/class/infiniband | head -3
lsmod | grep -c mlx5
ofed_info -s
```

Expected (measured): kernel is `6.8.0-146-generic`; `/sys/class/infiniband` contains devices such as `mlx5_0`, `mlx5_1`, `mlx5_10`; `ofed_info -s` prints `OFED-internal-24.10-3.2.5:`.

---

<a id="s3"></a>

## 3. Add the NVIDIA CUDA repo

[↑ Back to TOC](#toc)

**Note**: `cuda-keyring` contains no programs; it writes only three things: the CUDA repo source, the public key, and the repo priority (600).

```bash
wget -q https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
dpkg -i cuda-keyring_1.1-1_all.deb
apt-get update
```

Verify:

```bash
ls /etc/apt/sources.list.d/ | grep -i cuda
apt-cache policy nvidia-open | head -4
```

Expected (measured): a cuda source file appears under `/etc/apt/sources.list.d/`, and `apt-cache policy nvidia-open` shows the repo candidate version.

---

<a id="s4"></a>

## 4. Install Docker

[↑ Back to TOC](#toc)

**Note**: use `docker.io` from the official Ubuntu repo; the `nvidia-container-toolkit` installed later depends on it.

```bash
apt-get install -y docker.io
```

Verify:

```bash
docker --version
systemctl is-active docker
```

Expected (measured): `Docker version 29.1.3`, service is `active`.

---

<a id="s5"></a>

## 5. Install GPU driver, CUDA Toolkit, and container toolkit

[↑ Back to TOC](#toc)

**Note**

- `nvidia-driver-pinning-580` installs no driver; it only writes an APT pin file that scores driver-related packages whose version starts with `580` at 1000 (above the CUDA repo's 600), so the subsequent commands need no version numbers. It must be installed before `nvidia-open`.
- `nvidia-open` is a meta-package that installs the open-source kernel-module driver, compiled on this machine by DKMS (this is the step that compiles `nvidia` and `nvidia-peermem`; it takes a few minutes, once per installed kernel).

  Mechanism: when apt reaches a package's configure phase, its postinst calls dkms, which, for each installed kernel that has `linux-headers-*`, performs an out-of-tree build using that kernel's own build system (headers + Makefile) and installs the `.ko` files into the corresponding kernel's module directory; DKMS also leaves a hook so that when new headers packages are installed later, it automatically recompiles for the new kernel (see step 12, caveat 2).
- `cuda-toolkit-13-1` provides `nvcc`, libraries, and headers.
- `nvidia-container-toolkit` lets containers use the GPUs (`--gpus all`); the host driver is automatically mounted into the container.

```bash
apt-get install -y nvidia-driver-pinning-580
apt-get install -y nvidia-open cuda-toolkit-13-1 nvidia-container-toolkit
```

Verify (no reboot yet; the drivers are not loaded, so only check the install and build results):

```bash
dkms status | grep nvidia
dpkg -l | grep -E '^ii +(nvidia-open|cuda-toolkit-13-1|nvidia-container-toolkit) ' | awk '{print $2,$3}'
```

Expected (measured):

```
nvidia/580.178.04, 6.8.0-142-generic, x86_64: installed
nvidia/580.178.04, 6.8.0-146-generic, x86_64: installed
cuda-toolkit-13-1 13.1.2-1
nvidia-container-toolkit 1.20.1-1
nvidia-open 580.178.04-1ubuntu1
```

---

<a id="s6"></a>

## 6. Install Fabric Manager, NVLink, and IB diagnostic tools, and configure modules loaded at boot

[↑ Back to TOC](#toc)

**Note**

- NVSwitch (the switch chip on the B300 baseboard, itself not a PCIe device) must be configured before the GPUs have working NVLink between them. The `nvidia-fabricmanager` service brings up both Fabric Manager and NVLSM: NVLSM configures the NVSwitch routing tables, and Fabric Manager configures the GPU-side routing and partitions; the two manage the NVSwitch over the 4 passed-through CX-7 management PFs (see section 0). The DO host has no NVIDIA driver or FM, so this service must be installed inside the Droplet; until it is configured, NV18 / NVLink P2P does not work.
- `nvlink5`: before driver branch 620 you need `nvlink5-<branch>` (this document uses the 580 driver, so install `nvlink5`); `infiniband-diags` provides tools such as `ibstat` and is also an FM dependency.
- `ib_umad`: the kernel module that FM / NVLSM needs for MAD communication over the management PFs (FM also depends on OFED's `libibumad3`, provided by DOCA).
- `nvidia_peermem`: required for GPUDirect RDMA; without it, the NICs cannot read/write GPU memory directly and traffic degrades to a bounce through system memory.
- The Fabric Manager version must match the driver; `nvidia-driver-pinning-580` already guarantees this.
- It must be installed after DOCA (the order in this document already satisfies this).

```bash
apt-get install -y nvidia-fabricmanager infiniband-diags nvlink5

grep -qx ib_umad /etc/modules        || echo ib_umad >> /etc/modules
grep -qx nvidia_peermem /etc/modules || echo nvidia_peermem >> /etc/modules

systemctl enable nvidia-fabricmanager.service

# Add CUDA to PATH (/etc/environment does not expand variables, so write the full path; overwrite as a single line, do not append)
echo 'PATH=/usr/local/cuda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin' > /etc/environment
```

> Note: do not use an append style like `echo "PATH=/usr/local/cuda/bin:$PATH" >> /etc/environment`: if there is already a `PATH=...` line in `/etc/environment`, it becomes two PATH lines, and `$PATH` is not expanded. Here we overwrite with a single full-path line.

Verify:

```bash
systemctl is-enabled nvidia-fabricmanager
tail -2 /etc/modules
```

Expected (measured): `enabled`; the end of `/etc/modules` has `ib_umad` and `nvidia_peermem`.

---

<a id="s7"></a>

## 7. Install DCGM

[↑ Back to TOC](#toc)

**Note**: DCGM 4.x packages are split by CUDA major version; CUDA 13 uses `datacenter-gpu-manager-4-cuda13` (measured 4.7.0). Pure userspace; no reboot required.

```bash
apt-get install -y --install-recommends datacenter-gpu-manager-4-cuda13
systemctl enable nvidia-dcgm
```

Verify:

```bash
dcgmi --version
```

Expected (measured): `dcgmi  version: 4.7.0`. The service is only usable once the drivers are loaded (after the reboot in step 10).

---

<a id="s8"></a>

## 8. System tuning

[↑ Back to TOC](#toc)

```bash
# Disable NUMA balancing (recommended for GPU workloads)
cat > /etc/sysctl.d/20-disable-numa-blancing.conf <<'EOC'
# Disable numa balancing as recommended for GPU workloads
kernel.numa_balancing = 0
EOC

# Raise the file descriptor limit (multi-node NCCL). On Debian/Ubuntu, * excludes root, so write root separately
cat > /etc/security/limits.d/20-digitalocean-gpu-nofile.conf <<'EOC'
* soft nofile 1048576
* hard nofile 1048576
root soft nofile 1048576
root hard nofile 1048576
EOC

# Prevent ARP flux (RoCE multi-port scenario)
cat > /etc/sysctl.d/99-prevent-arp-flux.conf <<'EOC'
net.ipv4.conf.default.arp_announce=1
net.ipv4.conf.all.arp_announce=1
net.ipv4.conf.default.arp_ignore=2
net.ipv4.conf.all.arp_ignore=2
EOC
```

Verify (after reboot):

```bash
sysctl kernel.numa_balancing
ulimit -n
sysctl net.ipv4.conf.all.arp_ignore
```

Expected (measured): `kernel.numa_balancing = 0`; `arp_ignore = 2`; `ulimit -n` in a new login session is `1048576`.

---

<a id="s9"></a>

## 9. Configure the Docker GPU runtime

[↑ Back to TOC](#toc)

```bash
nvidia-ctk runtime configure --runtime=docker
systemctl restart docker
```

Verify:

```bash
cat /etc/docker/daemon.json
```

Expected (measured): an `"nvidia"` runtime is present, with path `nvidia-container-runtime`.

---

<a id="s10"></a>

## 10. Reboot and full verification

[↑ Back to TOC](#toc)

```bash
reboot
```

Verify each item after the reboot:

```bash
# 1. GPU driver
nvidia-smi -L
nvidia-smi | head -12
```

Expected (measured): 8× `NVIDIA B300 SXM6 PC`; `Driver Version: 580.178.04`, `CUDA Version: 13.0` (this is the maximum CUDA version the driver supports, not the Toolkit version); 275040MiB of memory per card, 1100W power cap.

```bash
# 2. CUDA Toolkit
export PATH=/usr/local/cuda/bin:$PATH      # after re-login, /etc/environment takes effect automatically
nvcc --version | tail -2
```

Expected (measured): `Cuda compilation tools, release 13.1, V13.1.115`.

```bash
# 3. Services
systemctl is-active nvidia-fabricmanager nvidia-dcgm docker
systemctl status nvidia-fabricmanager --no-pager | sed -n 1,5p
```

Expected (measured): all three are `active`; both Fabric Manager's `ExecStartPre` and `ExecStart` are `status=0/SUCCESS`.

```bash
# 4. Kernel modules
lsmod | grep -E 'nvidia_peermem|ib_umad|ib_uverbs'
cat /sys/module/nvidia_peermem/version
```

Expected (measured): all three modules are present; `nvidia_peermem` version is `580.178.04`.

```bash
# 5. NVLink / NVSwitch
nvidia-smi topo -m | head -10
nvidia-smi nvlink -s -i 0 | head -4
```

Expected (measured): any two GPUs show `NV18` between them; each card has 18 links, each at `53.125 GB/s`. GPU0/1 belong to NUMA0 (CPU 0-111), GPU4-7 to NUMA1 (CPU 112-223); each GPU and its paired NIC show `PXB`.

```bash
# 6. RDMA
ibv_devices | head -4
ibstat | grep -c 'State: Active'
ibdev2netdev | head -5
```

Expected (measured): `mlx5_*` devices are listed; the 4 entries that are `Active` (`Rate: 400`) in `ibstat` are the passed-through CX-7 management PFs (the NVSwitch management channel, used by FM / NVLSM, not workload NICs); the 16 RoCE VFs are DOWN by default and come Up after port configuration (out of scope for this document). `ibv_devices` prints one `libvmw_pvrdma-rdmav34.so` load warning — harmless.

```bash
# 7. DCGM
dcgmi discovery -l | head -3
```

Expected (measured): `8 GPUs found (Active).`

```bash
# 8. GPUs work inside Docker
docker run --rm --gpus all nvidia/cuda:13.0.0-base-ubuntu24.04 nvidia-smi -L
```

Expected (measured): 8 B300s are listed inside the container.

---

<a id="s11"></a>

## 11. Run the DCGM Exporter (container)

[↑ Back to TOC](#toc)

**Note**: the image tag format is `<exporter version>-<DCGM version>-<system>`. Pick the tag whose DCGM version matches the host: `4.4.2-4.7.0-ubuntu22.04` (the container ships its own DCGM 4.7.0 and runs in embedded mode, not depending on the host's `nvidia-dcgm` service).

```bash
docker run -d --name dcgm-exporter --restart unless-stopped \
  --gpus all --cap-add SYS_ADMIN -p 9400:9400 \
  nvcr.io/nvidia/k8s/dcgm-exporter:4.4.2-4.7.0-ubuntu22.04
```

- `--restart unless-stopped`: auto-restart after a reboot.
- `--cap-add SYS_ADMIN`: required to read some profiling metrics.
- Port 9400 serves the Prometheus metrics.

List the available tags (optional):

```bash
T=$(curl -s "https://nvcr.io/proxy_auth?scope=repository:nvidia/k8s/dcgm-exporter:pull" | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])')
curl -s -H "Authorization: Bearer $T" https://nvcr.io/v2/nvidia/k8s/dcgm-exporter/tags/list | python3 -c 'import sys,json;print([x for x in json.load(sys.stdin)["tags"] if x.startswith("4.")][-8:])'
```

Verify (right after startup the exporter is still initializing and metrics are 0 lines, so wait 10–15 seconds before checking; measured: 0 lines at 2 s after start, 152 lines at 23 s):

```bash
sleep 15
docker ps --format '{{.Names}} {{.Status}}'
curl -s localhost:9400/metrics | grep -c '^DCGM'
curl -s localhost:9400/metrics | grep '^DCGM_FI_DEV_GPU_TEMP' | head -2
```

Expected (measured): the container is `Up`; 152 metric lines in total; one temperature line per GPU, with `modelName="NVIDIA B300 SXM6 PC"` and `DCGM_FI_DRIVER_VERSION="580.178.04"`, about 28-29°C idle.

> The health check can be probed from the host: `curl -sf http://localhost:9400/metrics > /dev/null || echo "dcgm-exporter DOWN"` (put it in cron / monitoring alerts; with Prometheus, alert on `up{job="dcgm"} == 0`).

---

<a id="s12"></a>

## 12. Version inventory, ordering dependencies, and caveats

[↑ Back to TOC](#toc)

**Tested versions** (2026-10-03, rx-image-builder):

| Component | Version |
|---|---|
| OS / kernel | Ubuntu 24.04.5 / 6.8.0-146-generic |
| GPU | 8× B300 SXM6 (275040MiB per card, 1100W power cap), compute capability 10.3 (`sm_103`) |
| DOCA (`doca-roce`) | 2.9.3-0.2.2 (OFED 24.10-3.2.5) |
| GPU driver (`nvidia-open`, open-source kernel module) | 580.178.04 |
| CUDA Toolkit | 13.1.2 (nvcc 13.1.115) |
| Fabric Manager / `nvlink5` | 580.178.04 |
| Docker (`docker.io`) | 29.1.3 |
| `nvidia-container-toolkit` | 1.20.1 |
| DCGM | 4.7.0 (`datacenter-gpu-manager-4-cuda13`) |
| DCGM Exporter image | `nvcr.io/nvidia/k8s/dcgm-exporter:4.4.2-4.7.0-ubuntu22.04` |

**Ordering dependencies**

1. Kernel + DOCA must come before `nvidia-open` (the `nvidia-peermem` build needs MOFED's `Module.symvers`).
2. `nvidia-driver-pinning-580` must come before `nvidia-open`.
3. The Fabric Manager version must match the driver; install it after DOCA.
4. The drivers, `nvidia_peermem`, and the new kernel all only take effect after a reboot.

**Caveats**

1. **The commands in this document only apply to Ubuntu 24.04** (the repo paths are hardcoded).
2. **Kernel upgrades**:
   - `apt-get upgrade` does not install a new kernel (kernel meta-packages such as `linux-generic` are kept back), so it does not trigger a recompile; a new kernel comes from `apt upgrade` / `apt dist-upgrade`, or from security kernel updates auto-installed by `unattended-upgrades`.
   - When the new kernel's `linux-headers-<new>` package finishes configuring, the DKMS hooks automatically compile `mlnx-ofed-kernel` first and then the nvidia family of modules for the new kernel (`nvidia-peermem` needs MOFED's `Module.symvers`, so the order cannot be reversed); measured during a full package upgrade: SSH dropped for about 8 minutes (openssh is unpacked first and configured later, with the DKMS build right in between), so run upgrades inside `tmux` / `nohup`.
   - Before the reboot the system still runs the old kernel; after the reboot GRUB automatically picks the newest kernel. Do not purge `linux-headers-*` (needed both for recompiles and for rolling back to the old kernel).
3. **Firewall**: `:9400` is a port published by Docker with `-p`; Docker writes iptables directly, **bypassing UFW's** INPUT chain. To restrict sources, use the DO Cloud Firewall or bind the published address to an internal interface (`-p 10.x.x.x:9400:9400`).
4. **Secure Boot**: if enabled, the NVIDIA kernel modules must be signed or Secure Boot disabled.
5. **machine-id**: when creating a custom image from this machine, `/etc/machine-id` must be cleared at the end (`truncate -s 0 /etc/machine-id && rm -f /var/lib/dbus/machine-id`); otherwise every machine created from the image shares the same machine-id. **Do not reboot after clearing** (a reboot writes a new ID, defeating the purpose). It was not cleared when this document was executed.

---

<a id="s13"></a>

## 13. Common troubleshooting

[↑ Back to TOC](#toc)

- **`nvidia-smi` cannot reach the driver** (`couldn't communicate with the NVIDIA driver`):

  ```bash
  lsmod | grep nvidia            # should have nvidia, nvidia_uvm, etc.; if not, modprobe nvidia nvidia_uvm
  dkms status                    # every installed kernel should be installed (nvidia and mlnx-ofed-kernel)
  cat /var/lib/dkms/nvidia/<version>/<kernel>/x86_64/log/make.log   # look here for a build failure
  dmesg | grep -i nvidia | tail -20
  ```

  Common causes: DKMS build failure after a kernel upgrade (missing `build-essential` or `linux-headers`); Secure Boot enabled but the modules unsigned.

- **NVLink P2P not working / Fabric Manager misbehaving**: check `systemctl status nvidia-fabricmanager` (both `ExecStartPre` and `ExecStart` should be `status=0/SUCCESS`); the service brings up both FM and NVLSM — if either fails to come up, the NVLink configuration is incomplete; the Fabric Manager version must match the driver; in `nvidia-smi topo -m`, any two GPUs should show `NV18`.
- **GPU reset (`nvidia-smi -r`)**: first stop `nvidia-fabricmanager` (it holds handles on all GPUs); after the reset completes, the service must be restarted, otherwise NVLink on all 8 cards is unavailable.
- **Container `--gpus all` error**: confirm it is installed with `dpkg -l | grep nvidia-container-toolkit`; after changing the Docker configuration, apply it with `systemctl restart docker` (this stops all containers); first confirm the driver is healthy with `nvidia-smi` on the host.
- **dcgm-exporter metrics empty**: the exporter image in this document is in embedded mode (ships its own DCGM, not depending on the host's `nvidia-dcgm`); first check `docker logs dcgm-exporter` and `nvidia-smi` on the host, then `docker restart dcgm-exporter`; initialization takes a few seconds, so 0 lines right after startup is normal.
- **Insufficient disk space**: `df -h`; `docker system df`; `docker image prune -a` (without `--volumes`); `du -sh /var/lib/docker/containers/*/log*`.
