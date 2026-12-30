# Preserve the PostgreSQL entrypoint; rebuild its privilege-dropping helper.
FROM --platform=$BUILDPLATFORM golang:1.27.5-alpine@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS gosu
ARG TARGETOS=linux
ARG TARGETARCH
WORKDIR /src
ADD https://codeload.github.com/tianon/gosu/tar.gz/refs/tags/1.19 /tmp/gosu.tar.gz
RUN echo 'cd9719b775dbfedae53923c9b0dc792b66d42c51e0b36652ed6f747fbadc0164  /tmp/gosu.tar.gz' | sha256sum -c - && tar -xzf /tmp/gosu.tar.gz --strip-components=1
COPY deploy/postgres/gosu.go.mod ./go.mod
COPY deploy/postgres/gosu.go.sum ./go.sum
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -mod=readonly -trimpath -o /gosu .
FROM postgres:19-alpine@sha256:6b82e2d3451fb17269ec8993e3aaad8e02f8d729c8c207a0a3cb83a3e938b6b8
RUN apk upgrade --no-cache
COPY --from=gosu --chmod=0755 /gosu /usr/local/bin/gosu
