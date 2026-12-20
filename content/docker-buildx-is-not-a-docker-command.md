---
error: "docker: 'buildx' is not a docker command."
error_full: |
  docker: 'buildx' is not a docker command.
  See 'docker --help'
cat: docker
description: "The Docker CLI can't find the buildx plugin. It's a separate component (`docker-buildx-plugin`) that isn't installed with some Docker packages, so `docker buildx ...` and BuildKit-only features fail."
tldr: "Install the plugin: on Docker's apt/dnf repo run `sudo apt-get install docker-buildx-plugin` (or `sudo dnf install docker-buildx-plugin`), or download the binary from github.com/docker/buildx releases to `~/.docker/cli-plugins/docker-buildx` and `chmod +x` it. Verify with `docker buildx version`."
keywords: docker buildx is not a docker command docker-buildx-plugin install legacy builder is deprecated buildkit cli-plugins ubuntu homebrew
related: [docker-buildx-build-requires-exactly-1-argument, docker-multi-platform-build-is-not-supported-for-the-docker-driver, docker-compose-command-not-found]
---
## What it means

`docker buildx` is a CLI plugin. The `docker` binary looks for an executable named `docker-buildx` in its plugin directories (such as `~/.docker/cli-plugins/` and `/usr/libexec/docker/cli-plugins/` or `/usr/lib/docker/cli-plugins/`). If it isn't there, Docker treats `buildx` as an unknown command.

A related warning has the same cause:

```
DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
            Install the buildx component to build images with BuildKit:
            https://docs.docker.com/go/buildx/
```

That one appears on plain `docker build` when buildx is missing.

Check what's installed:

```bash
docker version
docker buildx version
docker info | grep -A5 -i plugins
```

Docker Desktop (Windows/macOS) bundles buildx, so this error is mostly seen on Linux servers and with Homebrew's `docker` CLI.

## Fix 1: install from Docker's repository (Ubuntu/Debian/Fedora)

If you installed Docker Engine from `download.docker.com` (packages `docker-ce`, `docker-ce-cli`):

```bash
sudo apt-get update
sudo apt-get install docker-buildx-plugin
```

Fedora/RHEL with Docker's repo:

```bash
sudo dnf install docker-buildx-plugin
```

If you installed the distribution's own `docker.io` package, your distro may ship buildx under a different package name; search with `apt-cache search buildx`. Alternatively switch to Docker's official repository, which provides `docker-ce`, `docker-buildx-plugin` and `docker-compose-plugin` together.

## Fix 2: install the binary manually

Download the release for your OS/architecture from https://github.com/docker/buildx/releases and place it in your user plugin directory:

```bash
mkdir -p ~/.docker/cli-plugins
# replace the URL with the current release for your platform (e.g. linux-amd64, linux-arm64)
curl -L -o ~/.docker/cli-plugins/docker-buildx \
  https://github.com/docker/buildx/releases/download/<version>/buildx-<version>.linux-amd64
chmod +x ~/.docker/cli-plugins/docker-buildx
docker buildx version
```

The file must be named exactly `docker-buildx` and be executable. To make it available to all users, put it in `/usr/local/lib/docker/cli-plugins/` instead.

## Fix 3: Homebrew (macOS without Docker Desktop)

```bash
brew install docker-buildx
```

Homebrew prints a caveat about telling the Docker CLI where to find the plugin. Follow it: add the Homebrew plugin directory to `cliPluginsExtraDirs` in `~/.docker/config.json`, or symlink the binary into `~/.docker/cli-plugins/`.

## Fix 4: plugin is there but under `sudo` it's missing

A plugin in `~/.docker/cli-plugins` is only found for **your** user. If you run `sudo docker buildx`, Docker looks in root's home. Either install it system-wide (Fix 1 or `/usr/local/lib/docker/cli-plugins`) or add yourself to the `docker` group and drop `sudo`.

## After installing

Multi-platform builds need a builder using the `docker-container` driver:

```bash
docker buildx create --name multi --use
docker buildx build --platform linux/amd64,linux/arm64 -t user/app:1.0 --push .
```
