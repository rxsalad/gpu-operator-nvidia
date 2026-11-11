FROM debian:trixie

ARG DRIVER_VERSION=590.48.01
ARG TARGET_KERNEL=6.12.94+deb13-amd64
ARG TARGET_KERNEL_PKG_VER=6.12.94-1
# nvlsm is versioned independently of the driver (NVLink Subnet Manager, needed
# by nvidia-fabricmanager-start.sh on NVL5+). Pin it so builds are reproducible.
ARG NVLSM_VERSION=2025.10.12-1
ENV DRIVER_VERSION=${DRIVER_VERSION}
ENV TARGET_KERNEL=${TARGET_KERNEL}
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl gnupg kmod libelf-dev pkg-config \
      build-essential dkms procps \
      pciutils infiniband-diags && \
    rm -rf /var/lib/apt/lists/*

# Install ONLY the headers for the target kernel (not linux-headers-amd64,
# which pulls a different/newer kernel and triggers DKMS to build for it too).
RUN apt-get update && apt-get install -y --no-install-recommends \
      linux-headers-${TARGET_KERNEL}=${TARGET_KERNEL_PKG_VER} && \
    rm -rf /var/lib/apt/lists/*

# NVIDIA's debian13 cuda repo is signed by a different key than debian12
# ("Kitmaker (Debian 13 Trixie)") whose self-signature is SHA-256, so Debian 13's
# apt accepts it. The old debian12 key is SHA1-self-signed, which trixie rejects
# as of 2026-02-01 — that is why earlier revisions of this image needed
# [trusted=yes]. GPG verification is enforced again here.
#
# cuda-keyring ships both the keyring and a signed-by sources.list entry, so
# installing it configures the repo. Pin the .deb by checksum: it is the trust
# anchor and is necessarily fetched before any signature can be checked.
ADD https://developer.download.nvidia.com/compute/cuda/repos/debian13/x86_64/cuda-keyring_1.1-1_all.deb /tmp/
RUN echo "d0d4ef986a44400f9db33c600ef33a985175e7cc63d805a10e1839c7a1e78f5f  /tmp/cuda-keyring_1.1-1_all.deb" \
      | sha256sum -c - && \
    dpkg -i /tmp/cuda-keyring_1.1-1_all.deb && \
    rm /tmp/cuda-keyring_1.1-1_all.deb && \
    apt-get update

# Compute-only minimal set, every package explicitly pinned to 590.48.01-1.
# Avoids the nvidia-driver / nvidia-driver-libs metapackages (display stack)
# and avoids apt's solver pulling newer 595.x versions for transitive deps.
# Note: the Debian "nvidia-smi" package is just a doc stub — the actual smi
# binary is in nvidia-driver-cuda, which has a wide display-stack dep chain.
# We extract the binary directly below instead of installing that package.
#
# nvidia-kernel-support must be pinned explicitly even though nothing here names
# it directly: nvidia-kernel-open-dkms PreDepends on the virtual package
# nvidia-installer-cleanup, which nvidia-kernel-support provides. Left unpinned,
# apt resolves that to the newest provider (610.x), which then Depends on a
# matching nvidia-modprobe and collides with the pins below.
RUN apt-get install -y --no-install-recommends \
      nvidia-kernel-open-dkms=${DRIVER_VERSION}-1 \
      nvidia-kernel-support=${DRIVER_VERSION}-1 \
      libcuda1=${DRIVER_VERSION}-1 \
      libnvidia-ml1=${DRIVER_VERSION}-1 \
      libnvidia-cfg1=${DRIVER_VERSION}-1 \
      libnvidia-nscq=${DRIVER_VERSION}-1 \
      libnvidia-pkcs11-openssl3=${DRIVER_VERSION}-1 \
      libnvidia-ptxjitcompiler1=${DRIVER_VERSION}-1 \
      libnvidia-gpucomp=${DRIVER_VERSION}-1 \
      libnvidia-nvvm4=${DRIVER_VERSION}-1 \
      libnvidia-nvvm704=${DRIVER_VERSION}-1 \
      libnvidia-allocator1=${DRIVER_VERSION}-1 \
      libnvidia-api1=${DRIVER_VERSION}-1 \
      libnvidia-sandboxutils=${DRIVER_VERSION}-1 \
      nvidia-modprobe=${DRIVER_VERSION}-1 \
      nvidia-persistenced=${DRIVER_VERSION}-1 \
      nvidia-fabricmanager=${DRIVER_VERSION}-1 \
      nvidia-imex=${DRIVER_VERSION}-1 \
      firmware-nvidia-gsp=${DRIVER_VERSION}-1 \
      nvlsm=${NVLSM_VERSION} \
      && rm -rf /var/lib/apt/lists/*

# Verify the kernel module got built for our target kernel by the dkms postinst.
# (nvidia-kernel-open-dkms's postinst runs `dkms install -m nvidia -v <ver>`
# against every kernel for which headers are present in /lib/modules.)
RUN ls -la /lib/modules/${TARGET_KERNEL}/updates/dkms/

# Stage firmware files to a non-overlaid path. The operator mounts a
# hostPath at /lib/firmware in the running pod, which hides whatever the
# firmware-nvidia-gsp package installed there. Copy to /opt/nvidia-firmware
# so the entrypoint can publish into the operator's mount at runtime.
RUN mkdir -p /opt/nvidia-firmware && \
    cp -r /lib/firmware/nvidia /opt/nvidia-firmware/

# Extract nvidia-smi (and nvidia-debugdump) from nvidia-driver-cuda without
# installing the package (which would drag in the display stack dep chain).
RUN cd /tmp && \
    apt-get update && \
    apt-get download nvidia-driver-cuda=${DRIVER_VERSION}-1 && \
    dpkg-deb -x nvidia-driver-cuda_*.deb /tmp/ndc && \
    cp /tmp/ndc/usr/bin/nvidia-smi /usr/bin/ && \
    cp /tmp/ndc/usr/bin/nvidia-debugdump /usr/bin/ && \
    rm -rf /tmp/ndc /tmp/nvidia-driver-cuda_*.deb /var/lib/apt/lists/*

COPY nvidia-driver /usr/local/bin/nvidia-driver
RUN chmod +x /usr/local/bin/nvidia-driver

ENV NVIDIA_VISIBLE_DEVICES=void

ENTRYPOINT ["/usr/local/bin/nvidia-driver", "init"]