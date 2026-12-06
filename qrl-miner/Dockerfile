# QRL CPU miner (XMRig, rx/qrl). Runs on the desktop as a rootless Podman Quadlet
# (desktop-setup bazzite/steps/40-qrl-miner.sh), which pulls :latest daily.
#
# XMRig is pinned to a release AND its commit, so a moved tag or a compromised
# upstream branch can't reach the desktop through the weekly rebuild. To upgrade:
#   git ls-remote https://github.com/xmrig/xmrig.git 'refs/tags/v<ver>*'
# and bump both values below (use the ^{} line's commit if the tag is annotated).
ARG XMRIG_VERSION=v6.27.0
ARG XMRIG_COMMIT=be97bc8f864fdd94b1c336c8ee62136578f0b080

# ---- build stage: compilers and sources stay here ----
FROM alpine:latest AS build
ARG XMRIG_VERSION
ARG XMRIG_COMMIT

RUN apk add --no-cache git cmake build-base libuv-dev openssl-dev hwloc-dev linux-headers

RUN git clone --depth 1 --branch "$XMRIG_VERSION" https://github.com/xmrig/xmrig.git /xmrig \
 && test "$(git -C /xmrig rev-parse HEAD)" = "$XMRIG_COMMIT" \
 || { echo "XMRig $XMRIG_VERSION is not commit $XMRIG_COMMIT: refusing to build" >&2; exit 1; }

WORKDIR /xmrig/build
RUN cmake .. -DCMAKE_BUILD_TYPE=Release -DUSE_HUGE_PAGES=ON \
 && make -j"$(nproc)" \
 && strip xmrig

# ---- runtime stage: just the binary and its shared libraries ----
FROM alpine:latest

RUN apk add --no-cache libuv libssl3 libcrypto3 hwloc \
 && adduser -D -H -u 1000 -s /sbin/nologin miner

COPY --from=build /xmrig/build/xmrig /usr/local/bin/xmrig

ENV WALLET_ADDRESS=""
ENV MINING_POOL="qrl.herominers.com:1166"

# Non-root: XMRig needs no privileges (huge pages come from the host's vm.nr_hugepages pool)
USER miner
WORKDIR /tmp

CMD ["sh", "-c", "exec xmrig --donate-level 1 --tls -o \"$MINING_POOL\" -u \"$WALLET_ADDRESS\" -p x -k --cpu-priority 5 --algo rx/qrl"]
