---
error: "java.lang.OutOfMemoryError: unable to create native thread"
error_full: |
  Exception in thread "main" java.lang.OutOfMemoryError: unable to create native thread: possibly out of memory or process/resource limits reached
  	at java.base/java.lang.Thread.start0(Native Method)
  	at java.base/java.lang.Thread.start(Thread.java:802)
cat: java
description: "The JVM asked the operating system for a new thread and the OS refused. It's rarely about heap size: usually a per-user/process thread limit (ulimit -u, systemd TasksMax, container pids limit) was hit, or the app leaks threads."
tldr: "Count the threads (`ps -o nlwp= -p <PID>`, `jstack <PID>`). If the count keeps growing, fix the leak (reuse a bounded `ExecutorService`, shut pools down). Otherwise raise the limit: `ulimit -u`, `TasksMax=` in the systemd unit, `--pids-limit` for Docker. Raising -Xmx does not help."
keywords: java outofmemoryerror unable to create new native thread possibly out of memory or process resource limits reached ulimit nproc tasksmax pids limit thread leak executorservice xss
related: [java-outofmemoryerror-java-heap-space, java-stackoverflowerror, linux-fork-retry-resource-temporarily-unavailable]
---
## What it means

Each Java platform thread is a real OS thread with its own native stack, allocated **outside** the Java heap. When `Thread.start()` fails at the OS level, the JVM reports it as an `OutOfMemoryError`. Older JDKs print `unable to create new native thread`; newer ones say `unable to create native thread: possibly out of memory or process/resource limits reached`.

Since the heap isn't involved, increasing `-Xmx` doesn't fix it and can make it worse by leaving less memory for thread stacks.

## Step 1: count the threads

```bash
ps -o nlwp= -p <PID>              # number of threads in the process
ls /proc/<PID>/task | wc -l        # same, Linux
jstack <PID> | grep -c '^"'        # Java-level thread dump count
```

Take a few readings a minute apart. A number that only goes up means a leak (Cause 1). A stable but high number close to a limit points to Cause 2 or 3.

## Cause 1: the application leaks threads

Typical culprits:

- `new Thread(...)` or `Executors.newCachedThreadPool()` per request
- creating a new `ExecutorService` (or HTTP client with its own pool) per call and never calling `shutdown()`
- `Timer`/scheduler instances created repeatedly

Group the thread dump by name to find the source:

```bash
jstack <PID> | grep '^"' | sed 's/[0-9]\+//g' | sort | uniq -c | sort -rn | head
```

Use a single bounded pool and reuse it:

```java
private static final ExecutorService POOL = Executors.newFixedThreadPool(32);

// ...
POOL.submit(task);
```

And shut down pools you create for a limited job:

```java
ExecutorService ex = Executors.newFixedThreadPool(8);
try {
    // submit work
} finally {
    ex.shutdown();
}
```

On Java 21+, virtual threads (`Executors.newVirtualThreadPerTaskExecutor()`) avoid one OS thread per task for I/O-bound work.

## Cause 2: per-user process/thread limit

On Linux, threads count towards the user's process limit:

```bash
ulimit -u                          # max user processes (includes threads)
cat /proc/<PID>/limits | grep -i processes
```

Raise it in `/etc/security/limits.conf` for login sessions:

```
appuser  soft  nproc  16384
appuser  hard  nproc  16384
```

## Cause 3: systemd or container limits

For a systemd service, `limits.conf` doesn't apply; check `TasksMax`:

```bash
systemctl show myapp -p TasksMax
sudo systemctl edit myapp
```

```ini
[Service]
TasksMax=8192
```

In Docker, check for `--pids-limit` on the container (`docker inspect <container> | grep -i pidslimit`). In Kubernetes, the node's kubelet may set a pod PID limit. System-wide ceilings are `kernel.threads-max` and `kernel.pid_max` (`sysctl kernel.threads-max kernel.pid_max`).

## Cause 4: not enough native memory

In a small container or 32-bit JVM, memory for thread stacks can run out. Lower the heap if it takes almost all the container memory, or reduce the stack size per thread with `-Xss` (for example `-Xss512k`) if your code doesn't need deep recursion. Too small a value causes `StackOverflowError`, so test it.
