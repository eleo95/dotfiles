FROM debian:trixie-slim

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    ca-certificates \
    curl \
    # build-essential \
    # python3 \
    # python-is-python3 \
    openssh-client \
    sudo \
    bash \
    xz-utils \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m -s /bin/bash devuser \
    && echo "devuser ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

USER devuser

ENV VOLTA_HOME="/home/devuser/.volta"
ENV PATH="$VOLTA_HOME/bin:$PATH"

ARG NODE_VERSION=22

RUN curl https://get.volta.sh  | bash \
    && volta install node@${NODE_VERSION} \
    && rm -rf /home/devuser/.volta/tmp /home/devuser/.volta/cache

# Opcional: Si usas pnpm o yarn, descomenta la siguiente línea en vez de usar corepack:
RUN volta install pnpm@latest

WORKDIR /workspace

CMD ["sleep", "infinity"]
