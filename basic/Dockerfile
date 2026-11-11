FROM debian:trixie

# NOTE on DRIVER_VERSION: this must be a version that NVIDIA still publishes
# in the debian13 CUDA apt repo *today* — old versions get pruned from the
# repo over time. 580.173.02 (what DOKS's own managed H100 image currently
# ships) has already been removed from the repo as of this writing; verify
# before you build:
#   apt-cache madison nvidia-kernel-open-dkms | head
# 590.48.01 is confirmed available and is the same driver already validated
# end-to-end on this org's B300 pipeline (it is a unified driver branch that
# supports Hopper/sm_90a as well as Blackwell/sm_103).
ARG DRIVER_VERSION=590.48.01
ARG TARGET_KERNEL=6.12.94+deb13-amd64
ARG TARGET_KERNEL_PKG_VER=6.12.94-1
ENV DRIVER_VERSION=${DRIVER_VERSION}
ENV TARGET_KERNEL=${TARGET_KERNEL}
ENV DEBIAN_FRONTEND=noninteractive

# ── System build tools ────────────────────────────────────────────────
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl gnupg kmod \
      build-essential dkms procps \
      pciutils && \
    rm -rf /var/lib/apt/lists/*

# ── Kernel headers (EXACTLY one kernel) ───────────────────────────────
# DKMS compiles for every kernel that has headers. Installing
# linux-headers-amd64 would pull a different/newer kernel and waste
# build time. Pin to the target kernel only.
RUN apt-get update && apt-get install -y --no-install-recommends \
      linux-headers-${TARGET_KERNEL}=${TARGET_KERNEL_PKG_VER} && \
    rm -rf /var/lib/apt/lists/*

# ── NVIDIA debian13 CUDA repository (GPG-verified) ────────────────────
# cuda-keyring ships both the GPG key and a sources.list entry.
# The SHA-256 checksum verification is optional (h200-image.md installs
# it directly without this step) — included here as defense-in-depth
# because the keyring is the trust anchor before any GPG signature
# can be checked. The SHA-256 value is hardcoded; if NVIDIA repackages
# the keyring (e.g. GPG key rotation) the build will fail. In that case
# download the new .deb, compute its sha256sum, and replace the value
# below. See experiences.md §6.3 for details.
ADD https://developer.download.nvidia.com/compute/cuda/repos/debian13/x86_64/cuda-keyring_1.1-1_all.deb /tmp/
RUN echo "d0d4ef986a44400f9db33c600ef33a985175e7cc63d805a10e1839c7a1e78f5f  /tmp/cuda-keyring_1.1-1_all.deb" \
      | sha256sum -c - && \
    dpkg -i /tmp/cuda-keyring_1.1-1_all.deb && \
    rm /tmp/cuda-keyring_1.1-1_all.deb && \
    apt-get update

# ── NVIDIA driver packages (compute-only minimal set) ─────────────────
# Every package explicitly pinned to DRIVER_VERSION-1 so apt can't resolve
# a transitive dependency to a newer driver release.
#
# libnvidia-pkcs11-openssl3 IS listed explicitly even though libcuda1's own
# Depends already pins it with a strict "=" constraint. Debian 13's apt ships
# the new "solver 3.0" resolver, which — at least as observed against this
# repo — can fail on that implicit dependency with a confusing conflict
# ("libcuda1 Depends libnvidia-pkcs11-openssl3 (= X) but Y is to be
# installed") even though X is available, apparently because it resolves
# not-yet-explicitly-requested transitive deps to the newest candidate before
# checking the pin. Requesting the package explicitly on the command line
# avoids that path. If you hit the same "Reached two conflicting decisions"
# error on some other transitive dependency, the fix is the same: add it
# to this list explicitly.
#
# Not included (and not needed on single-GPU H100 without NVLink/RDMA):
#   nvidia-fabricmanager  — NVSwitch fabric management
#   nvlsm                 — NVLink Subnet Manager
#   nvidia-imex           — RDMA memory pinning
#   libnvidia-nscq        — NVSwitch config/query (needed by any NVSwitch
#                           system, not just Blackwell — but H100 here has
#                           no NVSwitch, so it's irrelevant either way)
#   libnvidia-nvvm704     — extra NVVM runtime pulled in on the B300 build
#   infiniband-diags      — InfiniBand diagnostics
RUN apt-get install -y --no-install-recommends \
      nvidia-kernel-open-dkms=${DRIVER_VERSION}-1 \
      nvidia-kernel-support=${DRIVER_VERSION}-1 \
      libcuda1=${DRIVER_VERSION}-1 \
      libnvidia-ml1=${DRIVER_VERSION}-1 \
      libnvidia-cfg1=${DRIVER_VERSION}-1 \
      libnvidia-ptxjitcompiler1=${DRIVER_VERSION}-1 \
      libnvidia-pkcs11-openssl3=${DRIVER_VERSION}-1 \
      libnvidia-gpucomp=${DRIVER_VERSION}-1 \
      libnvidia-nvvm4=${DRIVER_VERSION}-1 \
      libnvidia-allocator1=${DRIVER_VERSION}-1 \
      libnvidia-api1=${DRIVER_VERSION}-1 \
      libnvidia-sandboxutils=${DRIVER_VERSION}-1 \
      nvidia-modprobe=${DRIVER_VERSION}-1 \
      nvidia-persistenced=${DRIVER_VERSION}-1 \
      firmware-nvidia-gsp=${DRIVER_VERSION}-1 \
      && rm -rf /var/lib/apt/lists/*

# ── Verify DKMS built modules for our target kernel ──────────────────
RUN ls -la /lib/modules/${TARGET_KERNEL}/updates/dkms/

# ── Stage firmware to a non-overlaid path ─────────────────────────────
# The operator mounts a hostPath at /lib/firmware in the running pod,
# which hides whatever the firmware package installed. Copy to
# /opt/nvidia-firmware so the entrypoint can publish at runtime.
RUN mkdir -p /opt/nvidia-firmware && \
    cp -r /lib/firmware/nvidia /opt/nvidia-firmware/

# ── Extract nvidia-smi without installing the display-stack metapackage ─
# nvidia-smi lives in nvidia-driver-cuda, which drags in X11/Wayland.
# Download the .deb, extract the binary, discard the rest.
RUN cd /tmp && \
    apt-get update && \
    apt-get download nvidia-driver-cuda=${DRIVER_VERSION}-1 && \
    dpkg-deb -x nvidia-driver-cuda_*.deb /tmp/ndc && \
    cp /tmp/ndc/usr/bin/nvidia-smi /usr/bin/ && \
    cp /tmp/ndc/usr/bin/nvidia-debugdump /usr/bin/ && \
    rm -rf /tmp/ndc /tmp/nvidia-driver-cuda_*.deb /var/lib/apt/lists/*

# ── Entrypoint ────────────────────────────────────────────────────────
COPY nvidia-driver /usr/local/bin/nvidia-driver
RUN chmod +x /usr/local/bin/nvidia-driver

# Prevent the container runtime from trying to load the driver inside
# the container — the driver runs on the host.
ENV NVIDIA_VISIBLE_DEVICES=void

ENTRYPOINT ["/usr/local/bin/nvidia-driver", "init"]
