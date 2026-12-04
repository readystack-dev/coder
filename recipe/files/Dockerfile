# GENERATED L-009 hermetic build (--network=none, SBOM+SLSA-attestation-producing).
# Pinned bases from BASE_IMAGE_DIGESTS.lock; vendored Go tree + debs from Dockerfile.vendor.
FROM golang:1.26.11-bookworm@sha256:dc40a13b61304647ed7e5d581d246b86413dfc29d63c6d018310feb93cd98fc0 AS build_coder
WORKDIR /src
COPY vendored/coder-src/ .
ENV CGO_ENABLED=0 GOTOOLCHAIN=local GOWORK=off GOFLAGS="-mod=vendor -buildvcs=false" GOPROXY=off SOURCE_DATE_EPOCH=1796335276
RUN go build -trimpath -tags "embed ts_omit_aws ts_omit_bird ts_omit_tap ts_omit_kube" -ldflags='-s -w -X github.com/coder/coder/v2/buildinfo.tag=2.39.5 -X github.com/coder/coder/v2/buildinfo.agpl=true' -o /coder ./cmd/coder && /coder version && \
    { readelf -lW /coder | sed -n 's/.*Requesting program interpreter: \(.*\)]$/\1/p'; readelf -dW /coder | sed -n 's/.*Shared library: \[\(.*\)\]$/\1/p'; } > /coder.needs
# rs-probe: the HEALTHCHECK helper (standard library only, from the kit's rs-probe.go)
FROM golang:1.26.11-bookworm@sha256:dc40a13b61304647ed7e5d581d246b86413dfc29d63c6d018310feb93cd98fc0 AS build_rs_probe
WORKDIR /probe
COPY rs-probe.go main.go
COPY rs-probe.mod go.mod
ENV CGO_ENABLED=0 GOTOOLCHAIN=local GOFLAGS="-buildvcs=false" GOPROXY=off SOURCE_DATE_EPOCH=1796335276
RUN go build -trimpath -ldflags='-s -w' -o /rs-probe .
# the chiselled rootfs (vendored/chisel, cut by Dockerfile.vendor), the service user, the binaries
FROM ubuntu:24.04@sha256:261d8cb462e9e7dba34577fd5e443220b1d9cc650157958bbab4523a5c5124e2 AS rootfs
ARG SOURCE_DATE_EPOCH=1796335276
ADD vendored/chisel/rootfs.tar /rootfs/
RUN printf 'coder:x:999:999::/home/coder:/bin/sh\n' >> /rootfs/etc/passwd && printf 'coder:x:999:\n' >> /rootfs/etc/group && \
    mkdir -p /rootfs/home/coder && chown -R 999:999 /rootfs/home/coder
COPY --from=build_coder /coder /rootfs/usr/local/bin/coder
COPY --from=build_coder /coder.needs /tmp/needs/coder
COPY --from=build_rs_probe /rs-probe /rootfs/usr/local/bin/rs-probe
RUN chmod 755 /rootfs/usr/local/bin/coder /rootfs/usr/local/bin/rs-probe
RUN --mount=type=bind,source=vendored/chisel,target=/chisel set -eu; \
    for n in /tmp/needs/*; do while read -r lib; do [ -n "$lib" ] || continue; \
      case "$lib" in /*) [ -e "/rootfs$lib" ] ;; *) [ -n "$(find /rootfs/usr/lib /rootfs/usr/lib64 -name "$lib" 2>/dev/null | head -1)" ] ;; esac || \
      { echo "$(basename "$n") needs $lib, which the chiselled rootfs does not have: add its slice to runtime_base.slices" >&2; exit 1; }; \
    done < "$n"; done; rm -rf /tmp/needs; \
    [ -e /rootfs/etc/os-release ] || { echo "no /etc/os-release: base-files_release-info is missing" >&2; exit 1; }; \
    [ "$(grep -c '^Package: ' /rootfs/var/lib/dpkg/status)" = "$(wc -l < /chisel/packages.tsv)" ] || \
      { echo "/var/lib/dpkg/status does not list every package of vendored/chisel/packages.tsv" >&2; exit 1; }; \
    rm -rf /rootfs/var/log/dpkg.log /rootfs/var/log/alternatives.log /rootfs/var/log/apt /rootfs/var/cache/ldconfig/aux-cache /rootfs/var/cache/fontconfig
FROM scratch
ARG SOURCE_DATE_EPOCH=1796335276
COPY --from=rootfs /rootfs/ /
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin HOME=/home/coder CODER_HTTP_ADDRESS=0.0.0.0:3000 CODER_TELEMETRY_ENABLE=false
LABEL org.opencontainers.image.licenses="AGPL-3.0"
LABEL com.readystack.license.disclosure="This image includes Coder (https://github.com/coder/coder), Community edition, licensed under AGPL-3.0. The proprietary Coder Enterprise code (the upstream enterprise/ directory) has been REMOVED and is not present. Modifications: the build raises Go-module dependency versions in go.mod and go.sum to fixed, upstream-published releases (security updates; no Coder source file is edited); full diff of every upstream file the build changes at https://readystack.dev/source/coder/v2.39.5/coder-v2.39.5-readystack.patch. Operating-system packages come from Ubuntu's archive, unmodified. ReadyStack license holders have access to the image build recipe and patched-package manifest on request via contact@readystack.dev."
LABEL org.opencontainers.image.title="Coder"
LABEL org.opencontainers.image.description="Coder lets teams provision secure, remote development environments on demand. Users access consistent workspaces from any device, while administrators manage infrastructure via standard provisioning tools."
LABEL org.opencontainers.image.source="https://github.com/readystack-dev/coder"
LABEL org.opencontainers.image.version="v2.39.5-CE-ubuntu24.04-r3"
LABEL org.opencontainers.image.revision="f11d2a1a30658e891ababd741f48575c63f7eb6d"
LABEL readystack.upstream.source="https://github.com/coder/coder"
LABEL org.opencontainers.image.url="https://readystack.dev/products/coder"
LABEL org.opencontainers.image.documentation="https://github.com/readystack-dev/coder#readme"
LABEL org.opencontainers.image.authors="ReadyStack <contact@readystack.dev>"
LABEL org.opencontainers.image.vendor="ReadyStack.dev"
HEALTHCHECK --interval=5s --timeout=300s --start-period=60s \
  CMD /usr/local/bin/rs-probe http://127.0.0.1:3000/healthz || exit 1
USER coder
EXPOSE 3000
ENTRYPOINT ["coder", "server"]
