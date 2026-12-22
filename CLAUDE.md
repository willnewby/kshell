# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

kshell is a lightweight troubleshooting container image designed to run in Kubernetes clusters. It provides a pre-configured Ubuntu-based environment with common networking and debugging tools.

## Building and Publishing

The project uses [Taskfile](https://taskfile.dev) for build automation.

**Build and push the image:**
```bash
task
```
or explicitly:
```bash
task build-push
```

This builds multi-architecture images (linux/amd64, linux/arm/v7, linux/arm64/v8) and pushes them to `ghcr.io/willnewby/kshell` with two tags:
- `latest`
- `{DATE}-{GITSHA}` (e.g., `202501151430-a1b2c3d`)

The DATE format is `%Y%m%d%H%M` derived from the git commit timestamp.

**Requirements:**
- Docker with buildx support
- Authenticated to GitHub Container Registry (ghcr.io)

## Usage

The image is designed to be launched as an ephemeral troubleshooting pod:

```bash
kubectl run -it --attach --rm atlas --restart=Never --image=ghcr.io/willnewby/kshell:latest -- bash
```

Users typically alias this command as `kshell` in their shell profile.

## Image Architecture

**Base Image:** Ubuntu 24.04 with multi-platform support

**Installed Tools:**
- Networking: curl, wget, dnsutils, iputils-ping, net-tools, hey (HTTP load generator)
- Development: git, emacs
- Dev environment: Node.js v24.21.0, pi (`@earendil-works/pi-coding-agent`) 0.99.1, kubectl v1.37.1, helm v4.3.0, gh v2.101.0, tmux, sudo, less, bash-completion
- Utilities: jq, openssl, unzip, xz-utils, dumb-init, uv

Version pins live in the `Dockerfile` as `ARG`s (`NODE_VERSION`, `PI_VERSION`,
`KUBECTL_VERSION`, `HELM_VERSION`, `GH_VERSION`). Node.js has no armv7 binary
for v24, so the Node + pi layer is skipped when `TARGETARCH=arm` (armv7);
kubectl/helm/gh are installed per-arch and the armv7 build still succeeds.

**User:** A non-root `dev` user (uid/gid 1000, `HOME=/home/dev`, passwordless
sudo, `/bin/bash`) is created for long-lived dev workloads. The default image
user remains `root` for backward compatibility with the ephemeral `kshell` usage.

**Entrypoint:** Uses dumb-init as PID 1 for proper signal handling

**Default Behavior:** The container runs `/sleep-123`, a simple bash script that prints status messages every 120 seconds, keeping the pod alive for troubleshooting.

## Key Files

- `Dockerfile`: Multi-architecture Ubuntu image definition
- `Taskfile.yaml`: Build and publish automation
- `sleep-123`: Bash script that keeps the container running with periodic logging
- `.github/workflows/docker-build.yml`: Builds the three platforms on pull requests; on pushes to `main` publishes to ghcr.io and to the Forgejo registry
- `.forgejo/workflows/publish.yml`: Builds `linux/amd64` on the forge's own runner and publishes `forge-latest` / `forge-{DATE}-{GITSHA}` there, authenticating with a short-lived OIDC JWT from the instance's `kshell-package-write` Authorized Integration (a token secret is not involved); its presence is also what stops Forgejo from reading `.github/workflows`
