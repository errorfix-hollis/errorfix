---
error: "Error response from daemon: Container is restarting, wait until the container is running"
error_full: |
  Error response from daemon: Container 3f2a9c1b7d4e is restarting, wait until the container is running
cat: docker
description: "You tried docker exec (or attach) on a container that keeps crashing and being restarted by its restart policy. Read its logs to find the crash, stop the restart loop, and debug it with a shell."
tldr: "The container is crash-looping. Run `docker logs --tail 100 <name>` to see why it exits, and `docker inspect -f '{{.State.ExitCode}}' <name>` for the exit code. Stop the loop with `docker update --restart=no <name> && docker stop <name>`, then debug with `docker run -it --rm --entrypoint sh <image>`."
keywords: docker error response from daemon container is restarting wait until the container is running restart always unless-stopped crash loop docker exec logs exit code entrypoint compose
related: [docker-container-is-not-running, docker-container-exited-with-code-137, docker-exec-entrypoint-permission-denied]
---
## What it means

`docker exec` only works on a running container. This container has a restart policy (`always`, `unless-stopped` or `on-failure`), its main process keeps exiting, and Docker keeps starting it again. Between attempts it is in the *restarting* state, so exec is refused.

Confirm it:

```bash
docker ps -a --filter name=myapp
# STATUS: Restarting (1) 5 seconds ago
```

The number in brackets is the last exit code. Exec is not the fix; finding why the process exits is.

## Fix 1: read the logs

```bash
docker logs --tail 100 myapp
docker compose logs --tail 100 myapp     # with Compose
docker inspect -f '{{.State.ExitCode}} {{.State.Error}} {{.RestartCount}}' myapp
```

Common exit codes:

- `1` or `2`: the app crashed or got bad arguments/config (look at the log lines).
- `126` / `127`: entrypoint not executable / not found.
- `137`: killed, usually out of memory (see [exited with code 137](/docker/docker-container-exited-with-code-137/)).
- `0` with a restart loop: the main process finished normally, e.g. a script that ends, or a service that daemonizes into the background.

## Fix 2: stop the restart loop

```bash
docker update --restart=no myapp
docker stop myapp
```

With Compose, remove or change `restart:` in the service temporarily, then `docker compose up -d`.

## Fix 3: debug with a shell instead of the real command

Start a fresh container from the same image, overriding the entrypoint so it does not crash:

```bash
docker run -it --rm --entrypoint sh myimage      # or bash if the image has it
```

Compose:

```bash
docker compose run --rm --entrypoint sh myapp
```

Inside, run the original command by hand and watch the error. Check the image's default command with `docker inspect -f '{{.Config.Entrypoint}} {{.Config.Cmd}}' myimage`.

To look at files of the crashed container itself, copy them out (works on stopped containers): `docker cp myapp:/app/logs ./logs`.

## Common root causes

**Missing environment variables or config.** Databases such as `postgres` and `mysql` exit at once without a password variable (`POSTGRES_PASSWORD`, `MYSQL_ROOT_PASSWORD`). Check `docker inspect -f '{{.Config.Env}}' myapp`.

**A dependency is not reachable yet.** The app exits because the database is still starting. In Compose use a healthcheck and `depends_on: { db: { condition: service_healthy } }`, or add retries in the app.

**Bad volume data or permissions.** A data directory created by another version or owned by the wrong user makes databases exit. The log usually says so; fix ownership or use a fresh volume.

**The process does not stay in the foreground.** Commands like `nginx` without `-g 'daemon off;'` or `service x start` return immediately and the container exits with 0. Run the process in the foreground.

**Windows line endings in the entrypoint script** give `exec ... no such file or directory`; convert with `dos2unix entrypoint.sh`.

After fixing, set the restart policy back: `docker update --restart=unless-stopped myapp`.
