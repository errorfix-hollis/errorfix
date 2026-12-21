---
error: "Error response from daemon: Container is not running"
error_full: |
  Error response from daemon: Container 3f1c2a9b7d4e is not running
cat: docker
description: "You ran `docker exec` (or `docker attach`/`docker cp` into a process) against a container whose main process has already exited. A container only runs as long as its main command (PID 1) runs."
tldr: "Check why it stopped: `docker ps -a` and `docker logs <container>`. Start it again with `docker start <container>`, then `docker exec -it <container> sh`. If the main command exits immediately (e.g. an image whose default CMD is a shell, or a crashing app), give it a long-running command: `docker run -d --name c image sleep infinity`, or debug with `docker run -it --entrypoint sh image`."
keywords: docker error response from daemon container is not running docker exec exited status pid 1 docker start docker logs entrypoint sleep infinity restart
related: [docker-no-such-container, docker-container-exited-with-code-137, docker-oci-runtime-exec-failed]
---
## What it means

`docker exec` starts an extra process inside a *running* container. A container's lifetime is tied to its main process (the image's `ENTRYPOINT`/`CMD`). As soon as that process exits, for any reason, the container stops and there is nothing to exec into.

Find out what state it's in and why:

```bash
docker ps -a --filter name=mycontainer     # STATUS shows "Exited (code) ..."
docker logs --tail 50 mycontainer
docker inspect -f '{{.State.ExitCode}} {{.State.Error}} {{.State.OOMKilled}}' mycontainer
```

## Cause 1: it simply stopped

The host rebooted, someone ran `docker stop`, or the daemon restarted. Start it again:

```bash
docker start mycontainer
docker exec -it mycontainer sh
```

To have it come back automatically, recreate it with a restart policy (`--restart unless-stopped`, or `restart: unless-stopped` in Compose).

## Cause 2: the main command finishes immediately

Images like `ubuntu`, `alpine` or `python` default to a shell or REPL. Run detached without a terminal, the shell sees no input and exits at once:

```bash
docker run -d --name test ubuntu      # exits in a second
docker exec -it test bash             # -> Container is not running
```

Either keep a TTY open, or run a command that never ends:

```bash
docker run -dit --name test ubuntu                 # -i -t keeps bash alive
docker run -d --name test ubuntu sleep infinity    # explicit long-running process
```

In Compose:

```yaml
services:
  dev:
    image: ubuntu
    command: sleep infinity
```

## Cause 3: the app crashes on startup

If `docker logs` shows a stack trace, missing env var, "exec format error" or permission error, the application died and the container went down with it. Fix the underlying error. To look around inside the image without the crashing command, override the entrypoint:

```bash
docker run --rm -it --entrypoint sh myimage
```

For an existing stopped container you can't exec, but you can copy files out of it:

```bash
docker cp mycontainer:/app/logs ./logs
```

Or snapshot it and open a shell in the snapshot:

```bash
docker commit mycontainer debug-snap
docker run --rm -it --entrypoint sh debug-snap
```

## Cause 4: killed for memory

If `OOMKilled` is `true` or the exit code is 137, the kernel killed it for exceeding its memory limit. See [container exited with code 137](/docker/docker-container-exited-with-code-137/).

## Cause 5: it's in a restart loop

With a restart policy, a crashing container flips between "Restarting" and "Exited". `docker exec` fails whenever you hit it between restarts. `docker ps` shows `Restarting (1) X seconds ago`. Stop the loop with `docker update --restart=no mycontainer`, then debug with the logs as in Cause 3.
