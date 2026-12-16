---
error: "ERROR: Multi-platform build is not supported for the docker driver"
error_full: |
  ERROR: Multi-platform build is not supported for the docker driver.
  Switch to a different driver, or turn on the containerd image store, and try again.
  Learn more at https://docs.docker.com/go/build-multi-platform/
cat: docker
description: "You ran `docker buildx build --platform linux/amd64,linux/arm64` with the default `docker` builder, which can only produce single-platform images in the classic image store. Use a `docker-container` builder, or enable the containerd image store."
tldr: "Create and select a container builder: `docker buildx create --name multi --driver docker-container --use --bootstrap`, then `docker buildx build --platform linux/amd64,linux/arm64 -t user/app:1.0 --push .` Or enable the containerd image store (Docker Desktop: Settings → General → Use containerd for pulling and storing images)."
keywords: docker buildx multi-platform build is not supported for the docker driver switch to a different driver containerd image store docker-container driver platform linux/amd64 linux/arm64 qemu binfmt push load
related: [docker-requested-image-platform-does-not-match-host-platform, docker-exec-format-error, docker-no-matching-manifest]
---
## What it means

`docker buildx` runs builds on a *builder*. The default builder uses the `docker` driver, which is BuildKit built into the Docker daemon and stores results in the daemon's image store. The classic image store holds one platform per image tag, so it can't hold a multi-platform image (a manifest list with an amd64 and an arm64 variant). Asking for more than one `--platform` with that builder fails with this error.

See what you have:

```bash
docker buildx ls      # the * marks the active builder, with its driver
```

## Fix 1: use a docker-container builder

```bash
docker buildx create --name multi --driver docker-container --use --bootstrap
docker buildx build --platform linux/amd64,linux/arm64 \
  -t youruser/app:1.0 --push .
```

The `docker-container` driver runs BuildKit in its own container and can build manifest lists. Its output isn't in your local `docker images` automatically, so choose where it goes:

- `--push` — push the multi-platform image to a registry (most common; log in first with `docker login`).
- `--load` — load into the local image store. With the classic store this works only for a **single** platform.
- `-o type=oci,dest=app.tar` — write an OCI archive file.

Switch back to the default builder any time with `docker buildx use default`.

## Fix 2: turn on the containerd image store

The containerd image store can hold multi-platform images, so the default builder can then build them and `--load` works for several platforms.

- **Docker Desktop:** Settings → General → enable *Use containerd for pulling and storing images*, then Apply & restart.
- **Docker Engine on Linux:** add to `/etc/docker/daemon.json` and restart:

```json
{
  "features": {
    "containerd-snapshotter": true
  }
}
```

```bash
sudo systemctl restart docker
docker info | grep -i 'storage driver'
```

Switching image stores hides images and containers from the old store (they aren't deleted, but you'll need to pull or rebuild), so plan for that on machines with lots of local state.

## Building for other CPUs needs emulation (or native nodes)

Building `linux/arm64` on an amd64 machine (or the reverse) runs the `RUN` steps under QEMU. Docker Desktop includes it. On Linux, install the binfmt handlers if `docker buildx ls` doesn't list the platform you need:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Emulated builds are slow. For heavy compile steps, consider cross-compiling in the Dockerfile using the `BUILDPLATFORM`/`TARGETPLATFORM` build args, or add a native arm64 node to the builder with `docker buildx create --append`.

## In CI (GitHub Actions)

The usual setup is `docker/setup-qemu-action` followed by `docker/setup-buildx-action` (which creates a `docker-container` builder) before `docker/build-push-action` with `platforms: linux/amd64,linux/arm64` and `push: true`.

## Only need one platform?

If you just want an image for a different single architecture, pass one value, e.g. `--platform linux/amd64`. That works with the default `docker` driver and loads straight into `docker images`.
