---
error: "Error response from daemon: client version is too old. Minimum supported API version is"
error_full: |
  Error response from daemon: client version 1.41 is too old. Minimum supported API version is 1.44, please upgrade your client to a newer version
cat: docker
description: "The tool talking to Docker (an old CLI, Traefik, Portainer, an SDK, a CI plugin) uses an Engine API version older than the daemon's minimum. Upgrade the client, or, as a stopgap, lower the daemon's minimum API version."
tldr: "Find which client is failing (`docker version` shows both sides) and upgrade it: newer Docker CLI, newer image of Traefik/Portainer/Watchtower, newer Docker SDK or Testcontainers. Setting `DOCKER_API_VERSION` on the client can't help here. On Docker Engine 29.0 to 29.2, upgrading the engine to 29.3+ lowers the minimum to API 1.40. Temporary workaround for even older clients: start dockerd with `DOCKER_MIN_API_VERSION=1.24` via a systemd override."
keywords: docker client version is too old minimum supported api version is 1.44 please upgrade your client docker engine 29 traefik portainer watchtower testcontainers docker sdk DOCKER_MIN_API_VERSION api version
related: [docker-client-version-is-too-new, docker-cannot-connect-to-the-docker-daemon, docker-permission-denied-docker-sock]
---
## What it means

Clients call the Docker Engine over a versioned REST API (`/v1.41/containers/json`). Each daemon release supports a range of API versions. Docker Engine 29 raised the minimum to API 1.44 (the API of Docker 25), so anything that hard-codes an older version was rejected. Engine 29.3.0 (March 2026) lowered the default minimum again, to API 1.40 (Docker 19.03), so upgrading the engine to 29.3 or later also fixes clients that use API 1.40 to 1.43. This hit many setups right after a routine `apt upgrade` of docker-ce, while the CLI kept working.

The opposite error, `client version is too new`, has its own page: [client version is too new](/docker/docker-client-version-is-too-new/).

## Step 1: find out which client is old

The daemon is usually fine; something that talks to it isn't. Check the Docker CLI first:

```bash
docker version
# Client: API version: 1.4x
# Server: API version: 1.5x (minimum version 1.44; 1.40 on Engine 29.3+)
```

If the CLI works, the error comes from another program using `/var/run/docker.sock`: look at whose logs show it. Typical culprits:

- reverse proxies and dashboards that read the socket: Traefik, Portainer, Watchtower, Homepage, Dozzle, cAdvisor,
- CI agents and plugins (Jenkins, GitLab runner, Drone),
- language SDKs pinned to an API version: docker-py, docker-java, Docker.DotNet, Testcontainers,
- an old `docker` CLI baked into a container image (`docker:20.10` in CI).

## Fix 1: upgrade the client

- **Containers**: pull a newer image tag and recreate, e.g. update the Traefik/Portainer image in your compose file, then `docker compose pull && docker compose up -d`.
- **SDKs**: upgrade the library (`pip install -U docker`, bump `testcontainers`/`docker-java` in your build) and remove any hard-coded `version="1.41"` argument; most SDKs can auto-negotiate.
- **CI images**: use a current `docker:` CLI image instead of an old pinned one.
- **Environment**: if `DOCKER_API_VERSION` is set to an old number, unset it; that variable forces the client onto that version.

```bash
env | grep DOCKER_API_VERSION
unset DOCKER_API_VERSION
```

## Fix 2 (stopgap): lower the daemon's minimum

If you can't upgrade the client yet, Docker Engine 29 still accepts older API versions when the daemon is started with the `DOCKER_MIN_API_VERSION` environment variable:

```bash
sudo systemctl edit docker
```

```ini
[Service]
Environment=DOCKER_MIN_API_VERSION=1.24
```

```bash
sudo systemctl restart docker
docker version     # Server "minimum version" should now show 1.24
```

Treat this as temporary and remove it once clients are updated.

## Fix 3 (stopgap): hold the engine version

If an upgrade broke production, you can downgrade to the previous engine and pin it until the clients are ready. On Debian/Ubuntu:

```bash
apt-cache madison docker-ce
sudo apt-get install docker-ce=<version> docker-ce-cli=<version>
sudo apt-mark hold docker-ce docker-ce-cli
```

Remember to `apt-mark unhold` later, otherwise you'll miss security updates.
