---
error: "failed to solve: process did not complete successfully: exit code: 137"
error_full: |
  ERROR: failed to solve: process "/bin/sh -c npm run build" did not complete successfully: exit code: 137
cat: docker
description: "Exit code 137 during docker build means a RUN step was killed with SIGKILL, almost always by the out-of-memory killer. Give the builder more memory or make the step use less."
tldr: "137 = 128 + 9 (SIGKILL), usually OOM. Raise the memory limit (Docker Desktop: Settings > Resources; WSL2: `memory=` in `%UserProfile%\\.wslconfig`), add swap on Linux hosts, and reduce the step's memory use: lower parallelism (`make -j2`, `cargo build -j 2`) or cap Node with `NODE_OPTIONS=--max-old-space-size=2048`."
keywords: docker build failed to solve exit code 137 sigkill oom out of memory killed npm run build webpack cargo build docker desktop memory wsl2 wslconfig buildkit
related: [docker-failed-to-solve-did-not-complete-successfully, docker-container-exited-with-code-137, node-javascript-heap-out-of-memory]
---
## What it means

Exit codes above 128 mean "killed by signal (code - 128)". 137 - 128 = 9, which is `SIGKILL`. During a build, nothing normally sends SIGKILL except the kernel's **OOM killer**, which fires when the build container (or the whole VM on Docker Desktop) runs out of memory.

Typical memory-hungry steps: `npm run build` / webpack / Next.js builds, `cargo build`, C++ compiles with many parallel jobs, `pip install` of packages that compile from source, and Java/Gradle builds.

Confirm on a Linux host:

```bash
sudo dmesg -T | grep -i -E "killed process|out of memory"
free -h
```

While the build runs, `docker stats` in another terminal shows memory use of the build container.

## Fix 1: give Docker more memory

**Docker Desktop (Mac/Windows, Hyper-V backend):** Settings > Resources > Memory. Raise it (4 GB is often too little for frontend builds), then Apply & restart.

**Docker Desktop with WSL2 backend:** memory is controlled by WSL. Create or edit `%UserProfile%\.wslconfig`:

```ini
[wsl2]
memory=8GB
swap=8GB
```

Then run `wsl --shutdown` and restart Docker Desktop.

**Linux host / CI runner:** the build can use all host RAM, so the machine itself is too small. Add swap or use a bigger runner:

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

## Fix 2: reduce parallelism

Many build tools start one job per CPU, each using its own memory.

```dockerfile
# C/C++
RUN make -j2

# Rust
RUN cargo build --release -j 2

# Gradle
RUN ./gradlew build --no-daemon --max-workers=2
```

## Fix 3: cap the Node.js heap

If Node grows its heap until the container is killed, set a limit below the available memory so V8 garbage-collects harder instead:

```dockerfile
ENV NODE_OPTIONS=--max-old-space-size=2048
RUN npm run build
```

If the build then fails with `JavaScript heap out of memory`, it really needs more memory than that: go back to Fix 1. Disabling source maps in production builds also cuts memory use noticeably for webpack-based tools.

## Fix 4: do less work in one step

- Build only what the image needs (`npm ci --omit=dev` for runtime stages, build artifacts in a separate stage).
- Add a `.dockerignore` so `node_modules`, `.git` and build output aren't copied into the context.
- Split one huge `RUN` that installs and compiles everything into steps, so a retry can reuse the cache.

## Not OOM?

If `dmesg` shows nothing and memory was fine, something else sent SIGKILL: a CI job timeout that kills the process, or a manual `docker builder prune`/restart mid-build. Check the CI logs for a timeout message.
