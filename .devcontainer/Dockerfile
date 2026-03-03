# 使用官方 GCC 镜像作为基础
FROM gcc:latest

# 安装一些你可能需要的额外工具（比如 cmake）
RUN apt-get update && apt-get install -y \
    cmake \
    gdb \
    && rm -rf /var/lib/apt/lists/*

# 设置容器内的工作目录
WORKDIR /workspace