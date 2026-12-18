ARG EBPF_AGENT_IMAGE=ghcr.io/betterstackhq/ebpf-agent:1.1.6@sha256:fe01febdcef706107ee5d94e8d18a67614c8e51b3bae4789cd2328469ac1e923
FROM ${EBPF_AGENT_IMAGE} AS ebpf-agent-source

# Go for the Cluster Agent and the exporters. They are built from source, so a Go patch release
# reaches them without a new upstream release. Keep GO_VERSION the same as in collector/Dockerfile.
FROM debian:13.5 AS go-builder
RUN apt-get update && apt-get install -y curl git
ARG GO_VERSION=1.26.12
RUN curl -fsSL https://go.dev/dl/go${GO_VERSION}.linux-$(dpkg --print-architecture).tar.gz -o go.tar.gz && \
    tar -C /usr/local -xzf go.tar.gz && rm go.tar.gz
ENV PATH="/usr/local/go/bin:${PATH}"

# Build Cluster Agent from source with patches
FROM go-builder AS cluster-agent-builder
ARG CLUSTER_AGENT_VERSION=v1.11.9
ARG CLUSTER_AGENT_REVISION=a748a1efb8f9bb6271294a3a90c61a980fce4867
RUN git clone --depth 1 --branch ${CLUSTER_AGENT_VERSION} \
    https://github.com/coroot/coroot-cluster-agent.git /tmp/cluster-agent && \
    test "$(git -C /tmp/cluster-agent rev-parse HEAD)" = "${CLUSTER_AGENT_REVISION}"
WORKDIR /tmp/cluster-agent
COPY ebpf/patches/cluster-agent/*.patch ./
RUN git apply *.patch
RUN CGO_ENABLED=0 GOTOOLCHAIN=local go build -mod=readonly \
    -o /usr/bin/coroot-cluster-agent .

# The exporters below are built from their release tags with the build flags of their own release
# builds (.promu.yml), and report "<version>-betterstack" in --version.
# ebpf/patches/exporters holds one patch for each: it sets the versions of Go modules that have
# security advisories. See the README there.
# Each *_REVISION is the commit its release tag points to. The build stops if the tag moved: set
# the revision again together with the version.

# Build Node exporter from source
FROM go-builder AS node-exporter
ARG NODE_EXPORTER_VERSION=v1.10.2
ARG NODE_EXPORTER_REVISION=654f19dee6a0c41de78a8d6d870e8c742cdb43b9
RUN git clone --depth 1 --branch ${NODE_EXPORTER_VERSION} \
    https://github.com/prometheus/node_exporter.git /tmp/node-exporter && \
    test "$(git -C /tmp/node-exporter rev-parse HEAD)" = "${NODE_EXPORTER_REVISION}"
WORKDIR /tmp/node-exporter
COPY ebpf/patches/exporters/node_exporter.patch ./
RUN git apply node_exporter.patch
RUN CGO_ENABLED=0 GOTOOLCHAIN=local go build -mod=readonly \
    -ldflags "-X github.com/prometheus/common/version.Version=${NODE_EXPORTER_VERSION#v}-betterstack -X github.com/prometheus/common/version.Revision=$(git rev-parse HEAD) -X github.com/prometheus/common/version.Branch=HEAD" \
    -o /bin/node_exporter .

# Build Postgres exporter from source
FROM go-builder AS postgres-exporter
ARG POSTGRES_EXPORTER_VERSION=v0.21.1
ARG POSTGRES_EXPORTER_REVISION=05ec47a115a2c5d813e64c664213a88682fc8dc7
RUN git clone --depth 1 --branch ${POSTGRES_EXPORTER_VERSION} \
    https://github.com/prometheus-community/postgres_exporter.git /tmp/postgres-exporter && \
    test "$(git -C /tmp/postgres-exporter rev-parse HEAD)" = "${POSTGRES_EXPORTER_REVISION}"
WORKDIR /tmp/postgres-exporter
COPY ebpf/patches/exporters/postgres_exporter.patch ./
RUN git apply postgres_exporter.patch
RUN CGO_ENABLED=0 GOTOOLCHAIN=local go build -mod=readonly \
    -ldflags "-X github.com/prometheus/common/version.Version=${POSTGRES_EXPORTER_VERSION#v}-betterstack -X github.com/prometheus/common/version.Revision=$(git rev-parse HEAD) -X github.com/prometheus/common/version.Branch=HEAD" \
    -o /bin/postgres_exporter ./cmd/postgres_exporter

# Build Kafka exporter from source
FROM go-builder AS kafka-exporter
ARG KAFKA_EXPORTER_VERSION=v1.9.0
ARG KAFKA_EXPORTER_REVISION=8ec24078707d4d3b349e71522ebd7f179746072d
RUN git clone --depth 1 --branch ${KAFKA_EXPORTER_VERSION} \
    https://github.com/danielqsj/kafka_exporter.git /tmp/kafka-exporter && \
    test "$(git -C /tmp/kafka-exporter rev-parse HEAD)" = "${KAFKA_EXPORTER_REVISION}"
WORKDIR /tmp/kafka-exporter
COPY ebpf/patches/exporters/kafka_exporter.patch ./
RUN git apply kafka_exporter.patch
RUN CGO_ENABLED=0 GOTOOLCHAIN=local go build -mod=readonly -tags netgo \
    -ldflags "-X github.com/prometheus/common/version.Version=${KAFKA_EXPORTER_VERSION#v}-betterstack -X github.com/prometheus/common/version.Revision=$(git rev-parse HEAD) -X github.com/prometheus/common/version.Branch=HEAD" \
    -o /bin/kafka_exporter .

# Build Elasticsearch exporter from source
FROM go-builder AS elasticsearch-exporter
ARG ELASTICSEARCH_EXPORTER_VERSION=v1.11.0
ARG ELASTICSEARCH_EXPORTER_REVISION=57a0ca7c43f9fb07e52272d4acd3f4315a8b9a67
RUN git clone --depth 1 --branch ${ELASTICSEARCH_EXPORTER_VERSION} \
    https://github.com/prometheus-community/elasticsearch_exporter.git /tmp/elasticsearch-exporter && \
    test "$(git -C /tmp/elasticsearch-exporter rev-parse HEAD)" = "${ELASTICSEARCH_EXPORTER_REVISION}"
WORKDIR /tmp/elasticsearch-exporter
COPY ebpf/patches/exporters/elasticsearch_exporter.patch ./
RUN git apply elasticsearch_exporter.patch
RUN CGO_ENABLED=0 GOTOOLCHAIN=local go build -mod=readonly \
    -ldflags "-s -X github.com/prometheus/common/version.Version=${ELASTICSEARCH_EXPORTER_VERSION#v}-betterstack -X github.com/prometheus/common/version.Revision=$(git rev-parse HEAD) -X github.com/prometheus/common/version.Branch=HEAD" \
    -o /bin/elasticsearch_exporter .

# Build PgBouncer exporter from source
FROM go-builder AS pgbouncer-exporter
ARG PGBOUNCER_EXPORTER_VERSION=v0.12.0
ARG PGBOUNCER_EXPORTER_REVISION=6d546512ddab698296d574b4912a6b28bb101c76
RUN git clone --depth 1 --branch ${PGBOUNCER_EXPORTER_VERSION} \
    https://github.com/prometheus-community/pgbouncer_exporter.git /tmp/pgbouncer-exporter && \
    test "$(git -C /tmp/pgbouncer-exporter rev-parse HEAD)" = "${PGBOUNCER_EXPORTER_REVISION}"
WORKDIR /tmp/pgbouncer-exporter
COPY ebpf/patches/exporters/pgbouncer_exporter.patch ./
RUN git apply pgbouncer_exporter.patch
RUN CGO_ENABLED=0 GOTOOLCHAIN=local go build -mod=readonly \
    -ldflags "-X github.com/prometheus/common/version.Version=${PGBOUNCER_EXPORTER_VERSION#v}-betterstack -X github.com/prometheus/common/version.Revision=$(git rev-parse HEAD) -X github.com/prometheus/common/version.Branch=HEAD" \
    -o /bin/pgbouncer_exporter .

# Build MySQL exporter from source
FROM go-builder AS mysqld-exporter
ARG MYSQLD_EXPORTER_VERSION=v0.20.0
ARG MYSQLD_EXPORTER_REVISION=11da31c961d37eab296c48ab50c38c3bdff8e2e3
RUN git clone --depth 1 --branch ${MYSQLD_EXPORTER_VERSION} \
    https://github.com/prometheus/mysqld_exporter.git /tmp/mysqld-exporter && \
    test "$(git -C /tmp/mysqld-exporter rev-parse HEAD)" = "${MYSQLD_EXPORTER_REVISION}"
WORKDIR /tmp/mysqld-exporter
COPY ebpf/patches/exporters/mysqld_exporter.patch ./
RUN git apply mysqld_exporter.patch
RUN CGO_ENABLED=0 GOTOOLCHAIN=local go build -mod=readonly \
    -ldflags "-X github.com/prometheus/common/version.Version=${MYSQLD_EXPORTER_VERSION#v}-betterstack -X github.com/prometheus/common/version.Revision=$(git rev-parse HEAD) -X github.com/prometheus/common/version.Branch=HEAD" \
    -o /bin/mysqld_exporter .

# OBI source with patches. The Java agent and the OBI binary are both built from it.
FROM ghcr.io/open-telemetry/obi-generator:0.2.17@sha256:1ae9406f2566e32ccf5d8ba8e5ff0586a322300ae82870988ad605429021174a AS obi-source
RUN apk add --no-cache bash git make
ARG CUSTOMIZATION_TAG="betterstack"
ARG OBI_VERSION="v0.15.2"
ARG OBI_REVISION="b28e4e7fe0a01f1961b7c4747a13b8ff486d6fec"
RUN git clone --depth 1 --branch ${OBI_VERSION} \
    https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation.git /tmp/obi && \
    test "$(git -C /tmp/obi rev-parse HEAD)" = "${OBI_REVISION}"
WORKDIR /tmp/obi
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY ebpf/patches/obi/ /tmp/obi-patches/
RUN for p in /tmp/obi-patches/*.patch; do [ -e "$p" ] || break; git apply "$p"; done
ENV OBI_RELEASE_VERSION="${OBI_VERSION}-${CUSTOMIZATION_TAG}"

# OBI embeds its Java agent as a jar that upstream commits prebuilt
# (pkg/internal/java/embedded/obi-java-agent.jar), so a patch to the agent has no effect until
# the jar is built again. The next two stages do what javaagent.Dockerfile of the pinned OBI tag
# does, with the same images: check them against that file when OBI_VERSION changes. The jar
# holds the JNI library of both architectures and is the same for every target platform, so
# both stages run on the build platform.
FROM --platform=$BUILDPLATFORM golang:1.27.2@sha256:007a316059246276cb214df93950be77837545dc78007a73e0291a4963d5d3bf AS obi-java-jni
ARG BUILDARCH
COPY --from=gradle:9.8.1-jdk21-noble@sha256:d879477a2197b2b8a5eb910d007f0b1594eb440aa2740baac17ea245fcfb02f7 /opt/java/openjdk/include /opt/java/include
WORKDIR /build
COPY --from=obi-source /tmp/obi/pkg/internal/java/agent/src/main/c/ src/main/c/
COPY --from=obi-source /tmp/obi/pkg/internal/java/agent/Makefile.jni Makefile.jni
RUN case "$BUILDARCH" in \
      amd64) NATIVE=linux-amd64; CROSS=linux-aarch64; CROSS_CC=aarch64-linux-gnu-gcc; CROSS_PKG=gcc-aarch64-linux-gnu ;; \
      arm64) NATIVE=linux-aarch64; CROSS=linux-amd64; CROSS_CC=x86_64-linux-gnu-gcc; CROSS_PKG=gcc-x86-64-linux-gnu ;; \
      *) echo "No JNI build for the build architecture \"$BUILDARCH\"" >&2; exit 1 ;; \
    esac && \
    apt-get update && apt-get install -y "$CROSS_PKG" && \
    make -f Makefile.jni CC=gcc JAVA_HOME=/opt/java JNI_HEADERS_DIR=src/main/c \
      BUILD_DIR="build/jni/$NATIVE" TARGET_DIR="target/classes/native/$NATIVE" && \
    make -f Makefile.jni CC="$CROSS_CC" JAVA_HOME=/opt/java JNI_HEADERS_DIR=src/main/c \
      BUILD_DIR="build/jni/$CROSS" TARGET_DIR="target/classes/native/$CROSS"

FROM --platform=$BUILDPLATFORM gradle:9.8.1-jdk21-noble@sha256:d879477a2197b2b8a5eb910d007f0b1594eb440aa2740baac17ea245fcfb02f7 AS obi-java-agent
WORKDIR /build
COPY --from=obi-source /tmp/obi/pkg/internal/java .
COPY --from=obi-java-jni /build/target/classes/native/linux-amd64/libobijni.so agent/target/classes/native/linux-amd64/libobijni.so
COPY --from=obi-java-jni /build/target/classes/native/linux-aarch64/libobijni.so agent/target/classes/native/linux-aarch64/libobijni.so
# "build" also runs the agent's unit tests and its format check
RUN gradle build -x buildNativeLib-amd64 -x buildNativeLib-aarch64 --no-daemon

# Build OBI from the patched source, with the Java agent built from the same source.
# The generator image's clang and bpf2go make the eBPF objects. The Go compile uses OBI_GO_VERSION,
# a newer Go patch release than the generator image has: go downloads it and checks it against
# the Go checksum database.
FROM obi-source AS obi-builder
ARG TARGETARCH
ARG OBI_GO_VERSION=1.27.5
COPY --from=obi-java-agent /build/build/obi-java-agent.jar pkg/internal/java/embedded/obi-java-agent.jar
ENV GOARCH=${TARGETARCH}
RUN --mount=type=cache,target=/root/.cache/go-build \
    --mount=type=cache,target=/go/pkg/mod \
    /generate.sh && \
    GOTOOLCHAIN=go${OBI_GO_VERSION} make compile RELEASE_VERSION="${OBI_RELEASE_VERSION}"

# Ruby 4.0 from the official image, the same release the collector image ships
FROM ruby:4.0.10-slim-trixie AS ruby
# The official build keeps debug info (~50 MB); Debian's ruby package ships without it
RUN apt-get update && apt-get install -y --no-install-recommends binutils \
  && find /usr/local/bin/ruby /usr/local/lib -type f \( -name ruby -o -name '*.so*' \) \
  -exec strip --strip-debug {} +

# Final stage - Debian slim: the eBPF agent links against glibc
FROM debian:13.5-slim
ENV CLUSTER_AGENT_VERSION=1.11.9

# Install supervisor, ca-certificates, curl, procps, and the libraries Ruby and its extensions link against
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        supervisor \
        ca-certificates \
        curl \
        procps \
        libcrypt1 \
        libffi8 \
        libgmp10 \
        libssl3t64 \
        libyaml-0-2 \
        libzstd1 \
        zlib1g \
        jq && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Download AWS RDS CA bundle and update system CA store; fail the build if the
# roots behind the compromised eMudhra intermediates are still trusted
RUN apt-get update && apt-get install -y --no-install-recommends --only-upgrade ca-certificates \
    && apt-get clean && rm -rf /var/lib/apt/lists/* \
    && curl -sS https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem \
    -o /usr/local/share/ca-certificates/aws-rds.crt \
    && update-ca-certificates \
    && ! test -e /etc/ssl/certs/emSign_ECC_Root_CA_-_G3.pem \
    && ! test -e /etc/ssl/certs/Comodo_AAA_Services_root.pem

# Copy Ruby; scripts run both as `ruby` (PATH) and as `/usr/bin/ruby`.
# Fail the build if a shared library is missing or a library the scripts need doesn't load.
COPY --from=ruby /usr/local/bin/ /usr/local/bin/
COPY --from=ruby /usr/local/etc/gemrc /usr/local/etc/gemrc
COPY --from=ruby /usr/local/lib/ /usr/local/lib/
RUN ln -s /usr/local/bin/ruby /usr/bin/ruby \
    && ldconfig \
    && ! { ldd /usr/local/bin/ruby; find /usr/local/lib/ruby -name '*.so' -exec ldd {} \; ; } | grep 'not found' \
    && /usr/bin/ruby -ropenssl -rpsych -rzlib -rjson -rcsv -rlogger -rerb -ropen3 -rnet/http -e 'exit 0'

# Create necessary directories
RUN mkdir -p /etc/supervisor/conf.d /var/log/supervisor /enrichment /bootstrap

# Copy OBI binary and license files
COPY --from=obi-builder --chmod=755 /tmp/obi/bin/obi /usr/local/bin/ebpf-instrument
COPY --from=obi-builder /tmp/obi/LICENSE /tmp/obi/NOTICE /usr/share/doc/ebpf-instrument/

# Copy Better Stack eBPF Agent
COPY --from=ebpf-agent-source --chmod=755 /ebpf-agent /usr/local/bin/ebpf-agent

# Copy Cluster Agent
COPY --from=cluster-agent-builder --chmod=755 /usr/bin/coroot-cluster-agent /usr/local/bin/cluster-agent

# Copy Node exporter
COPY --from=node-exporter --chmod=755 /bin/node_exporter /usr/local/bin/node_exporter

# Copy Postgres exporter
COPY --from=postgres-exporter --chmod=755 /bin/postgres_exporter /usr/local/bin/postgres_exporter

# Copy Kafka exporter
COPY --from=kafka-exporter --chmod=755 /bin/kafka_exporter /usr/local/bin/kafka_exporter

# Copy Elasticsearch exporter
COPY --from=elasticsearch-exporter --chmod=755 /bin/elasticsearch_exporter /usr/local/bin/elasticsearch_exporter

# Copy PgBouncer exporter
COPY --from=pgbouncer-exporter --chmod=755 /bin/pgbouncer_exporter /usr/local/bin/pgbouncer_exporter

# Copy MySQL exporter
COPY --from=mysqld-exporter --chmod=755 /bin/mysqld_exporter /usr/local/bin/mysqld_exporter

COPY ebpf/bootstrap_supervisord.conf /bootstrap/supervisord.conf
COPY --chmod=755 ebpf/run_supervisord.sh /run_supervisord.sh

# Default command
CMD ["/run_supervisord.sh"]
