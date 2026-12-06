---
error: "Error response from daemon: client version is too new. Maximum supported API version is"
error_full: |
  Error response from daemon: client version 1.45 is too new. Maximum supported API version is 1.41
cat: docker
description: "The Docker client (CLI, SDK, Compose, Testcontainers) speaks a newer Engine API version than the Docker daemon it's connected to supports. Upgrade the daemon or tell the client to use an older API version."
tldr: "Pin the client to the daemon's API version: `export DOCKER_API_VERSION=1.41` (use the number from the error), then retry. The real fix is upgrading the Docker Engine on the server; check both sides with `docker version`."
keywords: docker client version is too new maximum supported api version is DOCKER_API_VERSION docker version engine api mismatch upgrade docker sdk python testcontainers
related: [docker-cannot-connect-to-the-docker-daemon, docker-error-during-connect-pipe-docker-engine, docker-compose-command-not-found]
---
## What it means

The Docker CLI and daemon talk over a versioned REST API. Normally the client negotiates down to whatever the daemon supports. This error appears when the client requests a fixed API version that is newer than the daemon's maximum, for example:

- a new Docker CLI talking to an old Docker Engine on a remote host or older distro package,
- an SDK or tool (Docker SDK for Python, Docker.DotNet, Testcontainers, CI plugins) that pins an API version,
- `DOCKER_API_VERSION` already set in the environment to something too high.

See both sides:

```bash
docker version
# Client:  Version: 27.x   API version: 1.47
# Server:  Engine Version: 20.10.x   API version: 1.41 (minimum version 1.12)
```

## Fix 1: set DOCKER_API_VERSION

The CLI and most SDKs honour this environment variable:

```bash
export DOCKER_API_VERSION=1.41
docker ps
```

Use the "Maximum supported API version" number from the error. Add it to your shell profile or CI environment if you need it permanently. Features newer than that API version won't be available.

If the variable is already set (check with `echo $DOCKER_API_VERSION`) to a value higher than the daemon's, unset it so the client negotiates automatically:

```bash
unset DOCKER_API_VERSION
```

## Fix 2: upgrade the Docker Engine

An engine that only supports an old API is an old engine, usually missing security fixes. On Ubuntu/Debian using Docker's apt repository:

```bash
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl restart docker
docker version
```

If the engine came from the distro's `docker.io` package, it may lag behind; switching to Docker's official repository gets current versions.

## Fix 3: SDKs and libraries

**Docker SDK for Python:**

```python
import docker
client = docker.from_env(version="auto")      # negotiate
# or pin: docker.DockerClient(base_url="unix://var/run/docker.sock", version="1.41")
```

For other tools (Testcontainers, Jenkins/GitLab plugins, IDE integrations), first try `DOCKER_API_VERSION`, then upgrade the tool or the engine. A library that hard-codes an API version newer than your engine needs one of the two upgraded.

## Fix 4: you're talking to a different daemon than you think

The client may be pointed at an old remote engine through a context or `DOCKER_HOST`:

```bash
docker context ls          # the active one has a *
echo $DOCKER_HOST
docker context use default
```

## The reverse: "client version is too old"

`client version 1.xx is too old. Minimum supported API version is 1.yy` means the opposite: the daemon dropped support for the old API your client uses. Upgrade the client, SDK or tool rather than the engine.
