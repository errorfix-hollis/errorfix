---
error: "no space left on device (Docker)"
error_full: |
  failed to register layer: write /usr/lib/x86_64-linux-gnu/libLLVM.so: no space left on device
cat: docker
description: Docker has filled the disk with old images, containers, volumes and build cache. Check usage with docker system df and prune.
tldr: "Run `docker system df` to see what's using space, then `docker system prune` (add `-a` to also remove unused images, `--volumes` for unused anonymous volumes) and `docker builder prune`."
keywords: docker no space left on device prune images build cache overlay2 disk full var lib docker
related: [linux-no-space-left-on-device]
---
## What it means

The filesystem holding Docker's data (`/var/lib/docker` on Linux, a virtual disk on Docker Desktop) is full. Fresh installs of Docker Engine 29+ keep images and container layers in `/var/lib/containerd` instead.

## Step 1: see what's using space

```bash
docker system df
```

## Step 2: clean up

```bash
docker container prune      # stopped containers, including files written inside them
docker image prune -a       # images not used by any container
docker builder prune        # build cache (often the biggest)
docker volume prune         # unused anonymous volumes — check first, this deletes data!
```

Or all at once:

```bash
docker system prune -a
```

`--volumes` also removes unused anonymous volumes. Since Docker 23, unused *named* volumes are only removed by `docker volume prune -a`. Make sure no database you care about lives in one: a volume counts as unused as soon as its container is removed.

## Step 3: check the host disk

```bash
df -h /var/lib/docker /var/lib/containerd
sudo sh -c 'du -sh /var/lib/docker/* /var/lib/containerd'
```

Large container logs are a hidden culprit. Find them:

```bash
sudo sh -c 'du -sh /var/lib/docker/containers/*/*-json.log' | sort -h | tail
```

Limit log size in `/etc/docker/daemon.json` and restart Docker:

```json
{ "log-driver": "json-file", "log-opts": { "max-size": "10m", "max-file": "3" } }
```

This only applies to containers created afterwards, so recreate the existing ones. Restarting Docker stops running containers unless `live-restore` is on.

## Docker Desktop (macOS / Windows)

The virtual disk has a fixed maximum. After pruning, raise *Disk usage limit* in *Settings → Resources → Advanced* if needed (Mac, Linux and Windows with Hyper-V; the WSL 2 backend doesn't have this setting).

## Inodes

If `df -h` shows free space but you still get the error, check inodes with `df -i`. Millions of small files in images or volumes can use them up; pruning helps here too.

## Move Docker's data directory

If the root partition is small, put Docker on a bigger disk: stop Docker (`sudo systemctl stop docker docker.socket`), copy the data with `sudo cp -a /var/lib/docker /mnt/big/docker`, set `"data-root": "/mnt/big/docker"` in `daemon.json`, and start it again. Keep the old folder until you've checked that everything is there.

If your images are in `/var/lib/containerd`, `data-root` doesn't move them. Set `root = "/mnt/big/containerd"` in `/etc/containerd/config.toml` for that, after stopping Docker and containerd and copying that folder the same way.
