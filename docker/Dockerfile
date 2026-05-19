FROM debian:12-slim AS builder

ARG QUAST_VERSION=5.3.0
ARG QUAST_TAG=quast_5.3.0
ARG QUAST_SHA256=ac9dba03ef9d0a51d7a9e2c56826104e78f340f6263a3ad393648442debc74ec
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl \
            build-essential \
            python3 \
            python-is-python3 \
            python3-matplotlib \
            perl \
            zlib1g-dev \
            bzip2 \
            gzip \
            tar; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /opt

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/ablab/quast/releases/download/${QUAST_TAG}/quast-${QUAST_VERSION}.tar.gz" \
      -o quast.tar.gz; \
    echo "${QUAST_SHA256}  quast.tar.gz" | sha256sum -c -; \
    mkdir -p /opt/quast; \
    tar -xzf quast.tar.gz -C /opt/quast --strip-components=1; \
    rm quast.tar.gz; \
    cd /opt/quast; \
    chmod +x quast.py metaquast.py quast-lg.py icarus.py install.sh; \
    ./install.sh; \
    make -C /opt/quast/quast_libs/bwa CFLAGS="-g -Wall -Wno-unused-function -O2 -fcommon"; \
    make -C /opt/quast/quast_libs/bedtools; \
    make -C /opt/quast/quast_libs/glimmer/src; \
    ./quast.py --version 2>&1 | grep -F "QUAST v${QUAST_VERSION}, c3eb988a" >/dev/null; \
    ./metaquast.py --version 2>&1 | grep -F "QUAST v${QUAST_VERSION}, c3eb988a (MetaQUAST mode)" >/dev/null; \
    ./quast-lg.py --version 2>&1 | grep -F "QUAST v${QUAST_VERSION}, c3eb988a (QUAST-LG mode)" >/dev/null; \
    /opt/quast/quast_libs/minimap2/minimap2 --version 2>&1 | grep -Fx "2.28-r1209" >/dev/null; \
    /opt/quast/quast_libs/bwa/bwa 2>&1 | grep -F "Program: bwa" >/dev/null; \
    /opt/quast/quast_libs/bedtools/bin/bedtools --version 2>&1 | grep -F "bedtools" >/dev/null; \
    test -x /opt/quast/quast_libs/bwa/bwa; \
    test -x /opt/quast/quast_libs/bedtools/bin/bedtools; \
    test -x /opt/quast/quast_libs/glimmer/glimmerhmm; \
    rm -rf /opt/quast/quast_test_output /opt/quast/combined_quast_output /opt/quast/install_log.stdout

FROM debian:12-slim

ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            python3 \
            python-is-python3 \
            python3-matplotlib \
            perl \
            libstdc++6 \
            zlib1g \
            libbz2-1.0 \
            liblzma5 \
            bzip2 \
            gzip \
            tar \
            procps; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/quast /opt/quast

ENV PATH=/opt/quast:$PATH
ENV PYTHONPATH=/opt/quast
ENV MPLCONFIGDIR=/tmp/matplotlib

RUN set -eux; \
    ln -sf /opt/quast/quast.py /usr/local/bin/quast.py; \
    ln -sf /opt/quast/metaquast.py /usr/local/bin/metaquast.py; \
    ln -sf /opt/quast/quast-lg.py /usr/local/bin/quast-lg.py; \
    ln -sf /opt/quast/icarus.py /usr/local/bin/icarus.py; \
    mkdir -p /tmp/matplotlib; \
    quast.py --version 2>&1 | grep -F "QUAST v5.3.0, c3eb988a" >/dev/null; \
    metaquast.py --version 2>&1 | grep -F "QUAST v5.3.0, c3eb988a (MetaQUAST mode)" >/dev/null; \
    quast.py --help 2>&1 | grep -F "Quality Assessment Tool for Genome Assemblies" >/dev/null; \
    /opt/quast/quast_libs/minimap2/minimap2 --version 2>&1 | grep -Fx "2.28-r1209" >/dev/null; \
    /opt/quast/quast_libs/bwa/bwa 2>&1 | grep -F "Program: bwa" >/dev/null; \
    /opt/quast/quast_libs/bedtools/bin/bedtools --version 2>&1 | grep -F "bedtools" >/dev/null; \
    test -x /opt/quast/quast_libs/glimmer/glimmerhmm

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=quast
