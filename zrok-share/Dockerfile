ARG BUILD_FROM
# hadolint ignore=DL3006
FROM $BUILD_FROM

# Build arguments for version info
ARG BUILD_VERSION
ENV ADDON_VERSION=${BUILD_VERSION:-unknown}

# zrok release to install. The version is pinned on purpose: "latest" once
# silently switched from v1 to the incompatible v2.
# When updating, change the version and both checksums (sha256 of the .tar.gz).
ARG ZROK_VERSION=2.0.12
ARG ZROK_SHA256_AMD64=36ef9f8637ca241d50a9af5055e6625cca66dea58ee4b77863ace6638c8e9302
ARG ZROK_SHA256_ARM64=49f5cce01198f3eeec3b207b0ad24b97b0bffd226957b682df4e2bbdbb669f37

# ==============================================================================
# zrok Share Add-on for Home Assistant
#
# This add-on uses the following open source components:
# - zrok: Apache License 2.0, Copyright 2019 NetFoundry, Inc.
# - OpenZiti: Apache License 2.0, Copyright NetFoundry, Inc.
#
# For complete license information, see:
# https://github.com/ralf-dev16/hass-zrok/blob/main/THIRD-PARTY-NOTICES.md
# ==============================================================================

# Set shell with pipefail for better error handling
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Install dependencies and zrok
# Note: Using Debian-based images which have native glibc support.
# This resolves compatibility issues with zrok binaries (fcntl64 symbol).
# hadolint ignore=DL3008
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
    curl \
    jq \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/* \
    && ARCH="$(uname -m)" \
    && case "$ARCH" in \
        x86_64) ZROK_ARCH="amd64"; ZROK_SHA256="${ZROK_SHA256_AMD64}" ;; \
        aarch64) ZROK_ARCH="arm64"; ZROK_SHA256="${ZROK_SHA256_ARM64}" ;; \
        *) echo "Unsupported architecture: $ARCH" && exit 1 ;; \
    esac \
    && echo "Downloading zrok ${ZROK_VERSION} for ${ZROK_ARCH}..." \
    && curl -fsSL --retry 3 -o /tmp/zrok.tar.gz \
        "https://github.com/openziti/zrok/releases/download/v${ZROK_VERSION}/zrok_${ZROK_VERSION}_linux_${ZROK_ARCH}.tar.gz" \
    && echo "${ZROK_SHA256}  /tmp/zrok.tar.gz" | sha256sum -c - \
    && tar -xzf /tmp/zrok.tar.gz -C /usr/local/bin/ --no-same-owner zrok2 \
    && chmod 0755 /usr/local/bin/zrok2 \
    && rm -f /tmp/zrok.tar.gz \
    && zrok2 version

# Copy startup script
COPY run.sh /
RUN chmod a+x /run.sh

# Labels
LABEL \
    io.hass.name="zrok Share" \
    io.hass.description="Secure remote access via zrok zero-trust networking" \
    io.hass.type="addon" \
    io.hass.version="${BUILD_VERSION}" \
    io.hass.arch="${BUILD_ARCH}"

# Start script
CMD ["/run.sh"]
