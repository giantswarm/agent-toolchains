# The circleci toolchain: the egress to CircleCI's API, https://circleci.com,
# and curl to call it. The API's v1.1 and v2 endpoints serve a public
# project's pipelines, jobs and step output without a token. No CircleCI CLI:
# it requires a token for every call, public projects included. Alpine's curl
# (toolchains/lib/apk-prefix.sh). Mounted beside any other toolchain.
ARG ALPINE=gsoci.azurecr.io/giantswarm/alpine:3.25.0@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

FROM --platform=$BUILDPLATFORM ${ALPINE} AS build
ARG TARGETARCH
ENV PREFIX=/opt/kagent/tools/circleci
RUN apk add --no-cache curl patchelf scanelf
COPY lib/apk-prefix.sh /usr/local/bin/
RUN apk-prefix.sh install "$PREFIX" "$TARGETARCH" curl \
 && apk-prefix.sh finish "$PREFIX" "$TARGETARCH" curl \
 && rm -rf "${PREFIX}/etc/ssl1.1"

# curl reads the CA bundle at /etc/ssl, the Harness image's: etc/ssl1.1 only
# links there, outside the prefix. The version command names the toolchain's
# curl: the claude Harness image's own curl comes first on PATH.
FROM scratch
COPY --from=build /opt/kagent/tools/circleci/ /
LABEL io.giantswarm.toolchain.name="circleci" \
      io.giantswarm.toolchain.harnesses="kagent,claude,codex,byo" \
      io.giantswarm.toolchain.egress="https://circleci.com" \
      io.giantswarm.toolchain.tool.curl="/opt/kagent/tools/circleci/bin/curl --version"
