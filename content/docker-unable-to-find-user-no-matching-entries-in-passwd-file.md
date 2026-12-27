---
error: "unable to find user app: no matching entries in passwd file"
error_full: |
  docker: Error response from daemon: unable to find user app: no matching entries in passwd file.
  Error response from daemon: unable to find user node: no matching entries in passwd file
cat: docker
description: "Docker was told to run the container as a user name (via `USER`, `--user` or `user:` in Compose) that doesn't exist in the image's /etc/passwd. Here's how to create the user in the Dockerfile or switch to a numeric UID."
tldr: "Either create the user in the image before `USER`: Debian/Ubuntu `RUN useradd -m -u 1000 app`, Alpine `RUN adduser -D -u 1000 app`; or run with a numeric ID that needs no passwd entry: `docker run --user 1000:1000 ...` / Compose `user: \"1000:1000\"`. Check the image's users with `docker run --rm --entrypoint cat IMAGE /etc/passwd`."
keywords: docker unable to find user no matching entries in passwd file USER dockerfile --user compose user useradd adduser alpine uid gid 1000 distroless node user docker exec -u
related: [docker-exec-entrypoint-permission-denied, docker-oci-runtime-create-failed-executable-file-not-found, linux-useradd-user-already-exists]
---
## What it means

When a container starts with a *user name* (not a number), Docker looks that name up in the image's own `/etc/passwd` to get the UID, GID and home directory. Your host's users don't matter. If the name isn't in the image's file, the container never starts and you get this error.

The name comes from one of these:

- `USER app` in the Dockerfile (or a base image)
- `docker run --user app` / `-u app`
- `user: app` in `docker-compose.yml`
- `docker exec -u app <container> ...`

See which users the image has:

```bash
docker run --rm --entrypoint cat myimage /etc/passwd
```

(For images without `cat`, such as distroless or scratch, use `docker create` + `docker cp <id>:/etc/passwd -`.)

## Fix 1: create the user in the Dockerfile

Create it before the `USER` line, in the same stage you run:

```dockerfile
# Debian / Ubuntu based
FROM python:3.12-slim
RUN groupadd -g 1000 app && useradd -m -u 1000 -g app app
USER app
```

```dockerfile
# Alpine based (BusyBox adduser)
FROM node:20-alpine
RUN addgroup -g 1001 -S app && adduser -S -D -u 1001 -G app app
USER app
```

On Alpine, `useradd` isn't available unless you install the `shadow` package, so use `adduser`/`addgroup`. Note that the official `node` images already include a `node` user with UID 1000, so `USER node` works there without creating anything, and creating another user with UID 1000 fails.

## Fix 2: user created in another build stage

In a multi-stage build, a user created in the `builder` stage does not exist in the final stage. Each `FROM` starts with that base image's `/etc/passwd`. Repeat the `useradd`/`adduser` in the final stage, or copy the files:

```dockerfile
FROM debian:12-slim AS base
RUN useradd -u 10001 app

FROM scratch
COPY --from=base /etc/passwd /etc/passwd
COPY --from=base /etc/group /etc/group
COPY --chown=10001:10001 app /app
USER app
ENTRYPOINT ["/app"]
```

## Fix 3: use a numeric UID:GID instead

A numeric user needs no passwd entry at all:

```bash
docker run --user 1000:1000 myimage
docker run --user "$(id -u):$(id -g)" -v "$PWD:/work" myimage
```

```yaml
services:
  app:
    image: myimage
    user: "1000:1000"
```

```dockerfile
USER 10001:10001
```

The process runs fine, but tools that look up the user (shells showing `I have no name!`, programs that need `$HOME`) may complain. Set `HOME` explicitly if needed: `-e HOME=/tmp`. Make sure files the app writes to are owned by or writable for that UID.

## Fix 4: a typo or a user on the host only

`--user www` vs `www-data`, or a name that exists on your host (`--user $USER`) but not in the image. Use the numeric form from Fix 3 for "same user as on the host".

## Fix 5: Compose `user:` overriding the Dockerfile

If the image works with `docker run` but not with Compose, check for a `user:` key in the Compose file (or an override file). Compose's setting replaces the Dockerfile's `USER`.

After changing the Dockerfile, rebuild: `docker build --no-cache -t myimage .` or `docker compose up --build`.
