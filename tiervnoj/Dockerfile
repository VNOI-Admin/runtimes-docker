FROM vnoj/runtimes-tier1

RUN apt-get update && \
    apt-get install -y --no-install-recommends openjdk-25-jdk-headless openjdk-25-jre-headless golang unzip jq && \
    rm -rf /var/lib/apt/lists/*

ARG SCRATCHRUN_ZIP_URL
RUN version=0.1.7 && \
    url="${SCRATCHRUN_ZIP_URL:-https://github.com/VNOI-Admin/scratch-run/releases/download/$version/scratch-run_${version}_linux_$(dpkg --print-architecture).zip}" && \
    curl -fsSL -o /tmp/scratch-run.zip "$url" && \
    unzip /tmp/scratch-run.zip -d /tmp && \
    install -m 0755 /tmp/scratch-run /usr/bin/scratch-run && \
    rm /tmp/scratch-run /tmp/scratch-run.zip

ARG KOTLIN_ZIP_URL

# Install pypy2 + kotlin + rust
RUN if [ "$(arch)" = x86_64 ]; then PYPY_ARCH=linux64; else PYPY_ARCH="$(arch)"; fi && \
    mkdir /opt/pypy2 && curl -L "$(curl https://pypy.org/download.html | grep "/pypy2.*$PYPY_ARCH" | head -n1 | cut -d'"' -f4)" | \
        tar xz -C /opt/pypy2 --strip-components=1 && /opt/pypy2/bin/pypy -mcompileall && \
        chmod a+rx /opt/pypy2/lib /opt/pypy2/lib/*.so* && \
        rm -f /opt/pypy2/bin/python* && \
    curl -fsSL -o kotlin.zip "$KOTLIN_ZIP_URL" && \
        unzip kotlin.zip && mv kotlinc /opt/kotlin && rm kotlin.zip && \
    runuser judge -c 'curl https://sh.rustup.rs -sSf | sh -s -- -y' && \
        mkdir rust && ( \
            cd rust && \
            curl -sL https://raw.githubusercontent.com/DMOJ/judge/master/dmoj/executors/RUST.py | \
                sed '/^CARGO_TOML/,/^"""/!d;//d' > Cargo.toml && \
            mkdir src && \
            curl -sL https://raw.githubusercontent.com/DMOJ/judge/master/dmoj/executors/RUST.py | \
                sed '/^TEST_PROGRAM/,/^"""/!d;//d' > src/main.rs && \
            chown -R judge: . && \
            runuser -u judge /home/judge/.cargo/bin/cargo fetch \
        ) && \
        rm -rf rust

ENV PATH="/opt/kotlin/bin:/opt/pypy2/bin:/home/judge/.cargo/bin:${PATH}"
