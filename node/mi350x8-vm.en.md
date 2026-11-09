# MI350X×8 VM User Guide

> **Audience**: Users who can only log into the Guest VM (SSH / cloud console, no host access).
> **Contents**: What hardware you actually get, how each resource is delivered to the VM, preinstalled software and version notes, and common misconceptions.
> **How to read**: §1 spec at a glance (1 min) → §2 boot self-check (1 min) → §3 using each resource (read as needed) → §4 software versions → §5 quick reference.
> The data in this document is based on real measurements on a machine of the same template; the software stack evolves with each image generation, so **take the output of commands on your machine as the source of truth**. Items marked ⚠️ are inferences and do not affect functional use.

## Contents

1. [What You Get](#1-what-you-get)
2. [Boot Self-Check](#2-boot-self-check)
3. [Using Each Resource](#3-using-each-resource)
4. [Preinstalled Software and Version Notes](#4-preinstalled-software-and-version-notes)
5. [Quick Reference: Device Identification and Common Misconceptions](#5-quick-reference-device-identification-and-common-misconceptions)

---

## 1. What You Get

The MI350X×8 VM you get runs on KVM, but the core resources — **the 8 GPUs and all 400G RDMA NICs — are delivered as real hardware (passthrough)**, with performance close to bare metal; the elastic resources — disks, management NICs — are standard paravirtualized devices (virtio). The design principle in one sentence: **the data plane (GPUs, RDMA) uses passthrough for performance, the management plane (disks, management NICs) uses virtio for elasticity, and the two are physically separated.**

| Resource | What you see in the guest | Delivery method | What it means for you |
|---|---|---|---|
| CPU | 192 vCPUs, 2 NUMA nodes | Hardware virtualization | Place threads according to the GPU's NUMA node (3.1) |
| Memory | ~1.9 TiB usable (2 TiB allocated) | Hardware virtualization | Nothing to configure |
| GPU ×8 | Real MI350X cards (model reports MI350X VF), 308.9 GB HBM per card | **SR-IOV VF passthrough** | Near bare metal; full-card compute and HBM exclusively yours (3.2) |
| GPU interconnect | xGMI full mesh between any pair of cards | xGMI (not a PCIe device) | No extra management service to maintain (3.3) |
| RDMA NICs ×8 | 8 RDMA devices of 400 Gb/s each (one per GPU) | **SR-IOV VF passthrough** | ROCm peer-direct available; ports need configuration before use (3.4) |
| Disks ×3 | 2T system disk / config disk / 40T scratch | **virtio-blk** | 40T unmounted by default, no redundancy (3.5) |
| Management NICs ×2 | eth0 (public) / eth1 (internal) | **virtio (vhost)** | For SSH / management plane, separated from the data plane (3.6) |
| Console | Virtual GPU works, with a display | Emulation platform | Cloud console / serial both work (3.6) |
| IOMMU | Not visible (device nodes are empty) | Protection handled on the host | Nothing to configure (3.7) |

---

## 2. Boot Self-Check

Run this pass before you start work to confirm the machine is healthy (all root commands, about 30 seconds):

| Item | Command | Healthy standard |
|---|---|---|
| 8 cards and driver | `rocm-smi` | 8× MI350X VF, no errors at the top |
| GPU interconnect | `amd-smi xgmi --link-status` | All 8×8 links Up |
| RDMA devices | `ibv_devices` | 8 devices visible (one-to-one with the 8 DSC VFs) |
| Rail ports | `ip -br link \| grep -E '^eth[2-9]'` | 8 visible; DOWN before configuration is normal, should be UP after |
| Data disk | `lsblk` | vdc present; vdc1 mounted when in use |

If any item falls short, do not start work yet — keep the output of the corresponding command for troubleshooting.

---

## 3. Using Each Resource

Devices on this machine are delivered in three ways, and each resource below is one of the three:

- **Passthrough**: the host hands real physical hardware to the VM; you install the vendor driver and use it directly. Performance is close to bare metal; the host no longer uses the device, and the VM cannot be live-migrated.
- **SR-IOV VF passthrough**: device firmware carves multiple "sub-functions" (VFs) out of a physical card; each VF is real hardware (independent queues, BARs, IOMMU isolation) with performance close to the whole card. The parent card (PF) stays on the host for management. Both the GPUs and the RDMA NICs on this machine are delivered this way.
- **Paravirtualized virtio**: standardized "software devices"; the guest driver cooperates with a software backend on the host; what crosses the VM boundary is commands, and data is zero-copy; this kind of disk / NIC can be migrated, snapshotted, and resized.

Each section includes a **Host-side view (for reference)** paragraph, based on real measurements from the same-template host — no verification needed, just understand the mechanism.

### 3.1 CPU and Memory

**Bottom line: 192 vCPUs, 2 NUMA nodes, ~1.9 TiB of usable memory; the only point to note is NUMA affinity.**

- Topology is 2×96 (the guest does not expose SMT). The NUMA correspondence between CPUs and GPUs is fixed: **GPU0-3 ↔ node0 (CPU 0-95), GPU4-7 ↔ node1 (CPU 96-191)**.
- **To do**: use `numactl` to pin training processes to the NUMA node of the GPUs they use; cross-NUMA access to memory and PCIe devices is significantly slower.
- Host-side view (for reference): the host is a dual-socket EPYC 9575F server with **128 physical cores / 256 logical threads and 3.0 TiB of memory** in total, most of which is allocated to this VM — **192 vCPUs** (node-level affinity: vCPU 0-95 can run on all 128 logical threads of node0, vCPU 96-191 on node1, not a per-core one-to-one pin) and **2 TiB of memory** (pre-reserved by the host as 1G hugepages, strictly bound to the two NUMA nodes, avoiding the overhead of on-demand page faults); the remaining ~1.0 TiB of memory serves the host OS and management services.

### 3.2 GPU (SR-IOV VF Passthrough)

**Bottom line: 8 MI350X cards (308.9 GB HBM per card, 2471 GB in total), performance close to bare metal; what the guest gets is one SR-IOV VF per card — full compute and full HBM, exclusively owned by this VM.**

- Confirm it is a real card: `lspci` reports `1002:75b0` (VF device ID; the PF is `1002:75a0`), `rocm-smi` reports the real card model **AMD Instinct MI350X VF** with 308.9 GB HBM; the 512 GB BAR maps HBM directly. The driver, power, and firmware state are all managed by the amdgpu driver in the guest.
- "VF" ≠ vGPU / software emulation: it is an SR-IOV partition of real hardware, with independent DMA queues, BARs, and IOMMU isolation. The host currently carves out only 1 VF per card, and all 8 cards in the machine go to this VM, so that VF gets the full card's HBM; the card hardware supports up to 8 VFs, but the platform does not sell the partitioned form (⚠️ inferred from host data).
- VF passthrough **preserves the xGMI full mesh** (any pair of cards fully connected, all 8×8 Up) — this is the core value of a training instance.
- AMD's intra-device partitioning (compute/HBM partitioning, similar to NVIDIA MIG) is a host-side control plane capability and is not operable inside the guest; the current form is "one card, one VF, exclusive ownership of the whole card".
- Host-side view (for reference): the PFs of the 8 cards are bound to the `gim` driver (AMD GPU IOV module) on the host, which creates the VFs and then binds each VF to `vfio-pci` to hand to the VM; the host does not install amdgpu/ROCm at all (no /dev/kfd, all GPU compute is on your side). The PF stays on the host, retaining control-plane capabilities such as VF lifecycle, full-card reset, and compute/HBM partitioning.
- **Notes**:
  1. The 32 GT/s ×16 reported by the guest is only the reported value of the link segment the card hangs off (including the emulation platform's configuration value) — **not evidence of end-to-end link health** (link speed/width degradation is only visible from the host side);
  2. The "VF" in the model string does not affect use: compute, HBM, and interconnect are all at real-card scale (5.2, item 3).

### 3.3 xGMI (GPU Interconnect)

**Bottom line: xGMI is the "crossbar" between GPUs, not a PCIe device — it never appears in `lspci`, which is normal. Unlike the NVIDIA B300 template (which requires a Fabric Manager service), xGMI is established natively by hardware/firmware and used directly by the amdgpu driver and RCCL —** there is no standalone management service, and you do not need to keep any daemon alive**.**

| Check | Command | Healthy standard |
|---|---|---|
| Full-mesh interconnect | `amd-smi xgmi --link-status` | All 8×8 links Up |
| Card status | `rocm-smi` | 8 cards online, temperature/power normal |

- Host-side view (for reference): xGMI link status on the host is managed by the `gim` module and can be checked with `amd-smi xgmi` (no standalone package); the host has no GPU userspace stack, so while this 8-card VM is running, all compute and interconnect are on your side.
- Interconnect capability is built into the amdgpu driver and ROCm stack and is matched to the driver version — **do not replace one side on its own** (4).

### 3.4 RDMA Rail Network (VF Passthrough)

**Bottom line: 8 Pensando DSC VFs (one per GPU), 400 Gb/s RoCE, ROCm peer-direct (the counterpart of GPUDirect RDMA) is available. Unlike the B300 template:** the 8 ports ship DOWN, with no preconfigured workload settings; they must be configured per the platform rail method before use**.**

- `ibv_devices` shows 8 RDMA devices in total, one-to-one with the 8 DSC VFs.
- Each DSC VF is paired with the GPU in the same cluster: in the guest, each GPU and its own 400GbE port hang off the same virtual switch, replicating the physical cabling.
- Peer-direct (the NIC's DMA reads HBM directly, bypassing CPU memory) is natively supported by the amdgpu + ionic stack, with no extra module like nvidia_peermem needed; once the ports are configured and UP, RCCL across nodes works out of the box.
- Verification: `ip -br link` (UP), `ibv_devinfo` (state/speed), and cross-node perftest (`ib_write_bw`) pair tests.
- Host-side view (for reference): each cluster's DSC is a 400GbE smart NIC (Pensando Pollara); the PF (`1dd8:1002`) stays on the host and is managed by the `ionic` driver (host eth4-eth11, used for node access and VF management); firmware creates 1 VF per card (the count is determined by firmware), and the 8 VFs are passed through one by one. The NIC firmware version can be checked in the guest with `ethtool -i`.

### 3.5 Disks (Paravirtualized virtio-blk)

**Bottom line: 3 virtio-blk disks — 2T system disk (mounted), config disk (boot-time initialization), 40T scratch data disk (unmounted by default, no redundancy); storage IO is relayed through CPU memory, with no GPU passthrough zero-copy path.**

| Disk | Capacity | Purpose | What you need to do |
|---|---|---|---|
| vda | 2T | System disk (ext4 `/`) | Already mounted, nothing |
| vdb | ~0.5 MB | cloud-init config disk | Used for boot-time initialization, nothing |
| vdc | 40T | Scratch data disk (vdc1, ext4) | **mount it before use**; do not keep important data only here |

- Why the disks are not NVMe passthrough: migration, snapshots, capacity elasticity, and multi-tenant metering all require the disk backend to be under platform control; 192-queue virtio-blk has high concurrency, and its overhead is a small fraction on millisecond-class storage.
- Host-side view (for reference): the host has 8 NVMe SSDs in total (7.68 TB each) — 2 form a RAID1, carrying the host OS and this VM's 2T system disk (redundant); 6 form a RAID0 (41.9 TB), carrying the 40T scratch (no redundancy, no hot spare). QEMU's virtio-blk uses volumes carved out of the arrays as its backend; the guest only sees standard block devices and cannot tell which RAID is underneath.
- So **the system disk has redundancy, but the 40T scratch does not**: scratch is positioned as the instance's temporary disk, and **important data must be backed up separately**.
- The storage IO path is "storage → CPU memory → HBM" (virtio disks have no path directly addressable by the GPU) — **when planning checkpoint / dataset IO, design expectations around "relayed through CPU memory"**.

### 3.6 Management NICs and Console

**Bottom line: eth0 (public) / eth1 (internal) are virtio (vhost) NICs, carrying control plane traffic such as SSH and cloud metadata, physically separated from the 400G rail data plane; the virtual GPU (virtio-gpu) works and provides a console display.**

- For troubleshooting, the cloud console display can be used directly; the serial console is also available.
- Host-side view (for reference): behind eth0/eth1 there are no real physical ports; they are QEMU vhost backends (96 queues per port) attached to the host's virtual network; the 400G rail and the management network are two completely separate paths.

### 3.7 Virtualization Boundary: IOMMU

**Bottom line: there is no IOMMU device node in the guest — this is by design, not a missing configuration. DMA isolation for passthrough devices is done by the host's IOMMU: each device can only touch the memory allocated to this VM, and the guest is the beneficiary.**

- Host-side view (for reference): the host has AMD IOMMU enabled; the 16 passthrough devices (8 GPU VFs + 8 DSC VFs) each sit in an independent IOMMU group (measured 264 groups in total on the host; each GPU PF/VF exclusively occupies its own group); the hypervisor builds I/O page tables for this VM — device DMA can only land in this VM's memory, and any out-of-bounds access is intercepted immediately.
- No IOMMU configuration is needed (or possible) inside the guest.
- Two implications: no nested passthrough (passing a device through one more layer); features that depend on full address translation inside the guest (GPU passthrough storage paths, etc.) are correspondingly limited.

---

## 4. Preinstalled Software and Version Notes

**Bottom line: this is a ready-to-train stack — the GPU driver, ROCm toolchain, and RDMA stack are all preinstalled; your job is to verify, not to install.**

| Layer | Preinstalled content | What you need to know |
|---|---|---|
| OS / kernel | Ubuntu 24.04 LTS (measured 24.04.5 on this machine); linux-generic kernel series; DKMS | The kernel uses the linux-generic series (the `macsec` module the RDMA stack depends on exists only in that series). **If a live `apt upgrade` brings a new kernel, it triggers a DKMS rebuild (ofed → ionic / amdgpu, order preconfigured) and SSH may be interrupted for a few minutes — run it inside tmux/nohup** |
| GPU driver | amdgpu kernel driver (DKMS) + ROCm userspace, installed as a unit via amdgpu-install (31.40 series) | The amdgpu driver and ROCm runtime are version-matched; **upgrades must be done as a whole via amdgpu-install — do not hand-swap individual packages**. Versions evolve with the image generation (measured 6.19.14 on this machine) — **treat your `cat /sys/module/amdgpu/version` as the source of truth** |
| GPU system | ROCm 7.14 (runtime, libraries such as rocBLAS/RCCL, amd-smi / rocm-smi) | The ROCm/HIP runtime bundled with a framework must not exceed what the driver supports; the interconnect (xGMI) is natively managed by the driver + RCCL, with no fabricmanager counterpart (3.3) |
| Network / RDMA | DOCA 2.9.3 (`doca-roce`, the RoCE foundation): libibverbs/librdmacm + perftest; ionic driver (DKMS) + libionic1 (Pensando DSC) | Both ionic and amdgpu are DKMS and are automatically recompiled on kernel update. DOCA is pinned at 2.9.3 (3.x has compatibility issues, ⚠️ per the script author). **Workload configuration for DSC ports is not preconfigured; configure them per 3.4 before use** |
| Storage | ext4 | The 40T scratch is unmounted by default (3.5) |
| Observability | amd-smi / rocm-smi | Use these two tools (plus `dmesg`) for GPU monitoring and diagnostics; no standalone metrics-export service is preinstalled — external monitoring must be built on top of their output |
| Container runtime | Not preinstalled | Install it yourself when needed (e.g. Docker); GPU containers must mount the `/dev/kfd` and `/dev/dri` devices into the container |

**Three version numbers side by side** (check this first when troubleshooting "ROCm / driver version mismatch"-type errors):

| Number | Command | Meaning |
|---|---|---|
| amdgpu kernel driver (e.g. 6.19.14) | `cat /sys/module/amdgpu/version` | The driver itself (kernel module, compiled with the kernel via DKMS) |
| ROCm runtime (e.g. 7.14) | `rocm-smi` header / `rocminfo` | The userspace toolchain; the ROCm runtime bundled with a framework must be matched to it |
| ionic driver (e.g. 25.12.15.001) | `modinfo ionic \| grep version` | The DSC NIC kernel module, likewise compiled with the kernel via DKMS |

---

## 5. Quick Reference: Device Identification and Common Misconceptions

### 5.1 Is the Device Real Hardware or Software?

In one sentence: **is the "other side" of the device a piece of software (a QEMU backend) or a piece of silicon (a real card)?** The hardest evidence is firmware readability.

| Criterion | virtio | Passthrough |
|---|---|---|
| vendor:device | `1af4:*` | `1002` (AMD GPU) / `1dd8` (AMD Pensando) |
| lspci model | "Red Hat, Inc. Virtio 1.0 ..." | Real AMD/ATI / Pensando model |
| Link speed | 2.5 GT/s ×1 (synthetic) | Reported value (not end-to-end evidence) |
| Firmware | Not visible | Card model, HBM capacity, and NIC firmware are readable (rocm-smi / ethtool) |
| Driver | virtio_blk / virtio_net | amdgpu / ionic |
| Disk-side clues | `lsblk` MODEL empty, ROTA=1 | Real model, ROTA=0 |

### 5.2 Common Misconceptions

| # | If you assume | In reality |
|---|---|---|
| 1 | No IOMMU in the guest = no DMA protection | Protection is done by the host's IOMMU; the guest is the beneficiary (3.7) |
| 2 | Can't find the GPU interconnect in lspci = no interconnect | xGMI is not a PCIe device; check it with `amd-smi xgmi` (3.3) |
| 3 | A model with "VF" (MI350X VF) = vGPU / software emulation | It is an SR-IOV partition of real hardware; compute and HBM are at real-card scale (3.2) |
| 4 | `sriov_*` not found = the card does not support SR-IOV | The VF itself does not expose that attribute, and PF capabilities may not be exposed either — it cannot be inferred backwards (3.2) |
| 5 | 32 GT/s ×16 in the guest = healthy link | Only the reported value of that segment (including the emulation platform's configuration value); link speed/width degradation is only visible from the host side (3.2) |
| 6 | eth2-eth9 DOWN = the NIC is broken | It simply has no workload configuration; it should be UP after configuration (3.4) |
| 7 | The 8 DSC ports are ordinary workload NICs | They are the GPU data plane (one-to-one with the 8 cards); workload traffic goes over eth0/eth1 (3.4) |
| 8 | The 40T scratch is a redundant disk | Host-side RAID0 has no redundancy; important data must be backed up separately (3.5) |
| 9 | `lsblk` ROTA=1 / MODEL empty = a mechanical disk | That is the first clue it is a virtual disk (3.5) |
| 10 | xGMI needs a Fabric Manager service, like NVSwitch | AMD's interconnect has no standalone management service; amdgpu + RCCL support it natively (3.3) |
| 11 | This VM can be live-migrated | An instance with 16 passthrough devices is not offered by the platform for migration scenarios (⚠️ inferred) |

---
