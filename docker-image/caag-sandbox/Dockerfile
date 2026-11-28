# syntax=docker/dockerfile:1
FROM --platform=linux/amd64 debian:bookworm-slim

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=en_US.UTF-8 \
    LC_ALL=en_US.UTF-8 \
    NVM_DIR=/usr/local/nvm \
    PATH=/usr/local/nvm/current/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

# Layer 1 + Layer 2: Aliyun Gen2 MicroVM required system packages & general CLI/build tooling
# Keep apt-get functional as required by Aliyun Gen2 MicroVM template specification.
RUN apt-get update && apt-get install -y --no-install-recommends \
      systemd \
      openssh-server \
      sudo \
      chrony \
      fuse3 \
      iptables \
      ca-certificates \
      gnupg \
      locales \
      tzdata \
      procps \
      iproute2 \
      dnsutils \
      netcat-openbsd \
      bash \
      curl \
      wget \
      git \
      openssh-client \
      jq \
      ripgrep \
      fd-find \
      fzf \
      tree \
      less \
      vim-tiny \
      zip \
      unzip \
      tar \
      gzip \
      xz-utils \
      zstd \
      patch \
      diffutils \
      file \
      sqlite3 \
      build-essential \
      pkg-config \
      libstdc++6 \
      python3 \
      python3-pip \
      python3-venv \
    && sed -i 's/^# *en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen \
    && locale-gen \
    && ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
    && echo "Asia/Shanghai" > /etc/timezone \
    && ln -sfn /usr/bin/fdfind /usr/local/bin/fd \
    && rm -rf /var/lib/apt/lists/*

# Layer 2b: yq v4.54.3
ARG YQ_VERSION=v4.54.3
RUN curl -fsSL "https://github.com/mikefarah/yq/releases/download/${YQ_VERSION}/yq_linux_amd64" -o /usr/local/bin/yq \
    && chmod 0755 /usr/local/bin/yq

# Layer 3: nvm + latest Node.js + pnpm/tsx/typescript (usable in both interactive and non-interactive shells)
ARG NVM_VERSION=v0.41.0
ARG PI_CODING_AGENT_VERSION=1.7.0
RUN mkdir -p "${NVM_DIR}" \
    && PROFILE=/dev/null curl -fsSL "https://raw.githubusercontent.com/nvm-sh/nvm/${NVM_VERSION}/install.sh" | bash \
    && bash -c 'set -euo pipefail; source "${NVM_DIR}/nvm.sh"; nvm install node; nvm alias default node; NODE_ROOT=$(dirname "$(dirname "$(nvm which default)")"); ln -sfn "$NODE_ROOT" "${NVM_DIR}/current"' \
    && printf 'export NVM_DIR=%s\n[ -s "%s/nvm.sh" ] && . "%s/nvm.sh"\n[ -s "%s/bash_completion" ] && . "%s/bash_completion"\n' "${NVM_DIR}" "${NVM_DIR}" "${NVM_DIR}" "${NVM_DIR}" "${NVM_DIR}" > /etc/profile.d/nvm.sh \
    && chmod 0644 /etc/profile.d/nvm.sh \
    && npm install -g pnpm tsx typescript "@earendil-works/pi-coding-agent@${PI_CODING_AGENT_VERSION}" \
    && npm cache clean --force

# Layer 4: uv + common Python data/office/OSS packages
ARG UV_VERSION=0.13.10
RUN curl -fsSL "https://github.com/astral-sh/uv/releases/download/${UV_VERSION}/uv-x86_64-unknown-linux-gnu.tar.gz" -o /tmp/uv.tar.gz \
    && tar -xzf /tmp/uv.tar.gz --strip-components=1 -C /usr/local/bin \
    && chmod 0755 /usr/local/bin/uv /usr/local/bin/uvx \
    && rm -f /tmp/uv.tar.gz \
    && uv pip install --system --break-system-packages --no-cache \
         requests httpx pydantic pandas openpyxl pyyaml python-docx pypdf pillow alibabacloud-oss-v2

# Layer 5: Non-root sandbox user + workspace + rivet-dev/sandbox-agent + preinstalled agents
ARG SANDBOX_AGENT_VERSION=0.5.7
ENV XDG_DATA_HOME=/opt/sandbox-agent/share
RUN useradd -m -s /bin/bash sandbox \
    && echo "sandbox ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/sandbox \
    && chmod 0440 /etc/sudoers.d/sandbox \
    && echo "user ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/e2b-user \
    && chmod 0440 /etc/sudoers.d/e2b-user \
    && visudo -cf /etc/sudoers.d/sandbox \
    && visudo -cf /etc/sudoers.d/e2b-user \
    && mkdir -p /workspace /opt/sandbox-agent/share /home/sandbox/.local/share /etc/skel/.local/share \
    && chown sandbox:sandbox /workspace \
    && chmod 0777 /workspace \
    && curl -fsSL "https://releases.rivet.dev/sandbox-agent/${SANDBOX_AGENT_VERSION}/binaries/sandbox-agent-x86_64-unknown-linux-musl" -o /usr/local/bin/sandbox-agent \
    && chmod 0755 /usr/local/bin/sandbox-agent \
    && sandbox-agent install-agent --all \
    && chmod -R a+rX /opt/sandbox-agent \
    && mkdir -p /root/.local/share /home/sandbox/.local/share /etc/skel/.local/share \
    && if [ -d /opt/sandbox-agent/share/sandbox-agent ]; then \
         ln -sfn /opt/sandbox-agent/share/sandbox-agent /home/sandbox/.local/share/sandbox-agent; \
         ln -sfn /opt/sandbox-agent/share/sandbox-agent /root/.local/share/sandbox-agent; \
         ln -sfn /opt/sandbox-agent/share/sandbox-agent /etc/skel/.local/share/sandbox-agent; \
       fi \
    && chown -R sandbox:sandbox /home/sandbox/.local

# Layer 6: ossutil v2 + rclone
ARG OSSUTIL_VERSION=2.4.1
ARG RCLONE_REL=v1.76.0
RUN curl -fsSL "https://gosspublic.alicdn.com/ossutil/v2/${OSSUTIL_VERSION}/ossutil-${OSSUTIL_VERSION}-linux-amd64.zip" -o /tmp/ossutil.zip \
    && unzip -q /tmp/ossutil.zip -d /tmp/ossutil_extract \
    && install -m 0755 "/tmp/ossutil_extract/ossutil-${OSSUTIL_VERSION}-linux-amd64/ossutil" /usr/local/bin/ossutil \
    && rm -rf /tmp/ossutil.zip /tmp/ossutil_extract \
    && curl -fsSL "https://github.com/rclone/rclone/releases/download/${RCLONE_REL}/rclone-${RCLONE_REL}-linux-amd64.deb" -o /tmp/rclone.deb \
    && dpkg -i /tmp/rclone.deb \
    && rm -f /tmp/rclone.deb

# Build-time toolchain verification
RUN node --version \
    && npm --version \
    && pnpm --version \
    && tsx --version \
    && tsc --version \
    && bash -lc 'source /etc/profile.d/nvm.sh && nvm --version' \
    && python3 --version \
    && pip3 --version \
    && uv --version \
    && python3 -c 'import pandas, openpyxl, httpx, pydantic, yaml, docx, pypdf, PIL, alibabacloud_oss_v2' \
    && git --version \
    && rg --version \
    && fd --version \
    && jq --version \
    && yq --version \
    && ossutil version \
    && rclone version \
    && sandbox-agent --version \
    && pi --version \
    && ls -la /opt/sandbox-agent/share

WORKDIR /workspace
