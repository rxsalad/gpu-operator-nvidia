# H200×1 Ubuntu 24.04 Image Build Guide

> Goal: On an H200×1 Droplet with only Ubuntu 24.04 and the GPU already passed through, install the NVIDIA open driver (580 series), CUDA Toolkit 13.0, Docker + GPU container support, DCGM 4.x, and dcgm-exporter (container), and complete the installation and verification.
> Test machine: `rx-image-builder` (134.199.198.17), Ubuntu 24.04.4, kernel 6.8.0-124-generic, a single H200 SXM 141GB passed through to the VM as **whole-device (PF) passthrough**, 24 cores / 235 GiB; executed and verified step by step on 2026-09-17/18, key conclusions re-confirmed on 2026-09-30.
> Version choices: driver pinned to the 580 series (measured 580.178.04), CUDA Toolkit 13.0, DCGM `datacenter-gpu-manager-4-cuda13` (measured 4.7.0), dcgm-exporter runs as a Docker container listening on `:9400`. Single-GPU machine: no DOCA, no Fabric Manager, no NVSwitch, no RoCE configuration.
> Everything in this guide runs as root; commands can be copied as-is.

<a id="toc"></a>

## Table of Contents

- [0. Pre-installation checks](#s0)
- [1. Add the CUDA repository](#s1)
- [2. Install Docker](#s2)
- [3. Install the driver, CUDA Toolkit, and container toolkit](#s3)
- [4. Configure CUDA environment variables](#s4)
- [5. Install DCGM](#s5)
- [6. Configure Docker log rotation](#s6)
- [7. Reboot](#s7)
- [8. Full verification](#s8)
- [9. Run dcgm-exporter (container)](#s9)
- [10. End-to-end inference test (optional)](#s10)
- [11. Version inventory, ordering dependencies, and notes](#s11)
- [12. Common troubleshooting](#s12)

---

<a id="s0"></a>

## 0. Pre-installation checks

[↑ Back to TOC](#toc)

```bash
cat /etc/os-release | head -4
uname -r
lspci -nnk | grep -iE 'vga|3d|display' | grep -i nvidia
dpkg -l | grep -cE 'nvidia|cuda'
curl -sI -m5 https://developer.download.nvidia.com | head -1
```

Expected (measured):

- The system is `Ubuntu 24.04.4 LTS`, kernel `6.8.0-124-generic`.
- `lspci` shows `83:00.0 3D controller [0302]: NVIDIA Corporation GH100 [H200 SXM 141GB] [10de:2335] (rev a1)`, `Kernel modules: nvidiafb`, and no `Kernel driver in use` yet (driver not installed).
- The count of existing nvidia/cuda packages is `0` (typical for a fresh Cloud Image; if any are present, clean them up first as described at the end of this section).
- The NVIDIA download site is reachable (a 404 on the root path is normal — it just confirms the network is up).

> **The GPU is a whole-device passthrough (PF), not an SR-IOV VF**: the `lspci` line `83:00.0 ... [10de:2335]` is the physical device ID (PF function 0); inside the VM the full 143771MiB of memory and the complete NVLink link controllers are visible. NVIDIA data center GPUs do not offer SR-IOV (vGPU is a separate proprietary software stack); `VFIO` is just the kernel's passthrough mechanism and has nothing to do with SR-IOV VFs.

If existing packages are present (count is not 0), clean them up first:

```bash
pkg=$(dpkg -l | grep -E "cuda|nvidia" | awk '{print $2}')
apt-get remove --purge -y ${pkg}
```

A fresh Cloud Image usually has no preinstalled CUDA/NVIDIA, so this step is typically a no-op.

---

<a id="s1"></a>

## 1. Add the CUDA repository

[↑ Back to TOC](#toc)

**Note**: `cuda-keyring` contains no programs — it writes only three things: the CUDA repository source, the GPG key, and the repository priority (600).

```bash
# fully non-interactive, so apt never stops waiting for confirmation
export DEBIAN_FRONTEND=noninteractive

wget -q https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
dpkg -i cuda-keyring_1.1-1_all.deb
apt-get update
```

> The version `1.1-1` is NVIDIA's release tag for this keyring package, unrelated to the CUDA version or the driver version. The directory keeps only the current version, so it is safe to hard-code as long as NVIDIA does not publish a new one.

Verify:

```bash
ls /etc/apt/sources.list.d/ | grep -i cuda
apt-cache policy nvidia-open | head -4
```

Expected: `cuda-ubuntu2404-x86_64.list` is present; `nvidia-open` has a candidate version (both 580.x and 615.x are in the repository; which one gets installed is decided by the pin in the next step).

---

<a id="s2"></a>

## 2. Install Docker

[↑ Back to TOC](#toc)

**Note**: use `docker.io` from the official Ubuntu repository; the service starts automatically after installation, no manual `systemctl start docker` needed.

```bash
apt-get install -y docker.io
```

After installation the service starts automatically; no manual `systemctl start docker` needed.

Verify:

```bash
docker --version
systemctl is-active docker      # active
```

---

<a id="s3"></a>

## 3. Install the driver, CUDA Toolkit, and container toolkit

[↑ Back to TOC](#toc)

**Notes**

- `nvidia-driver-pinning-580` does not install any driver; it only writes an APT pin file that sets the priority of driver-related packages whose version starts with `580` to 1000 (higher than the CUDA repository's 600), so no version numbers are needed in the subsequent commands, and `apt upgrade` will not jump across driver major versions. **It must be installed before `nvidia-open`.**
- The pin covers only the driver itself, companion tools, the `cuda-drivers`/`nvidia-open` metapackages, and multi-GPU components such as fabricmanager; `nvidia-driver` (proprietary) and `nvidia-headless-open` are **not** in the pin — installing them directly would pull 615, which would be inconsistent with the already-installed 580 user-space libraries. Do not install them on this machine.
- `nvidia-open` installs the open-source kernel module driver (the H200 is a Turing-or-newer architecture, so the open module applies). **DKMS completes the compilation automatically during this apt install**, which takes a few minutes; **no manual `dkms build` is needed**.

  Mechanism: `nvidia-open` depends on the DKMS package `nvidia-dkms-580-open` (which carries the driver source and build scripts); when apt reaches the package's configure stage, postinst invokes dkms, which performs an out-of-tree build for every installed kernel that has `linux-headers-*`, using that kernel's own build system (headers + Makefile, i.e. `make -C /lib/modules/<kernel>/build`), and installs the `.ko` into the corresponding kernel's module directory. DKMS also leaves a hook at `/etc/kernel/header_postinst.d/dkms`, so when new header packages are installed later, the module is automatically rebuilt for the new kernel (see note 4 in step 11).
- `cuda-toolkit-13-0` provides `nvcc`, libraries, and headers. The highest CUDA supported by driver 580 is 13.0 (the `CUDA Version: 13.0` shown by `nvidia-smi` is the highest version the driver supports, not the Toolkit version).
- `nvidia-container-toolkit` lets containers use the GPU (`--gpus all`); the host driver is mounted into the container automatically, so no driver is needed inside the container.

```bash
apt-get install -y nvidia-driver-pinning-580
apt-get install -y nvidia-open cuda-toolkit-13-0 nvidia-container-toolkit
```

Verify (the driver is not loaded yet at this point; check only the installation and the DKMS compilation result):

```bash
dkms status | grep nvidia
apt-cache policy nvidia-open | head -3
```

Expected (measured):

```
nvidia/580.178.04, 6.8.0-124-generic, x86_64: installed
nvidia-open:
  Installed: 580.178.04-1ubuntu1
  Candidate: 580.178.04-1ubuntu1
```

Scrolling further down in `apt-cache policy nvidia-open`, the 580 version scores 1000 (raised by the pin) and 615.x scores 600, confirming the pin is in effect.

---

<a id="s4"></a>

## 4. Configure CUDA environment variables

[↑ Back to TOC](#toc)

**Note**: `/etc/environment` does not expand variables (`$PATH` is not resolved), so full paths must be written explicitly — that is why this is a whole-line overwrite rather than an append.

```bash
# /etc/environment does not expand variables, so full paths are written here (see the note above)
echo 'PATH=/usr/local/cuda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin' > /etc/environment
```

Verify:

```bash
cat /etc/environment
```

Expected: a single `PATH=...` line starting with `/usr/local/cuda/bin:`. It takes effect in new login sessions after a reboot (in the current session you can run `export PATH=/usr/local/cuda/bin:$PATH`).

---

<a id="s5"></a>

## 5. Install DCGM

[↑ Back to TOC](#toc)

**Note**: DCGM 4.x is packaged per CUDA major version; for CUDA 13 use `datacenter-gpu-manager-4-cuda13` (measured 4.7.0). It is pure user-space and requires no reboot. **Do not use the older 3.x package** `datacenter-gpu-manager`: its `dcgmi diag` reports `Detected unsupported Cuda version` (it does not recognize CUDA 13 — unrelated to the open-source driver).

```bash
# uninstall the old 3.x version first if it is present (a no-op on a fresh system)
apt-get remove --purge -y datacenter-gpu-manager

apt-get install -y --install-recommends datacenter-gpu-manager-4-cuda13
systemctl enable nvidia-dcgm
```

Verify (functional checks with `discovery`/`diag` are done after the reboot, see step 8):

```bash
dcgmi --version                    # 4.7.0
systemctl is-enabled nvidia-dcgm   # enabled
```

---

<a id="s6"></a>

## 6. Configure Docker log rotation

[↑ Back to TOC](#toc)

**Note**: container logs grow without bound by default; long-running vLLM and dcgm-exporter can consume a lot of disk, so configure a per-container cap of 10MB × 3 files (30MB maximum). This only applies to **newly created containers**, so do it before starting any container. `systemctl restart docker` stops running containers — there are none yet at this point, so it is safe.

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

Verify:

```bash
docker info | grep -i 'logging driver'   # json-file
systemctl is-active docker               # active
```

---

<a id="s7"></a>

## 7. Reboot

[↑ Back to TOC](#toc)

```bash
reboot
```

**Compilation and loading are two separate things**: during the apt install in step 3, DKMS already compiled the module automatically (the `.ko` is already in the module directory), but the running kernel **does not automatically load** a newly compiled module. The reboot is the "loading" step — it loads `nvidia` and binds the PCI device, and only then is the driver usable; the DCGM service also only truly works at this point.

> Strictly speaking, the image build can skip this reboot: the compiled `.ko` is already in the image, and a new Droplet created from the image loads it directly at first boot (no compilation). But it is recommended to reboot first and run the full step 8 verification before creating the image.

---

<a id="s8"></a>

## 8. Full verification

[↑ Back to TOC](#toc)

After the reboot, run each item in turn (each has a measured expected output):

```bash
# 1. Driver
nvidia-smi -L
nvidia-smi | head -6
```

Expected (measured): `GPU 0: NVIDIA H200 (UUID: GPU-6ac5a736-...)`; header shows `Driver Version: 580.178.04`, `CUDA Version: 13.0` (the highest version the driver supports, not the Toolkit version); memory `143771MiB`, power limit `700W`; `Persistence-M On` (`nvidia-persistenced` runs resident automatically after installation); `Volatile Uncorr. ECC 0` (no memory ECC errors, normal).

```bash
# 2. PCI binding and kernel modules
lspci -nnk -s 83:00.0 | grep 'Kernel driver'
lsmod | grep nvidia
```

Expected: `Kernel driver in use: nvidia`; `nvidia`, `nvidia_uvm`, `nvidia_modeset`, `nvidia_drm` all present. (If `ecc` appears in the list, that is the kernel's generic ECC library module, unrelated to memory ECC — check `nvidia-smi` for memory ECC.)

```bash
# 3. CUDA Toolkit (in a new login, /etc/environment is already in effect)
nvcc --version | tail -2
```

Expected: `Cuda compilation tools, release 13.0, V13.0.88`.

```bash
# 4. Services
systemctl is-active docker nvidia-dcgm nvidia-persistenced
```

All three are `active`.

```bash
# 5. Docker GPU passthrough
docker run --rm --gpus all nvidia/cuda:12.8.0-base-ubi9 nvidia-smi -L
```

Expected: `GPU 0: NVIDIA H200` (the driver version is determined by the host, independent of the container image's CUDA runtime version).

> `nvidia/cuda:13.0-base` is not published on Docker Hub; any `nvidia/cuda` base image works for the passthrough verification.
> `--gpus all` does not require changing Docker's default runtime to nvidia (it works in testing even with Default Runtime as `runc`); you only need `nvidia-ctk runtime configure --runtime=docker` followed by `systemctl restart docker` if you want to use `--runtime=nvidia`.

```bash
# 6. DCGM
dcgmi discovery -l | head -3
dcgmi diag -r 1
dcgmi nvlink -s
```

Expected: `1 GPU found (Active)`; diag results `software: Pass`, `GPU0: Pass`; all 18 NVLink links `U`.

> The 18 `U`s are the state of the GPU's local NVLink link controllers: a single-GPU VM has no peer GPU and no passed-through NVSwitch, so the links are Up but no actual NVLink traffic occurs.

---

<a id="s9"></a>

## 9. Run dcgm-exporter (container)

[↑ Back to TOC](#toc)

**Notes**

- The exporter by default reads DCGM data from the **host** (the nv-hostengine on `localhost:5555`), so `--network host` is required, and the host's `nvidia-dcgm` must be running.
- It listens on `*:9400` (verified with `ss -tlnp` on the builder). UFW is disabled by default, so any source that can reach the host can read the metrics; in production, restrict the sources (see the notes in step 11).
- The `:latest` tag used for this demo is not recommended for production; pin a versioned tag.

```bash
docker run -d --name dcgm-exporter \
  --gpus all \
  --network host \
  --restart unless-stopped \
  nvcr.io/nvidia/k8s/dcgm-exporter:latest
```

Verify (the exporter takes a few seconds to initialize — wait before checking):

```bash
sleep 10
docker ps --format '{{.Names}} {{.Status}}'
curl -s localhost:9400/metrics | grep -c '^DCGM_FI'
curl -s localhost:9400/metrics | grep '^DCGM_FI_DEV_GPU_TEMP'
```

Expected (measured): the container is `Up`; dozens of `DCGM_FI` metrics; the temperature metric carries labels such as `modelName="NVIDIA H200"`, `hostname=...`, so Prometheus can query directly and group by labels.

> The container has no `curl`/`wget` (in testing: `executable file not found`), so **do not** use curl for `--health-cmd`. Do the health check on the host:
>
> ```bash
> curl -sf http://localhost:9400/metrics > /dev/null || echo "dcgm-exporter DOWN"
> ```
>
> Put it in cron / a systemd timer / a monitoring alert; if you have Prometheus, you can alert on `up{job="dcgm"} == 0`.

---

<a id="s10"></a>

## 10. End-to-end inference test (optional)

[↑ Back to TOC](#toc)

Download the model (~15.27 GiB) into the `hf-models` volume, and run vLLM to verify the full "GPU + container + inference" chain.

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

Single GPU, `--tensor-parallel-size 1`. The first run waits for the model download (duration depends on bandwidth); model loading takes about 14 seconds.

Verify:

```bash
docker logs vllm-test 2>&1 | grep -E 'Model loading took|Application startup complete'
curl -sf http://localhost:8000/health && echo " vLLM OK"
curl http://localhost:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"Qwen/Qwen3-8B","prompt":"中国的首都是哪里？","max_tokens":64}'
```

Expected (measured): log `Model loading took 15.27 GiB memory and 13.83 seconds`; the inference endpoint returns a normal answer; during the run `nvidia-smi` shows about 132 GB of memory (vLLM pre-reserves the KV cache according to `gpu_memory_utilization`, not the size of the weights), about 124W of power, and about 42°C.

> Add a container-level health check for vLLM: `--health-cmd "curl -sf http://localhost:8000/health || exit 1"` (requires `curl` in the image; confirm first with `docker exec vllm-test curl --version`; if it is missing, probe with python3 urllib). Docker does not automatically restart a container on unhealthy (`--restart` only reacts to process exit); the health state is used for observation and alerting only.

---

<a id="s11"></a>

## 11. Version inventory, ordering dependencies, and notes

[↑ Back to TOC](#toc)

**Measured versions** (2026-09-17/18, rx-image-builder):

| Component | Version |
|---|---|
| OS / kernel | Ubuntu 24.04.4 / 6.8.0-124-generic |
| GPU | H200 SXM 141GB (143771MiB), PCIe Gen5 x16, compute capability 9.0 (`sm_90`) |
| GPU driver (`nvidia-open`, open-source kernel module) | 580.178.04 |
| CUDA Toolkit | 13.0 (nvcc V13.0.88) |
| Docker (`docker.io`) | Ubuntu repository default version |
| `nvidia-container-toolkit` | Repository default version |
| DCGM | 4.7.0 (`datacenter-gpu-manager-4-cuda13`) |
| dcgm-exporter image | `nvcr.io/nvidia/k8s/dcgm-exporter:latest` (pin a versioned tag for production) |

**Ordering dependencies**

1. `cuda-keyring` before all NVIDIA packages.
2. `nvidia-driver-pinning-580` before `nvidia-open`.
3. The Docker log rotation configuration (`daemon.json`) before starting containers (only affects newly created containers).
4. The driver only takes effect after a reboot (or is loaded at first boot of a new Droplet created from the image).
5. dcgm-exporter depends on the host's `nvidia-dcgm` service (connects to `localhost:5555` under `--network host`).

**Notes**

1. **Do not install `nvidia-driver` / `nvidia-headless-open`**: they are not in the 580 pin; installing them directly would pull 615, which would be inconsistent with the already-installed 580 user-space libraries and DCGM.
2. **PyTorch / vLLM wheels or images ship with their own CUDA runtime** and typically do not depend on the system Toolkit version; if you truly need `nvcc` from 12.x, you can install `cuda-toolkit-12-x` side by side with 13.0 — no downgrade needed.
3. **Firewall**: UFW is disabled by default, and `:9400` listens on all interfaces. Ports published by Docker with `-p` (such as vLLM's 8000) are written to iptables directly by Docker, **bypassing UFW's** INPUT chain; only containers with `--network host` are subject to UFW. To restrict sources, use DO Cloud Firewall, or bind the published address to an internal interface (`-p 10.x.x.x:8000:8000`).
4. **Kernel upgrades**:
   - `apt-get upgrade` does not install a new kernel (kernel metapackages such as `linux-generic` are kept back), so it does not trigger a rebuild; a new kernel comes from `apt upgrade` / `apt dist-upgrade`, or from `unattended-upgrades` auto-installing security kernel updates (6.8.0-142 on the builder was installed the latter way).
   - When the `linux-headers-<new>` package for the new kernel finishes configuration, the DKMS hook automatically rebuilds the nvidia module for the new kernel (a few minutes); during a full-package upgrade, SSH was actually interrupted for about 8 minutes (openssh is unpacked early but configured later, and the DKMS compilation happens right in between) — run the upgrade inside `tmux` / `nohup`.
   - Before the reboot the system is still running the old kernel; after the reboot GRUB automatically selects the latest kernel; do not clean up `linux-headers-*` (both the rebuild and rolling back to the old kernel need them).
5. **Secure Boot**: if enabled, the NVIDIA kernel modules must be signed or secure boot must be turned off.

---

<a id="s12"></a>

## 12. Common troubleshooting

[↑ Back to TOC](#toc)

- **`nvidia-smi` cannot reach the driver** (`couldn't communicate with the NVIDIA driver`):

  ```bash
  lsmod | grep nvidia            # expect nvidia, nvidia_uvm, etc.; if missing, modprobe nvidia nvidia_uvm
  dkms status                    # after a kernel upgrade, this kernel should be installed
  cat /var/lib/dkms/nvidia/<version>/<kernel>/x86_64/log/make.log   # check here for build failures
  dmesg | grep -i nvidia | tail -20
  ```

  Common causes: DKMS build failure after a kernel upgrade (missing `build-essential` or `linux-headers`); Secure Boot enabled but the module is unsigned.

- **Container `--gpus all` errors**: run `dpkg -l | grep nvidia-container-toolkit` to confirm it is installed; if you changed the Docker configuration, `systemctl restart docker` is required for it to take effect (this stops all containers); first verify the driver is healthy with the host's `nvidia-smi`.
- **dcgm-exporter metrics are empty**: `systemctl status nvidia-dcgm`; `systemctl restart nvidia-dcgm`; `dcgmi discovery -l` should list the GPU — no output means DCGM cannot communicate.
- **Out of disk space**: `df -h`; `docker system df`; `docker image prune -a` (without `--volumes`); `du -sh /var/lib/docker/containers/*/log*` (log rotation is already configured in step 6; new container logs are capped at 30MB).
