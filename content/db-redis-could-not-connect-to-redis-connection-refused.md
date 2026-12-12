---
error: "Could not connect to Redis at 127.0.0.1:6379: Connection refused"
error_full: |
  Could not connect to Redis at 127.0.0.1:6379: Connection refused
  Error: connect ECONNREFUSED 127.0.0.1:6379
  redis.exceptions.ConnectionError: Error 111 connecting to localhost:6379. Connection refused.
cat: database
description: "Nothing is accepting connections at that host and port: Redis is not running, is listening on a different address/port, or (in Docker) the client is pointing at its own localhost."
tldr: "Start Redis: `sudo systemctl start redis-server` (Debian/Ubuntu; `redis` on Fedora/RHEL) or `brew services start redis` on macOS, then test with `redis-cli ping` (expect PONG). In Docker Compose, connect to the service name (`redis://redis:6379`) instead of localhost."
keywords: redis could not connect to redis at 127.0.0.1 6379 connection refused econnrefused error 111 redis-cli ping systemctl redis-server docker compose host localhost bind protected-mode ioredis redis-py
related: [db-redis-noauth-authentication-required, db-mongodb-connect-econnrefused-27017, linux-address-already-in-use]
---
## What it means

`Connection refused` comes from the operating system: a TCP connection reached the host, but no process was listening on that port. It's not an authentication problem (that would be `NOAUTH` or `WRONGPASS`). The fix is either to start Redis or to point the client at the right address.

## Step 1: is Redis running and on which port?

```bash
redis-cli ping                          # PONG if it works
sudo ss -ltnp | grep redis              # what it listens on
systemctl status redis-server           # Debian/Ubuntu
systemctl status redis                  # Fedora/RHEL/Arch
```

## Fix 1: start (and enable) the service

```bash
# Debian / Ubuntu
sudo apt install redis-server
sudo systemctl enable --now redis-server

# Fedora / RHEL
sudo systemctl enable --now redis

# macOS (Homebrew)
brew services start redis

# quick, foreground, any OS
redis-server
```

If the service fails to start, the reason is in the log: `journalctl -u redis-server -n 50` or `/var/log/redis/redis-server.log`. Common ones: a bad line in `redis.conf`, the port already in use, or no permission on the `dir` directory.

## Fix 2: Docker — localhost is the container itself

Inside a container, `127.0.0.1` means that container, not your host or the Redis container. In Docker Compose, use the service name:

```yaml
services:
  app:
    build: .
    environment:
      REDIS_URL: redis://redis:6379
    depends_on:
      - redis
  redis:
    image: redis:7
```

Running Redis in Docker and the app on the host? Publish the port: `docker run -d -p 6379:6379 redis:7`. App in a container, Redis on the host? On Docker Desktop use `host.docker.internal`; on Linux add `--add-host=host.docker.internal:host-gateway`.

`depends_on` only waits for the container to start, not for Redis to be ready, so add retry logic or a healthcheck with `redis-cli ping`.

## Fix 3: Redis listens on a different address

In `redis.conf` (often `/etc/redis/redis.conf`), `bind` and `port` decide where it listens. Connecting from another machine to a Redis bound to `127.0.0.1` gets refused. To accept remote clients:

```text
bind 0.0.0.0
protected-mode yes
requirepass a-long-random-password
```

Restart Redis and allow port 6379 only from trusted IPs in your firewall. Never expose Redis without a password to the internet.

## Fix 4: localhost resolves to IPv6

Node.js 17+ can resolve `localhost` to `::1` first. If Redis listens only on IPv4, you'll see `connect ECONNREFUSED ::1:6379`. Use `127.0.0.1` explicitly in the URL:

```js
const redis = new Redis("redis://127.0.0.1:6379");
```

## Fix 5: wrong URL or environment variable

Print the config your app actually uses. A missing `REDIS_URL` often makes libraries fall back to `localhost:6379`. Managed services (Upstash, ElastiCache, Redis Cloud) use a different host and port, and often require TLS (`rediss://`).

## Fix 6: WSL and Windows

Redis installed inside WSL is reachable from Windows apps via `localhost` with default WSL settings, but only while the WSL distro is running and Redis is started in it (`sudo service redis-server start`).
