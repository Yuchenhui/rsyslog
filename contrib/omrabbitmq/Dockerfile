# Build patched omrabbitmq.so using Alpine's abuild system.
# This ensures we get the exact same build environment as the official package.
#
# Build (from repo root):
#   docker build -f contrib/omrabbitmq/Dockerfile -t rsyslog:8.2410-omrabbitmq-batch .

# ---- Stage 1: Build using Alpine abuild ----
FROM alpine:3.21 AS builder

# Install abuild and basic tools
RUN apk add --no-cache \
    alpine-sdk sudo abuild \
    gcc musl-dev make autoconf automake libtool pkgconf \
    rabbitmq-c-dev \
    zlib-dev \
    libestr-dev \
    libfastjson-dev \
    util-linux-dev \
    linux-headers \
    gnutls-dev \
    curl-dev \
    libgcrypt-dev \
    protobuf-c-dev \
    snappy-dev \
    bsd-compat-headers \
    flex bison \
    py3-docutils

WORKDIR /src
COPY . /src/

RUN autoreconf -fi \
    && ./configure \
        --prefix=/usr \
        --enable-omrabbitmq \
        --disable-testbench \
        --disable-imdiag \
        --disable-generate-man-pages \
        --disable-omkafka \
        --disable-imkafka \
    && make -j$(nproc) -C compat \
    && make -j$(nproc) -C runtime \
    && make -j$(nproc) -C grammar \
    && make -j$(nproc) -C contrib/omrabbitmq \
    && ls -la contrib/omrabbitmq/.libs/omrabbitmq.so

# ---- Stage 2: Production ----
FROM registry.jzxtseccorp.com/rsyslog:8.2410-omrabbitmq-alpine

COPY --from=builder /src/contrib/omrabbitmq/.libs/omrabbitmq.so /usr/lib/rsyslog/omrabbitmq.so
