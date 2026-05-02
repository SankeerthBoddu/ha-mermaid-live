ARG MERMAID_LIVE_EDITOR_IMAGE=ghcr.io/mermaid-js/mermaid-live-editor:latest
ARG BUILD_FROM=ghcr.io/hassio-addons/base/amd64:18.2.1
# hadolint ignore=DL3006
FROM ${MERMAID_LIVE_EDITOR_IMAGE} AS mermaid-live-editor

# hadolint ignore=DL3006
FROM ${BUILD_FROM}

ARG MERMAID_LIVE_EDITOR_IMAGE

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# hadolint ignore=DL3018
RUN apk add --no-cache \
    curl \
    nginx

COPY --from=mermaid-live-editor /usr/share/nginx/html /opt/mermaid-live

COPY rootfs /

RUN chmod a+x /etc/s6-overlay/s6-rc.d/mermaid-live/run

HEALTHCHECK \
    CMD curl --fail http://127.0.0.1:3000/health || exit 1

ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION

LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version=${BUILD_VERSION} \
    maintainer="Sankeerth Boddu <https://github.com/sankeerthboddu>" \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="Home Assistant Community Add-ons" \
    org.opencontainers.image.authors="Sankeerth Boddu <https://github.com/sankeerthboddu>" \
    org.opencontainers.image.base.name="${MERMAID_LIVE_EDITOR_IMAGE}" \
    org.opencontainers.image.url="https://github.com/sankeerthboddu/ha-mermaid-live" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="https://github.com/sankeerthboddu/ha-mermaid-live/blob/main/README.md" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.version=${BUILD_VERSION}
