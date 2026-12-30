# Empty: builds this checkout. An https URL: builds REF from that Git repository (compose.yaml).
ARG REPO=

# Alpine makes the binary static: it runs on the host's side, without this image's libraries.
FROM rust:1-alpine AS toolchain
WORKDIR /src

FROM toolchain AS source
COPY Cargo.toml Cargo.lock ./
COPY crates crates

FROM toolchain AS source-git
RUN apk add --no-cache git
ARG REPO
ARG REF=latest
# Changes when a branch or tag of REPO moves, so that the clone is not taken from the cache.
ADD ${REPO}/info/refs?service=git-upload-pack /tmp/refs
RUN if [ "$REF" = latest ]; then git clone -q --depth 1 "$REPO" .; \
    else git clone -q --depth 1 --branch "$REF" "$REPO" .; fi

FROM source${REPO:+-git} AS build
RUN cargo build --release --locked -p abb-agent

FROM alpine
RUN apk add --no-cache tini
COPY --from=build /src/target/release/abb-agent /usr/libexec/abb-agent
# Runs the agent in the host's mount namespace, as if it were installed there. It is opened before
# entering (3<), because the host does not see the files of this image.
RUN printf '%s\n' '#!/bin/sh' \
      'mkdir -p -m 700 /proc/1/root/run/abb-agent' \
      'exec 3</usr/libexec/abb-agent' \
      'exec nsenter --mount=/proc/1/ns/mnt -- /proc/self/fd/3 "$@"' >/usr/bin/abb-agent \
 && chmod +x /usr/bin/abb-agent
# `docker exec` enters wherever the main process is: tini stays in the container.
ENTRYPOINT ["tini", "-s", "--"]
# state.json exists once the machine is paired.
CMD ["sh", "-c", "until [ -e /proc/1/root/var/lib/abb-agent/state.json ]; do sleep 2; done; \
                  exec nice -n 10 ionice -c 2 -n 7 abb-agent daemon"]
