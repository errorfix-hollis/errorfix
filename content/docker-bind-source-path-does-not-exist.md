---
error: "invalid mount config for type \"bind\": bind source path does not exist"
error_full: |
  docker: Error response from daemon: invalid mount config for type "bind": bind source path does not exist: /home/me/app/data.
  See 'docker run --help'.
cat: docker
description: "A bind mount points at a host path that doesn't exist from the Docker daemon's point of view. With --mount (and Compose with create_host_path: false) Docker won't create it for you, and on Docker Desktop, remote contexts or snap installs the daemon may not see your path at all."
tldr: "Create the directory first (`mkdir -p ./data`) and pass an absolute path: `--mount type=bind,source=\"$(pwd)\"/data,target=/data`. On Docker Desktop make sure the folder is under a shared path (Settings → Resources → File sharing). On Git Bash for Windows, prefix the command with `MSYS_NO_PATHCONV=1`."
keywords: docker invalid mount config for type bind source path does not exist mount type=bind -v volume docker compose volumes docker desktop file sharing wsl git bash msys_no_pathconv snap docker remote context absolute path
related: [docker-compose-service-refers-to-undefined-volume, docker-build-copy-failed-file-not-found, docker-permission-denied-docker-sock]
---
## What it means

A bind mount maps a path on the **Docker host** into the container. The daemon checks that the source path exists when it creates the container. Two details explain most cases:

- `-v /host/path:/container/path` **creates** a missing host directory (owned by root). `--mount type=bind,...` does **not**. It fails with this error instead.
- The path is checked by the *daemon*, not your shell. With Docker Desktop, a remote `DOCKER_HOST` or a context pointing at another machine, the daemon's filesystem isn't necessarily yours.

## Cause 1: the directory or file really doesn't exist

A typo, a relative path resolved from a different directory, or a file that is created by a later step.

**Fix:** create it and use an absolute path:

```bash
mkdir -p "$(pwd)/data"
docker run --mount type=bind,source="$(pwd)"/data,target=/data myimage
```

Pass an absolute `source` path (`"$(pwd)"/data`) so it doesn't depend on how relative paths are resolved. When mounting a single file (a config file, for example), create the file first. If it's missing, `-v` would create a *directory* with that name instead.

## Cause 2: Docker Compose

Compose resolves relative paths from the directory of the compose file:

```yaml
services:
  app:
    image: myimage
    volumes:
      - ./data:/data                 # short syntax: created if missing
      - type: bind                   # long syntax
        source: ./config
        target: /etc/app
```

Current Compose versions also create a missing source with the long syntax, because `create_host_path` defaults to `true`. If your file sets it to `false`, or you use an older Compose v2 release where the default wasn't applied, create the source beforehand or set the option explicitly:

```yaml
      - type: bind
        source: ./config
        target: /etc/app
        bind:
          create_host_path: true
```

Run `docker compose config` to see the absolute paths Compose actually uses.

## Cause 3: Docker Desktop can't see the path

On macOS and Windows the daemon runs in a VM and only sees shared folders.

**Fix:** in Docker Desktop, open *Settings → Resources → File sharing* and add the parent folder (on macOS, `/Users` is shared by default). On Windows with WSL 2, keep projects inside the WSL filesystem (`/home/<you>/...`) and run docker from the WSL shell. Mixing a Windows path in one shell with a Linux path in another is a common source of this error.

## Cause 4: Git Bash on Windows rewrote the path

Git Bash (MSYS) converts arguments that look like Unix paths into Windows paths, which breaks `-v` and `--mount` values.

```bash
MSYS_NO_PATHCONV=1 docker run -v "$(pwd)"/data:/data myimage
```

Or use PowerShell: `docker run -v ${PWD}/data:/data myimage`.

## Cause 5: the daemon is on another machine or in a sandbox

- **Remote context or `DOCKER_HOST`:** the path must exist on the remote host. Check with `docker context ls`. Copy the files there, or use a named volume or `docker cp` instead of a bind mount.
- **Docker installed as a snap (Ubuntu):** the snap is confined and may not be allowed to access paths outside your home directory, such as `/mnt` or `/media`. Move the data under `$HOME`, or install Docker from Docker's apt repository.
- **Rootless Docker:** the daemon runs as your user, so the path must be accessible to your user.

## Check what the daemon sees

```bash
docker run --rm -v /:/host alpine ls -la /host/home/me/app
```

If the directory is missing in that listing, the daemon's host and your shell aren't the same machine or filesystem.
