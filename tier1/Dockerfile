FROM debian:sid

RUN echo deb http://deb.debian.org/debian/ bullseye main > /etc/apt/sources.list.d/bullseye.list && \
    echo deb http://deb.debian.org/debian/ experimental main > /etc/apt/sources.list.d/experimental.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        curl file gcc g++ python3-full python3-pip python3-dev python3-setuptools python3-wheel cython3 libseccomp-dev bzip2 gzip \
        python2 fp-compiler libxtst6 tini unzip ca-certificates-java openjdk-8-jdk-headless openjdk-8-jre-headless \
        $([ "$(arch)" = aarch64 ] && echo binutils-arm-linux-gnueabihf) && \
    mkdir -p /etc/perl && \
    apt-get clean && rm -rf /var/lib/apt/lists/* && \
    if [ "$(arch)" = x86_64 ]; then PYPY_ARCH=linux64; else PYPY_ARCH="$(arch)"; fi && \
    mkdir /opt/pypy3 && curl -L "$(curl https://pypy.org/download.html | grep "/pypy3.*$PYPY_ARCH" | head -n1 | cut -d'"' -f4)" | \
        tar xz -C /opt/pypy3 --strip-components=1 && /opt/pypy3/bin/pypy -mcompileall && \
    rm -f /opt/pypy3/bin/python* && \
    useradd -m judge

ARG SCRATCH_RUN_VERSION=0.1.7
RUN curl -fsSL -o /tmp/scratch-run.zip \
        "https://github.com/VNOI-Admin/scratch-run/releases/download/${SCRATCH_RUN_VERSION}/scratch-run_${SCRATCH_RUN_VERSION}_linux_$(dpkg --print-architecture).zip" && \
    unzip /tmp/scratch-run.zip -d /tmp && \
    install -m 0755 /tmp/scratch-run /usr/bin/scratch-run && \
    rm /tmp/scratch-run /tmp/scratch-run.zip

COPY shared/ /tmp/judge-toolchain/
RUN bash /tmp/judge-toolchain/install && rm -r /tmp/judge-toolchain

ENV PATH="/opt/pypy3/bin:${PATH}"
ENTRYPOINT ["/usr/bin/tini", "/code/run"]
