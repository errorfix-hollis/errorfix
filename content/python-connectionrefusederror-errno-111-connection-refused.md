---
error: "ConnectionRefusedError: [Errno 111] Connection refused"
error_full: |
  Traceback (most recent call last):
    File "client.py", line 5, in <module>
      s.connect(("localhost", 8000))
  ConnectionRefusedError: [Errno 111] Connection refused
cat: python
description: "Python reached the target host, but nothing was listening on that port, so the OS rejected the connection. The server isn't running, is on another port or interface, or you're connecting to the wrong host (common inside Docker)."
tldr: "Check that something is listening: `ss -ltnp | grep 8000` (or `nc -zv host 8000`). Start the server, fix the host/port, make the server bind to `0.0.0.0` instead of `127.0.0.1` if you connect from another machine/container, and inside Docker use the service name instead of `localhost`."
keywords: python connectionrefusederror errno 111 connection refused socket connect localhost docker winerror 10061 actively refused requests redis postgres
related: [python-requests-connectionerror-max-retries-exceeded, python-oserror-errno-98-address-already-in-use, node-error-connect-econnrefused]
---
## What it means

The TCP connection attempt got an immediate reset (RST) back. That happens when the host is reachable but **no process is listening on that IP and port**. It's not a timeout (that would be a firewall dropping packets or an unreachable host) and not an auth problem.

On Windows the same error reads `ConnectionRefusedError: [WinError 10061] No connection could be made because the target machine actively refused it`.

Libraries wrap it: `requests` shows `Max retries exceeded ... [Errno 111] Connection refused`, `redis-py` shows `Error 111 connecting to localhost:6379`, `psycopg2` shows `connection refused` for port 5432.

First check what's actually listening:

```bash
ss -ltnp                 # Linux: all listening TCP ports with process
nc -zv localhost 8000    # quick test of one port
```

## Cause 1: the server isn't running

The service crashed, never started, or is still starting. Check it:

```bash
systemctl status postgresql      # or redis-server, nginx, your app...
docker ps                        # is the container up?
```

If your client starts at the same time as the server (scripts, compose, CI), add a retry loop instead of a single connect:

```python
import socket, time

for attempt in range(30):
    try:
        s = socket.create_connection(("db", 5432), timeout=2)
        break
    except ConnectionRefusedError:
        time.sleep(1)
else:
    raise RuntimeError("server never came up")
```

## Cause 2: wrong port or host

Compare the port in your client with the one the server prints at startup or the one in `ss -ltnp`. Environment variables that are unset often fall back to a default port you didn't expect.

## Cause 3: server bound to 127.0.0.1 only

A server listening on `127.0.0.1:8000` only accepts connections from the same machine (and the same container). If `ss -ltnp` shows `127.0.0.1:8000`, make it bind to all interfaces:

```bash
flask run --host 0.0.0.0
uvicorn main:app --host 0.0.0.0 --port 8000
python -m http.server 8000 --bind 0.0.0.0
```

For databases, change `bind` (Redis), `listen_addresses` (PostgreSQL) or `bind-address` (MySQL) and restart.

## Cause 4: `localhost` inside Docker

Inside a container, `localhost` is the container itself, not your host and not other containers. In Docker Compose, connect to the **service name**:

```python
# docker-compose service called "redis"
r = redis.Redis(host="redis", port=6379)
```

To reach a service on the host from a container, use `host.docker.internal` (Docker Desktop; on Linux add `--add-host=host.docker.internal:host-gateway`).

## Cause 5: IPv6 vs IPv4

`localhost` may resolve to `::1` first. If the server listens only on IPv4 (`0.0.0.0` / `127.0.0.1`), connect to `127.0.0.1` explicitly to rule this out.
