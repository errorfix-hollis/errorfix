---
error: "Mounts denied: The path is not shared from the host and is not known to Docker"
error_full: |
  docker: Error response from daemon: Mounts denied:
  The path /opt/myapp/config is not shared from the host and is not known to Docker.
  You can configure shared paths from Docker -> Preferences... -> Resources -> File Sharing.
cat: docker
description: "Docker Desktop runs containers in a VM and can only bind-mount host folders that are in its File Sharing list. The folder you mounted (often outside your home directory) isn't in that list."
tldr: "Open Docker Desktop → Settings → Resources → File sharing, add the folder (or a parent) and click Apply & restart. Or move the project under your home folder (e.g. /Users/you/...), which is shared by default."
keywords: docker mounts denied path is not shared from the host is not known to docker file sharing docker desktop mac preferences resources bind mount volume compose
related: [docker-bind-source-path-does-not-exist, docker-are-you-trying-to-mount-a-directory-onto-a-file, docker-cannot-connect-to-the-docker-daemon]
---
## What it means

On macOS (and Docker Desktop in general), the Docker engine runs inside a lightweight Linux VM, not on your machine directly. A bind mount like `-v /opt/myapp/config:/config` has to be passed through from the host into that VM. Docker Desktop only does that for directories listed under **File sharing**. Anything else is refused with `Mounts denied`.

On macOS the default list typically includes `/Users`, `/Volumes`, `/private`, `/tmp` and `/var/folders`. Paths like `/opt`, `/usr/local`, `/srv` or a custom top-level folder aren't shared.

This is a Docker Desktop message. Docker Engine installed directly on Linux has no such restriction (it shows [bind source path does not exist](/docker/docker-bind-source-path-does-not-exist/) for missing paths instead).

## Fix 1: add the folder to File sharing

1. Open Docker Desktop.
2. Go to **Settings** (gear icon) → **Resources** → **File sharing**.
3. Add the directory from the error, or a parent such as `/opt`.
4. Click **Apply & restart**.

Then rerun the command. Sharing a parent covers all its subfolders.

## Fix 2: keep projects under your home directory

The simplest long-term setup is to keep code and config under `/Users/<you>/` (macOS) or your Windows user profile, which are shared by default. Use paths relative to the project in Compose:

```yaml
services:
  web:
    image: nginx
    volumes:
      - ./config:/etc/nginx/conf.d:ro
```

Compose resolves `./config` relative to the `compose.yaml` file.

## Fix 3: other Docker Desktop alternatives

Colima, Rancher Desktop, OrbStack and Podman machine also run a VM and only mount certain host directories (usually your home directory) by default. Check their configuration for mounted paths if you use one of them instead of Docker Desktop.

## Windows

With the WSL 2 backend, keep projects inside the WSL filesystem (e.g. `~/project` in Ubuntu) and run `docker` from the WSL shell. This avoids sharing issues and is much faster than mounting from `C:\`.
