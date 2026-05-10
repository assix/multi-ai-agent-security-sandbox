FROM ubuntu:latest

# Avoid interactive prompts during build
ENV DEBIAN_FRONTEND=noninteractive

# Update and install basic utilities
RUN apt-get update && apt-get install -y \
    curl \
    wget \
    git \
    python3 \
    python3-pip \
    bash \
    sudo \
    && rm -rf /var/lib/apt/lists/*

# Create a non-root user
RUN useradd -m sandboxuser

# Set working directory
WORKDIR /home/sandboxuser

# Switch to non-root user
USER sandboxuser

# Default command
CMD ["bash"]
