---
error: "Error response from daemon: No such image"
error_full: |
  Error response from daemon: No such image: myapp:latest
cat: docker
description: "The Docker daemon you're talking to has no image with that exact name and tag. The tag is wrong, the image was built somewhere else (another builder, context or daemon), or it was removed."
tldr: "List what the daemon actually has: `docker images | grep myapp`. Use the exact `repository:tag` or the image ID. If you built with `docker buildx build`, add `--load` so the image lands in the local image store. Check `docker context ls` to make sure you're on the same daemon you built on."
keywords: docker error response from daemon no such image rmi tag save inspect buildx load docker context compose image not found latest tag podman rootless
related: [docker-manifest-unknown, docker-pull-access-denied-repository-does-not-exist, docker-invalid-reference-format]
---
## What it means

Commands that work on local images (`docker rmi`, `docker tag`, `docker save`, `docker image inspect`, `docker history`, `docker push`) look the name up in the **local image store** of the current daemon. Nothing is pulled. If no image matches exactly, you get `No such image`.

Start with what's actually there:

```bash
docker images
docker images --digests | grep myapp
docker context ls        # which daemon am I talking to?
```

## Cause 1: wrong tag (often the implicit `:latest`)

`myapp` means `myapp:latest`. If you built `docker build -t myapp:1.4 .`, then `docker tag myapp registry/myapp` fails because `myapp:latest` doesn't exist.

```bash
docker tag myapp:1.4 registry.example.com/myapp:1.4
```

You can always use the image ID from `docker images` instead of the name:

```bash
docker rmi 3f1c2a9e8b7d
```

Remember that names are lowercase and include the registry/namespace: `ghcr.io/me/app:dev` and `app:dev` are different images.

## Cause 2: built with buildx but not loaded

With a `docker-container` (or Kubernetes) builder, `docker buildx build` keeps the result in the builder's cache and only prints a warning that nothing was exported. Load it into Docker:

```bash
docker buildx build --load -t myapp:latest .
# or push straight to a registry
docker buildx build --push -t registry.example.com/myapp:latest .
```

Check which builder is active with `docker buildx ls` (the `*` marks the current one). Multi-platform builds (`--platform linux/amd64,linux/arm64`) may not be loadable into the classic image store; push them to a registry instead.

## Cause 3: different daemon or context

The image exists, just not on this daemon:

- `docker context use default` vs a remote/Desktop context.
- Rootless Docker and the system daemon have separate image stores; `sudo docker images` and `docker images` can show different lists.
- Docker Desktop and a Docker Engine installed inside WSL are separate.
- Podman and Docker don't share images.
- Minikube/kind clusters have their own runtime; use `minikube image load myapp:latest` or `kind load docker-image myapp:latest`.

## Cause 4: the image was removed

`docker system prune -a` or `docker image prune -a` removes all images not used by a container. CI runners often start with an empty store. Rebuild or pull it:

```bash
docker pull registry.example.com/myapp:latest
```

## Cause 5: Docker Compose

`docker compose up` with `image: myapp:latest` and no `build:` section tries to **pull** it, which gives `pull access denied` rather than `No such image`. If you want Compose to build it, add a build section:

```yaml
services:
  app:
    build: .
    image: myapp:latest
```

Then `docker compose build` (or `docker compose up --build`). Convert a long `docker run` command into a Compose service with the [docker run to Compose converter](/tools/docker-run-to-compose/).

## Cause 6: removing an image that "isn't there"

`docker rmi` on a name you already removed returns `No such image`. In scripts, ignore the error explicitly: `docker rmi myapp:old 2>/dev/null || true`.
