# ===============
# Build Stage
#
# Base for the test, validate and integration stages (never shipped). Uses
# rancher/ci-image per RFD 0070: it bundles golangci-lint and the CLI tools
# those stages need, which the minimal appco-go image lacks.
# ===============
FROM --platform=$BUILDPLATFORM ghcr.io/rancher/ci-image/go1.26:1.26.11 AS build

# Set up build cache
ENV GOMODCACHE=/root/.cache/go/modcache
ENV GOCACHE=/root/.cache/go/cache
ENV CGO_ENABLED=0

WORKDIR /src

# Define build arguments
ARG VERSION
ARG COMMIT
ARG LINKFLAGS="-extldflags -static -s"
ARG LDFLAGS="-X main.Version=${VERSION} -X main.GitCommit=${COMMIT} ${LINKFLAGS}"
ARG GOPRIVATE
ARG RD_ONLY_GH_TOKEN

# Download dependencies
COPY go.mod go.sum ./
RUN --mount=type=secret,id=token \
    TOKEN=$(cat /run/secrets/token 2>/dev/null); \
    TOKEN=${TOKEN:-${RD_ONLY_GH_TOKEN}} && \
    git config --global url."https://${TOKEN}:x-oauth-basic@github.com/".insteadOf "https://github.com/" && \
    GOPRIVATE=${GOPRIVATE} go mod download

# ===============
# Webhook Binary Build Stage
#
# The shipped binary is built with registry.suse.com/rancher/appco-go per
# RFD 0070. appco-go is a minimal Go toolchain and has no git, so it cannot
# fetch the private modules replaced in go.mod (cnrancher/pandaria and the
# cnrancher operators). Those are downloaded in the `build` stage, which has
# git and the GitHub token; this stage only compiles against that cache.
# GOMODCACHE stays outside /root/.cache so the build-cache mount does not hide it.
# ===============
FROM --platform=$BUILDPLATFORM registry.suse.com/rancher/appco-go:1.26.11 AS webhook-build
ENV GOMODCACHE=/go/pkg/mod
ENV GOCACHE=/root/.cache/go/cache
ENV CGO_ENABLED=0
WORKDIR /src
ARG VERSION
ARG COMMIT
ARG LINKFLAGS="-extldflags -static -s"
ARG LDFLAGS="-X main.Version=${VERSION} -X main.GitCommit=${COMMIT} ${LINKFLAGS}"
ARG TARGETOS
ARG TARGETARCH
COPY --from=build /root/.cache/go/modcache /go/pkg/mod
COPY go.mod go.sum ./
COPY pkg/ pkg/
COPY main.go ./
RUN --mount=type=cache,target=/root/.cache/go/cache,id=rancher \
    GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -ldflags "${LDFLAGS}" -o /dist/webhook .

# ===============
# Binary Stage (for extracting the main binary)
# ===============
FROM scratch AS binary
COPY --from=webhook-build /dist/webhook /webhook

# ===============
# Test Stage
# ===============
FROM build AS test
COPY . .
RUN --mount=type=cache,target=/root/.cache,id=rancher go test --coverpkg=./pkg/... -coverprofile=coverage.out --count=1 ./pkg/...
RUN cat coverage.out | awk 'BEGIN {cov=0; stat=0;} $3!="" { cov+=($3==1?$2:0); stat+=$2; } END {printf("Total coverage: %.2f%% of statements\n", (cov/stat)*100);}'

# ===============
# Validate Stage
# ===============
FROM build AS validate
COPY . .
RUN --mount=type=cache,target=/root/.cache,id=rancher golangci-lint run
RUN ./scripts/validate-kube-version
RUN ./scripts/validate-rancher-version

# ===============
# Integration Test Build Stage
# ===============
FROM build AS integration-test-build
COPY . .
RUN --mount=type=cache,target=/root/.cache,id=rancher go test ./tests/integration/... -c -o /dist/rancher-webhook-integration.test

# ===============
# Test Binary Stage to extract the integration test binary
# ===============
FROM scratch AS integration-test-binary
COPY --from=integration-test-build /dist/rancher-webhook-integration.test /rancher-webhook-integration.test

# ===============
# Final Stage
# ===============
FROM registry.suse.com/bci/bci-nano:16.0@sha256:7e8c9850a70b319ecf9f58c01f91cae605a4770cb0c69ae6ee379a14136af4bf

# Copy the compiled binary from the webhook-build stage
COPY --from=webhook-build /dist/webhook /usr/bin/

USER 1000

CMD ["webhook"]
