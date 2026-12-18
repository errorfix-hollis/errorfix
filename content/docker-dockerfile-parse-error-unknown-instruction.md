---
error: "dockerfile parse error on line 5: unknown instruction"
error_full: |
  ERROR: failed to solve: dockerfile parse error on line 5: unknown instruction: apt-get
  Error response from daemon: dockerfile parse error line 1: unknown instruction: SERVICES:
cat: docker
description: "A line in the Dockerfile doesn't start with a valid instruction (FROM, RUN, COPY, ...). Almost always a multi-line RUN is missing a trailing backslash, or the file passed to the build isn't a Dockerfile at all."
tldr: "Look at the line number: if it shows a shell command (`apt-get`, `&&`, `npm`), the previous line needs a trailing `\\` with nothing after it (no spaces, no comment). Fix typos in instruction names. If it shows `SERVICES:` or `VERSION:`, you passed a compose file: use `docker compose build` instead of `docker build -f compose.yaml`."
keywords: docker dockerfile parse error unknown instruction failed to solve line continuation backslash run multi-line apt-get trailing whitespace docker build compose yaml heredoc
related: [docker-failed-to-read-dockerfile, docker-failed-to-solve-did-not-complete-successfully, docker-build-copy-failed-file-not-found]
---
## What it means

Every non-comment line of a Dockerfile must begin with an instruction: `FROM`, `RUN`, `CMD`, `LABEL`, `EXPOSE`, `ENV`, `ADD`, `COPY`, `ENTRYPOINT`, `VOLUME`, `USER`, `WORKDIR`, `ARG`, `ONBUILD`, `STOPSIGNAL`, `HEALTHCHECK`, `SHELL`, plus the deprecated `MAINTAINER` (instructions are case-insensitive). A line only belongs to the previous instruction when that instruction ends with a line-continuation backslash. The error names the line and the word Docker didn't recognise.

## Cause 1: missing backslash in a multi-line RUN

```dockerfile
RUN apt-get update &&
    apt-get install -y curl      # line 5: unknown instruction: apt-get
```

Each continued line needs `\` at the very end:

```dockerfile
RUN apt-get update && \
    apt-get install -y curl && \
    rm -rf /var/lib/apt/lists/*
```

## Cause 2: something after the backslash

The backslash must be the last character on the line. A trailing space or tab, or an inline comment, breaks the continuation:

```dockerfile
RUN apt-get update && \   # install curl      <- breaks it
    apt-get install -y curl
```

Find trailing whitespace after backslashes:

```bash
grep -nE '\\[[:space:]]+$' Dockerfile
```

Comments on their own line inside a continued RUN are fine; `#` only starts a comment at the beginning of a line.

You can also check line endings and whitespace with the [line ending and whitespace inspector](/tools/line-ending-whitespace-inspector/).

## Cause 3: a typo in the instruction

```dockerfile
COPPY . /app          # unknown instruction: COPPY
ENTRY_POINT ["node"]  # unknown instruction: ENTRY_POINT
```

Also check for instructions that don't exist, like `ENV_FILE` or `MKDIR`, and lines that were meant to be shell commands without `RUN` in front.

## Cause 4: you built a compose file or other YAML

```bash
docker build -f docker-compose.yml .
# dockerfile parse error line 1: unknown instruction: SERVICES:
```

`docker build` only reads Dockerfiles. Build compose services with:

```bash
docker compose build
```

and point compose at the Dockerfile with `build: { context: ., dockerfile: Dockerfile }`.

## Cause 5: heredocs on an old builder

Heredoc syntax needs BuildKit:

```dockerfile
# syntax=docker/dockerfile:1
RUN <<EOT
apt-get update
apt-get install -y curl
EOT
```

The legacy builder (`DOCKER_BUILDKIT=0`, or very old Docker versions) doesn't understand it and reports the lines inside as unknown instructions. Use BuildKit (`docker buildx build`, default in current Docker) or rewrite as a normal `RUN` with backslashes.

## Cause 6: a stray ARG / ENV value on its own line

Long `ENV` or `LABEL` values split across lines need backslashes too:

```dockerfile
LABEL org.opencontainers.image.title="api" \
      org.opencontainers.image.version="1.2.0"
```
