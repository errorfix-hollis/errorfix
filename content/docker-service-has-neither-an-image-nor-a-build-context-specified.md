---
error: "service has neither an image nor a build context specified"
error_full: |
  service "web" has neither an image nor a build context specified: invalid compose project
cat: docker
description: "Docker Compose found a service with no image: or build: key after merging all compose files. Usually it's an indentation mistake, a typo, or an override file used on its own. Here is how to find and fix it."
tldr: "Give the service an `image:` or a `build:` key at the same indentation as its other keys. Run `docker compose config` to see the merged file Compose actually uses. If the service is only defined in `docker-compose.override.yml` or another `-f` file, define it in the base file too, or pass both files: `docker compose -f compose.yaml -f compose.prod.yaml up`."
keywords: docker compose service has neither an image nor a build context specified invalid compose project override file indentation image build docker-compose.yml config
related: [docker-compose-additional-property-is-not-allowed, docker-compose-no-configuration-file-provided, docker-failed-to-read-dockerfile]
---
## What it means

Every Compose service needs to know where its container image comes from:

- `image: postgres:16` to pull or use an existing image, or
- `build: .` (or a `build:` block) to build one from a Dockerfile.

Compose loads and merges all compose files first, then validates each service. If a service ends up with neither key, the whole project is rejected. The service name in quotes tells you which one.

Always start by printing the merged configuration:

```bash
docker compose config
```

## Cause 1: the key is missing

```yaml
services:
  web:
    ports:
      - "8080:80"
  db:
    environment:
      POSTGRES_PASSWORD: example
```

Neither `web` nor `db` says which image to run. (A misspelled key such as `images:` gives `additional property images is not allowed` instead.)

### Fix 1

```yaml
services:
  web:
    build: .
    ports:
      - "8080:80"
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
```

Keep all keys of a service at the same indentation under the service name, and don't mix tabs and spaces. Paste the file into the [YAML validator](/tools/yaml-validator/) to check the structure.

## Cause 2: an override file used alone

Compose automatically merges `compose.yaml` (or `docker-compose.yml`) with `compose.override.yaml` / `docker-compose.override.yml`. Override files usually only add ports or environment variables:

```yaml
# docker-compose.override.yml
services:
  web:
    ports:
      - "3000:3000"
```

That's fine when merged with a base file that sets `build:` for `web`. It fails when:

- you run `docker compose -f docker-compose.override.yml up` on its own,
- the base file names the service differently (`app` vs `web`), or
- the base file is in another directory or has a different name.

### Fix 2

Pass every file explicitly, base first:

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

Make sure the service names match exactly across files. `docker compose config --services` lists the merged service names.

## Cause 3: `extends` points to the wrong service

A service that uses `extends:` gets its image or build from the referenced service. If that file path or service name is wrong, nothing is inherited.

```yaml
services:
  worker:
    extends:
      file: common.yaml
      service: base
```

### Fix 3

Check that `common.yaml` exists relative to the compose file and that `base` in it has an `image:` or `build:`.

## Converting a docker run command

If you are writing the compose file from a `docker run` command, the [docker run to compose converter](/tools/docker-run-to-compose/) generates the service with the `image:` key filled in.
