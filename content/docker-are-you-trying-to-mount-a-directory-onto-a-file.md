---
error: "Are you trying to mount a directory onto a file (or vice-versa)?"
error_full: |
  docker: Error response from daemon: failed to create task for container: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: error mounting "/home/me/app/nginx.conf" to rootfs at "/etc/nginx/nginx.conf": mount /home/me/app/nginx.conf:/etc/nginx/nginx.conf (via /proc/self/fd/6), flags: 0x5000: not a directory: unknown: Are you trying to mount a directory onto a file (or vice-versa)? Check if the specified host path exists and is the expected type.
cat: docker
description: "A bind mount's host side and container side are different types: one is a file and the other a directory. Most often the host file didn't exist, so Docker created an empty directory with that name."
tldr: "Check the host path with `ls -ld ./nginx.conf`. If it's an empty directory Docker created, remove it (`rmdir nginx.conf`), create or restore the real file, and use an absolute path (`-v \"$PWD/nginx.conf:/etc/nginx/nginx.conf:ro\"`). Make sure file maps to file and directory to directory."
keywords: docker are you trying to mount a directory onto a file or vice-versa not a directory bind mount volume -v nginx.conf compose oci runtime create failed
related: [docker-bind-source-path-does-not-exist, docker-oci-runtime-create-failed-executable-file-not-found, docker-exec-entrypoint-permission-denied]
---
## What it means

A bind mount replaces a path inside the container with a path from the host. Linux can mount a file over a file, or a directory over a directory, but not one over the other. When Docker tries, `runc` fails with `not a directory` and Docker adds the hint about directories and files.

## Cause 1: the host file didn't exist, so Docker made a directory

With `-v host:container` (and the short `volumes:` syntax in Compose), a missing host path is **created as an empty directory**. If the image has a *file* at the target path (e.g. `/etc/nginx/nginx.conf`), you get this error, and the bogus directory stays on the host.

```bash
ls -ld nginx.conf
# drwxr-xr-x 2 root root 4096 ... nginx.conf      <- directory, not your config
```

Fix:

```bash
docker rm -f web                    # remove the failed container
sudo rmdir nginx.conf               # it's empty; owned by root because dockerd made it
cp path/to/real/nginx.conf .        # put the actual file there
docker run -d --name web -v "$PWD/nginx.conf:/etc/nginx/nginx.conf:ro" nginx
```

Common reasons the file was missing: a typo, running the command from another directory, or the file not being committed to git (e.g. ignored config files on a fresh clone).

To get an error instead of a silent directory next time, use `--mount`, which refuses missing sources:

```bash
docker run --mount type=bind,src="$PWD/nginx.conf",dst=/etc/nginx/nginx.conf,readonly nginx
```

## Cause 2: relative paths resolve somewhere else

- `docker run -v nginx.conf:/etc/...` without `./` or `/` is treated as a **named volume** called `nginx.conf`, not a file, and fails with a similar message (`source ... is not directory`). Always use `$PWD/...` or an absolute path.
- In Compose, relative paths are relative to the directory of the compose file, not your shell's directory.

```yaml
services:
  web:
    image: nginx
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
```

## Cause 3: file mapped to a directory (or the reverse) on purpose

Mounting a single file onto a path that is a directory in the image fails the same way. Either target a file inside it:

```bash
-v "$PWD/default.conf:/etc/nginx/conf.d/default.conf:ro"
```

or mount the whole directory:

```bash
-v "$PWD/conf.d:/etc/nginx/conf.d:ro"
```

## Cause 4: Docker Desktop / WSL / remote daemon paths

The path is resolved by the Docker daemon, not by your client. If the daemon runs elsewhere (a remote host, `DOCKER_HOST`, a VM that doesn't share that folder), the file doesn't exist there and gets created as a directory on the daemon side. On Windows with WSL 2, run the command from inside the WSL filesystem and use Linux paths. On Docker Desktop for Mac, make sure the folder is under a shared path in **Settings → Resources → File sharing**.

Converting a long `docker run` with mounts to Compose? Try the [docker run to compose converter](/tools/docker-run-to-compose/).
