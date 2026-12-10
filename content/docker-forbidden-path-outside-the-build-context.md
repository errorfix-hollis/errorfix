---
error: "COPY failed: forbidden path outside the build context"
error_full: |
  Step 4/7 : COPY ../shared /app/shared
  COPY failed: forbidden path outside the build context: ../shared ()
cat: docker
description: "A `COPY` or `ADD` in your Dockerfile points at a path outside the build context (for example `../shared`). Docker only sends the context directory to the builder, so it can't reach parent folders."
tldr: "Build from a higher directory and point at the Dockerfile with `-f`: `docker build -f app/Dockerfile .` and change the COPY to `COPY shared /app/shared`. In Compose set `context: ..` and `dockerfile: app/Dockerfile`. With BuildKit you can also pass an extra context: `docker build --build-context shared=../shared .` and `COPY --from=shared . /app/shared`."
keywords: docker copy failed forbidden path outside the build context dockerfile copy parent directory ../ build context compose context dockerfile -f buildkit build-context symlink monorepo
related: [docker-build-copy-failed-file-not-found, docker-failed-to-compute-cache-key-not-found, docker-failed-to-read-dockerfile]
---
## What it means

The last argument of `docker build` (often `.`) is the **build context**: the only files the builder can see. Paths in `COPY`/`ADD` are relative to the context, not to the Dockerfile, and they can't escape it with `../`.

The classic builder reports `forbidden path outside the build context`. BuildKit (the default since Docker 23) treats `../` as the context root, so the same mistake usually shows up as `failed to compute cache key: ... not found` instead. The fixes below apply to both.

Example monorepo:

```
repo/
├── shared/
└── app/
    └── Dockerfile    # COPY ../shared /app/shared  <- fails
```

## Fix 1: use a higher directory as context and `-f`

Run the build from `repo/`:

```bash
cd repo
docker build -f app/Dockerfile -t app .
```

and make paths relative to `repo/`:

```dockerfile
COPY shared /app/shared
COPY app/ /app/
```

Add a `.dockerignore` in `repo/` so you don't send `node_modules`, `.git` and other folders to the builder:

```
**/node_modules
.git
```

With BuildKit, a `Dockerfile`-specific ignore file next to it (`app/Dockerfile.dockerignore`) is also supported.

## Fix 2: Docker Compose

```yaml
services:
  app:
    build:
      context: ..            # relative to the compose file
      dockerfile: app/Dockerfile
```

`dockerfile` is relative to `context`. Update the `COPY` paths the same way as in Fix 1.

## Fix 3: additional build contexts (BuildKit)

Keep `app/` as the main context and add the shared folder as a named context:

```bash
docker buildx build --build-context shared=../shared -t app app/
```

```dockerfile
# syntax=docker/dockerfile:1
COPY --from=shared . /app/shared
```

In Compose:

```yaml
services:
  app:
    build:
      context: .
      additional_contexts:
        shared: ../shared
```

## Fix 4: copy the files in before building

For CI scripts, copying the needed files into the context first is simple and explicit:

```bash
cp -r ../shared ./shared
docker build -t app .
```

Add `shared/` to `.gitignore` if it's only a build artifact.

## Symlinks don't help

A symlink inside the context that points outside it (`app/shared -> ../shared`) is copied as a link, not followed, so the files are missing in the image. Use one of the fixes above.

## Absolute paths

`COPY /home/me/config.json /app/` doesn't read from your host's root either; a leading `/` still means the context root. Move the file into the context or use Fix 3.
