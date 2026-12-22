# abb-agent in a container, built from the checked-out tree. From the root of the repository:
#   docker build -t abb-agent -f packaging/docker/Dockerfile .
# compose.yaml, next to this file, has what the container needs to run.

FROM rust:1-slim-trixie AS build
WORKDIR /src
COPY Cargo.toml Cargo.lock ./
COPY crates crates
RUN cargo build --release --locked -p abb-agent

# The same Debian release as the build stage: the binary needs its glibc or a newer one.
FROM debian:trixie-slim
# btrfs-progs: `btrfs`, with which the agent looks up what uses a block that fails verification.
# Hooks, only_if and the console's scripts run in this container: add the programs they need
# (curl and iproute2 for the examples in abb-agent.toml).
RUN apt-get update \
 && apt-get install -y --no-install-recommends btrfs-progs \
 && rm -rf /var/lib/apt/lists/*
COPY --from=build /src/target/release/abb-agent /usr/bin/abb-agent
# In the background, like abb-agent.service: Nice=10, IOSchedulingPriority=7.
CMD ["nice", "-n", "10", "ionice", "-c", "2", "-n", "7", "abb-agent", "daemon"]
