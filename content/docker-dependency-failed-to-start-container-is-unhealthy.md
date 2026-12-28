---
error: "dependency failed to start: container is unhealthy"
error_full: |
  dependency failed to start: container myapp-db-1 is unhealthy
  dependency failed to start: container myapp-db-1 has no healthcheck configured
  dependency failed to start: container myapp-db-1 exited (1)
cat: docker
description: "A service with `depends_on: condition: service_healthy` wasn't started because the healthcheck of its dependency kept failing. Read the healthcheck's output with docker inspect, then fix the test command or give the service more time with start_period."
tldr: "See why the check fails: `docker inspect --format '{{json .State.Health}}' myapp-db-1` and `docker compose logs db`. If the test command is wrong or missing from the image, fix it. If the service is only slow to start, add `start_period: 60s` to its `healthcheck`."
keywords: docker compose dependency failed to start container is unhealthy depends_on condition service_healthy healthcheck start_period retries pg_isready mysqladmin ping postgres mysql
related: [docker-container-is-restarting-wait-until-the-container-is-running, docker-container-is-not-running, docker-oci-runtime-exec-failed]
---
## What it means

Your compose file has something like this:

```yaml
services:
  web:
    depends_on:
      db:
        condition: service_healthy
```

Compose started `db` and waited for its healthcheck to pass. The check failed `retries` times in a row, Docker marked the container `unhealthy`, and Compose gave up on `web`. The problem is in `db` or its healthcheck, not in `web`.

## Step 1: read the healthcheck output

Docker stores what the test command printed:

```bash
docker compose ps -a
docker inspect --format '{{json .State.Health}}' myapp-db-1
docker compose logs db
```

Then run the same test by hand and look at the exit code (0 is healthy):

```bash
docker compose exec db sh -c 'pg_isready -U postgres; echo "exit: $?"'
```

## Cause 1: the test command doesn't exist in the image

The test runs *inside* the container. A check using `curl` fails if the image doesn't contain curl, which is common for slim and Alpine images. The health log then shows a "not found" error. Install the tool in your Dockerfile or use one the image has. On Alpine, BusyBox provides `wget`:

```yaml
healthcheck:
  test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1:3000/health || exit 1"]
```

Use the port the app listens on inside the container, not the published host port.

## Cause 2: the service needs more time

By default a check runs every 30 seconds with 3 retries and no start period. A first start that initialises a database or runs migrations can take longer than your settings allow. Failures during `start_period` don't count:

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
  interval: 10s
  timeout: 5s
  retries: 5
  start_period: 60s
```

## Cause 3: variables in the test are empty

Compose replaces `$VAR` with values from your host or `.env` file before the container sees it. To use the container's own variable, write `$$`, as in the example above. A list starting with `"CMD"` doesn't run a shell, so variables aren't expanded there. Use `"CMD-SHELL"`.

## Cause 4: the service itself is broken

`mysqladmin ping` and `pg_isready` only report whether the server answers; they succeed even with a wrong password. If they keep failing, the server itself isn't reachable.

If `docker compose logs db` shows a crash, a wrong password or a permission error, fix that first. With `exited (1)` instead of `is unhealthy`, the container stopped completely, so the logs are the place to look.

## "has no healthcheck configured"

`service_healthy` needs a healthcheck, from the compose file or the image. Add one, or use `condition: service_started` if you don't need to wait until it's ready.

## Working MySQL example

```yaml
services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: example
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 60s
```

`-h 127.0.0.1` forces a TCP connection. During first-time setup the image runs a temporary server with networking off, and a check through the socket could report healthy too early.

Broken indentation under `healthcheck` is easy to miss: paste the file into the [YAML validator](/tools/yaml-validator/) or run `docker compose config`.
