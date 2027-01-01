---
error: "fork: retry: Resource temporarily unavailable"
error_full: |
  -bash: fork: retry: Resource temporarily unavailable
  -bash: fork: retry: No child processes
  -bash: fork: Resource temporarily unavailable
cat: linux
description: "The kernel refused to create a new process or thread (EAGAIN). Almost always a limit on processes/threads was hit: the per-user limit (ulimit -u / nproc), a systemd or container pids limit, or the system-wide pid/thread limit, often because a program is leaking threads or spawning processes in a loop."
tldr: "Count your processes and threads: `ps -u $USER -L --no-headers | wc -l` and compare with `ulimit -u`. Kill the runaway program (`pkill -u $USER <name>` or `top`/`htop` sorted by threads). Then raise the limit only if the load is legitimate: `nproc` in `/etc/security/limits.conf`, `TasksMax=` for systemd services, `--pids-limit` for Docker."
keywords: linux bash fork retry resource temporarily unavailable no child processes eagain nproc ulimit -u limits.conf TasksMax pids.max pid_max threads-max java unable to create native thread too many processes
related: [linux-too-many-open-files, linux-out-of-memory-killed-process, linux-argument-list-too-long]
---
## What it means

Every command your shell runs needs `fork()`. `Resource temporarily unavailable` is the text for `EAGAIN`: the kernel won't create another task. Bash retries a few times (`fork: retry:`) and then gives up. Threads count as tasks too, so a program with thousands of threads can exhaust the limit for the whole user.

When this hits, even `ls` may fail. Use shell builtins (`kill`, `echo`) and `exec` until you've freed processes, or log in as a different user/root.

## Step 1: find which limit you hit

```bash
ulimit -u                                  # max user processes (nproc) for this shell
ps -u "$USER" -L --no-headers | wc -l      # threads+processes you own right now
ps -eLf --no-headers | wc -l               # all threads on the system
cat /proc/sys/kernel/pid_max /proc/sys/kernel/threads-max
```

Find the top offenders by thread count:

```bash
ps -u "$USER" -o pid,nlwp,comm --sort=-nlwp | head
```

(`nlwp` is the number of threads in a process.)

## Cause 1: a runaway or leaking program

Typical examples: a script that calls itself in a loop, a fork bomb, a Java/Node/Python app creating a new thread or worker per request without a pool, or zombie processes whose parent never reaps them.

### Fix 1: stop it

```bash
pkill -u "$USER" -f myscript.sh
kill -9 <pid>
```

`kill` is a shell builtin and works even when nothing can be started. `pkill` needs a new process; if it fails with the same error, run it as `exec pkill ...` (this replaces your shell, so the session closes afterwards).

Zombies (`Z` state in `ps`) can't be killed directly; kill or restart their parent. Then fix the code: use a thread pool or bounded worker count.

## Cause 2: the per-user nproc limit is too low

If the processes are legitimate (build systems, browsers, many containers), raise `nproc` in `/etc/security/limits.conf` or a file in `/etc/security/limits.d/`:

```
myuser   soft   nproc   16384
myuser   hard   nproc   16384
```

Log out and back in, then check `ulimit -u`. Some distros ship a file such as `/etc/security/limits.d/20-nproc.conf` that sets a lower default; check there too, since a later file can override yours.

## Cause 3: systemd TasksMax (services and user sessions)

systemd puts each service and user session in a cgroup with a `pids` limit. limits.conf does **not** apply to services.

```bash
systemctl show myapp -p TasksMax -p TasksCurrent
```

Raise it with an override:

```bash
sudo systemctl edit myapp
```

```ini
[Service]
TasksMax=8192
```

```bash
sudo systemctl restart myapp
```

For login sessions, the limit lives on the user slice: `systemctl show user-$(id -u).slice -p TasksMax`.

## Cause 4: containers

Docker and Kubernetes can cap processes per container:

```bash
docker run --pids-limit 4096 ...
cat /sys/fs/cgroup/pids.max        # inside the container (cgroup v2)
```

In Kubernetes the limit is set per node by the kubelet (`podPidsLimit`).

## Cause 5: system-wide limits

If `ps -eLf | wc -l` is close to `kernel.pid_max` or `kernel.threads-max`, the whole machine is out of task slots:

```bash
sudo sysctl -w kernel.pid_max=4194304
echo 'kernel.pid_max=4194304' | sudo tee /etc/sysctl.d/99-pidmax.conf
```

Raising limits only buys time if something is leaking, so always look at the thread counts first.

## Java version of the same problem

Java reports it as `java.lang.OutOfMemoryError: unable to create native thread` (older JVMs: `unable to create new native thread`). Same diagnosis: count threads with `ps -o nlwp -p <pid>` and check `ulimit -u` / `TasksMax`.
