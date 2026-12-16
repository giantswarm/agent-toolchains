# The github toolchain: GitHub's CLI `gh` and CircleCI's CLI `circleci`,
# pinned release binaries (downloads). Apart from `gitlab`, so a Session picks
# GitHub, GitLab or both.
ARG ALPINE=gsoci.azurecr.io/giantswarm/alpine:3.25.0@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

FROM --platform=$BUILDPLATFORM ${ALPINE} AS build
ARG TARGETARCH
ENV PREFIX=/opt/kagent/tools/github
RUN apk add --no-cache curl
COPY lib/fetch.sh /usr/local/bin/
COPY github/downloads /tmp/downloads
RUN fetch.sh "$PREFIX" /tmp/downloads "$TARGETARCH" \
 && chmod -R a+rX "$PREFIX"

# The version command names the toolchain's gh: a Harness image carrying its
# own gh puts that one first on PATH.
FROM scratch
COPY --from=build /opt/kagent/tools/github/ /
LABEL io.giantswarm.toolchain.name="github" \
      io.giantswarm.toolchain.harnesses="kagent,claude,codex,byo" \
      io.giantswarm.toolchain.egress="https://circleci.com" \
      io.giantswarm.toolchain.tool.gh="/opt/kagent/tools/github/bin/gh --version" \
      io.giantswarm.toolchain.tool.circleci="/opt/kagent/tools/github/bin/circleci version"
