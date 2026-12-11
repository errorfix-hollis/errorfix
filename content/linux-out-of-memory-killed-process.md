---
error: "Out of memory: Killed process"
error_full: |
  $ ./import-data
  Killed

  $ sudo dmesg -T | grep -i -E 'out of memory|killed process'
  [Fri Dec 11 10:42:17 2026] Out of memory: Killed process 4821 (java) total-vm:9512340kB, anon-rss:7340032kB, file-rss:0kB, shmem-rss:0kB, UID:1000 pgtables:15020kB oom_score_adj:0
cat: linux
description: "The kernel's OOM killer ended your process because the system (or its cgroup/container) ran out of memory. The shell only prints \"Killed\" and the exit status is 137; the details are in the kernel log."
tldr: "Confirm with `sudo dmesg -T | grep -i -E 'out of memory|killed process'` or `journalctl -k | grep -i oom`. Then reduce the program's memory use (e.g. JVM `-Xmx`, Node `--max-old-space-size`, process data in chunks), add RAM or swap, or raise the memory limit of the container/systemd unit (`MemoryMax=`)."
keywords: linux out of memory killed process oom killer killed exit code 137 dmesg journalctl oom-kill memory cgroup out of memory swap swapfile oom_score_adj memorymax container memory limit invoked oom-killer
related: [docker-container-exited-with-code-137, k8s-oomkilled, node-javascript-heap-out-of-memory]
---
## What it means

When Linux can't satisfy a memory allocation and can't free enough memory (page cache, swap), the OOM killer picks a process, usually the one using the most memory, and sends it `SIGKILL`. A killed foreground command just prints `Killed`; the exit status is `128 + 9 = 137`:

```bash
./import-data; echo "exit=$?"
# Killed
# exit=137
```

Find the evidence in the kernel log:

```bash
sudo dmesg -T | grep -i -E 'out of memory|killed process|oom-kill'
journalctl -k --since "1 hour ago" | grep -i oom
```

Two variants:

- `Out of memory: Killed process ...`: the **whole machine** ran out of RAM and swap.
- `Memory cgroup out of memory: Killed process ...`: a **cgroup limit** was hit (Docker/Kubernetes container limit, systemd `MemoryMax=`), even though the host may have free RAM.

`anon-rss` in the log line is roughly how much memory the process was using when it was killed.

## Fix 1: make the program use less memory

Often the real fix. Common examples:

- Load data in chunks instead of all at once (stream files, paginate queries, `pandas.read_csv(..., chunksize=...)`).
- Cap runtimes that otherwise grow up to the machine size:

```bash
java -Xmx2g -jar app.jar
node --max-old-space-size=2048 server.js
```

- Reduce parallelism: fewer worker processes or threads, e.g. `make -j2` instead of `make -j$(nproc)` on small machines, or fewer gunicorn/PHP-FPM workers.

Watch usage while reproducing:

```bash
free -h
top -o %MEM          # or: htop
```

## Fix 2: add swap (small VMs)

Many cloud VMs have no swap at all, so a short spike kills the process. Add a swap file:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
swapon --show
```

Swap prevents crashes from brief peaks but is slow; if the process constantly needs more than the RAM, add RAM or fix memory use.

## Fix 3: raise the container or service limit

If the log says *Memory cgroup out of memory*, the limit is the problem, not the host:

```bash
docker stats --no-stream            # current usage vs limit
docker run -m 4g myimage            # raise the limit
```

For a systemd service:

```bash
systemctl show myapp -p MemoryMax
sudo systemctl edit myapp           # add: [Service] MemoryMax=4G
sudo systemctl restart myapp
```

For Kubernetes see [OOMKilled](/kubernetes/k8s-oomkilled/); for Docker exit code 137 see [container exited with code 137](/docker/docker-container-exited-with-code-137/).

## Fix 4: protect important processes

You can make a process less (or more) likely to be chosen. Values range from -1000 (never kill) to 1000:

```bash
echo -500 | sudo tee /proc/$(pgrep -o postgres)/oom_score_adj
```

For services, set `OOMScoreAdjust=-500` in the systemd unit. This only changes *who* gets killed; the system is still out of memory.

## Fix 5: find a memory leak

If memory grows steadily until the kill, it's a leak. Record usage over time (`ps -o pid,rss,cmd -p PID` in a loop, or your monitoring system) and use a language profiler (heap dumps for Java, `--inspect` heap snapshots for Node, `tracemalloc` for Python).
