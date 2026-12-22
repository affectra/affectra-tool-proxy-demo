# affectra-tool-proxy in enforce mode, as its own user, with tool-proxy.yaml baked in: enforce mode refuses
# a config not owned by root (ADR 0059 §3), and a bind mount keeps the host's owner.
#
# The `dist` stage downloads the release. To use tarballs you already have instead, replace the
# stage (the sums below still apply; for a tool proxy you built yourself, change them):
#   docker buildx build --load --build-context dist=<dir with the tarball> -t tool-proxy-demo-tool-proxy tool-proxy
#   docker compose up -d --no-build tool-proxy notes
ARG TOOL_PROXY_VERSION=0.7.0

FROM debian:bookworm-slim@sha256:e67eeead736ff7bbe258ef088bff683635c561b1fcfefad0806c1df4ab49ce0e AS fetch
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl && rm -rf /var/lib/apt/lists/*

FROM fetch AS dist
ARG TOOL_PROXY_VERSION
ARG TARGETARCH
ARG TOOL_PROXY_BASE_URL=https://packages.affectra.eu/releases/tool-proxy
WORKDIR /
RUN curl -fsSLO "$TOOL_PROXY_BASE_URL/$TOOL_PROXY_VERSION/affectra-tool-proxy_${TOOL_PROXY_VERSION}_linux_${TARGETARCH}.tar.gz"

FROM debian:bookworm-slim@sha256:e67eeead736ff7bbe258ef088bff683635c561b1fcfefad0806c1df4ab49ce0e
ARG TOOL_PROXY_VERSION
ARG TARGETARCH
# From the release's SHA256SUMS. A bump changes TOOL_PROXY_VERSION and both sums.
ARG TOOL_PROXY_SHA256_amd64=b7a85bfed535e739bf4840fbd7a07d9c1b798b5f07b2544d3f1bf6104951bb92
ARG TOOL_PROXY_SHA256_arm64=e787b988051754889caac13d249a3969a368e43122fa341050d59e5e6473c4e0
COPY --from=dist /affectra-tool-proxy_${TOOL_PROXY_VERSION}_linux_${TARGETARCH}.tar.gz /tmp/tool-proxy.tar.gz
# caller.sha256: the agent's token's hash, written by ./demo up (a file, so a new token rebuilds this layer)
COPY tool-proxy.yaml.tmpl caller.sha256 /tmp/
RUN set -e; \
    TOOL_PROXY_TOKEN_SHA256=$(cat /tmp/caller.sha256); \
    case "$TARGETARCH" in amd64) want=$TOOL_PROXY_SHA256_amd64;; arm64) want=$TOOL_PROXY_SHA256_arm64;; *) echo "no tool proxy for $TARGETARCH" >&2; exit 1;; esac; \
    echo "$want  /tmp/tool-proxy.tar.gz" | sha256sum -c -; \
    tar -xzf /tmp/tool-proxy.tar.gz -C /tmp --strip-components=1; \
    install -m 0755 /tmp/affectra-tool-proxy /usr/local/bin/affectra-tool-proxy; \
    echo "$TOOL_PROXY_TOKEN_SHA256" | grep -Eqx '[0-9a-f]{64}' || { echo "no caller token hash: run ./demo up" >&2; exit 1; }; \
    install -d -m 0755 /etc/affectra; \
    sed "s/\${TOOL_PROXY_TOKEN_SHA256}/$TOOL_PROXY_TOKEN_SHA256/" /tmp/tool-proxy.yaml.tmpl > /etc/affectra/tool-proxy.yaml; \
    chmod 0644 /etc/affectra/tool-proxy.yaml; \
    useradd --system --user-group --no-create-home --shell /usr/sbin/nologin affectra-tool-proxy; \
    install -d -m 0755 /var/lib/affectra; \
    install -d -m 0700 -o affectra-tool-proxy -g affectra-tool-proxy /var/lib/affectra/tool-proxy; \
    rm -rf /tmp/*
USER affectra-tool-proxy
ENTRYPOINT ["affectra-tool-proxy"]
CMD ["--listen", "127.0.0.1:8765"]
