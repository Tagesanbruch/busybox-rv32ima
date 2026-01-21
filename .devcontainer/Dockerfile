FROM mcr.microsoft.com/devcontainers/base:ubuntu-22.04

# 1. 安装编译 BusyBox 所需的基础工具
# bc: 编译内核/busybox 需要
# libncurses-dev: make menuconfig 需要
# qemu-user: 用于后续在 x86 机器上测试运行 riscv32 程序
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get -y install --no-install-recommends \
    build-essential \
    wget \
    bzip2 \
    cpio \
    unzip \
    rsync \
    bc \
    libncurses-dev \
    qemu-user \
    file \
    && apt-get clean -y && rm -rf /var/lib/apt/lists/*

# 2. 下载并配置 Bootlin riscv32-linux-glibc 工具链 (Bleeding Edge 版本，支持较新标准)
ENV TOOLCHAIN_URL="https://toolchains.bootlin.com/downloads/releases/toolchains/riscv32/tarballs/riscv32--glibc--bleeding-edge-2024.02-1.tar.bz2"
ENV TOOLCHAIN_PATH="/opt/riscv32-toolchain"

RUN mkdir -p ${TOOLCHAIN_PATH} \
    && wget -qO- ${TOOLCHAIN_URL} | tar -xj -C ${TOOLCHAIN_PATH} --strip-components=1

# 3. 将工具链加入环境变量 PATH
ENV PATH="${TOOLCHAIN_PATH}/bin:${PATH}"

# 验证安装 (可选)
RUN riscv32-linux-gcc --version