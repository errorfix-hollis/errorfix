---
error: "NOAUTH Authentication required."
error_full: |
  (error) NOAUTH Authentication required.
  redis.exceptions.AuthenticationError: Authentication required.
  ReplyError: NOAUTH Authentication required.
cat: database
description: "The Redis server has a password (requirepass or ACL users) and the client sent a command without authenticating first. Pass the password in the client, CLI or connection URL."
tldr: "Authenticate: `redis-cli -a 'yourpassword'` (or run `AUTH yourpassword` after connecting). In apps use a URL with the password: `redis://:yourpassword@host:6379/0`, or `redis://user:password@host:6379/0` for Redis 6+ ACL users. Find the password in `requirepass` in redis.conf or your container's env."
keywords: redis noauth authentication required redis-cli auth requirepass acl redis url password ioredis redis-py wrongpass invalid username-password pair docker redis password
related: [db-redis-misconf-unable-to-persist-to-disk, docker-container-exited-with-code-137]
---
## What it means

Redis lets any client connect, but when a password is configured every command except `AUTH` (and `HELLO` with credentials) is rejected until the connection authenticates. The server answers with `NOAUTH Authentication required.`

The related error `WRONGPASS invalid username-password pair or user is disabled.` means you did authenticate, but with the wrong password or username.

Check whether a password is set (from a session that can authenticate):

```bash
redis-cli -a 'yourpassword' CONFIG GET requirepass
redis-cli -a 'yourpassword' ACL LIST
```

## Fix 1: redis-cli

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'yourpassword' PING
```

`-a` prints a warning because the password is visible in the process list. To avoid that, use the `REDISCLI_AUTH` environment variable or authenticate interactively:

```bash
export REDISCLI_AUTH='yourpassword'
redis-cli PING

# or
redis-cli
127.0.0.1:6379> AUTH yourpassword
OK
```

For an ACL user (Redis 6+): `redis-cli --user alice --pass 'secret'` or `AUTH alice secret`.

## Fix 2: put the password in the connection URL or options

Most clients accept a URL. The username part is empty for the classic `requirepass` password:

```
redis://:yourpassword@redis.example.com:6379/0
rediss://user:password@redis.example.com:6380/0   # TLS + ACL user
```

Python (redis-py):

```python
import redis
r = redis.Redis(host="localhost", port=6379, password="yourpassword")
# or
r = redis.from_url("redis://:yourpassword@localhost:6379/0")
```

Node (ioredis):

```js
const Redis = require("ioredis");
const redis = new Redis({ host: "localhost", port: 6379, password: process.env.REDIS_PASSWORD });
```

If the password contains `@`, `:` or `/`, URL-encode it in the URL (see the [URL encoder](/tools/url-encode-decode/)).

## Cause 3: a password was added but the app config wasn't updated

Common in Docker setups: the Redis service was started with a password, but the app container still uses `redis://redis:6379`:

```yaml
services:
  redis:
    image: redis:7
    command: ["redis-server", "--requirepass", "${REDIS_PASSWORD}"]
  app:
    environment:
      REDIS_URL: "redis://:${REDIS_PASSWORD}@redis:6379/0"
```

Bitnami Redis images read the password from `REDIS_PASSWORD`; managed services (AWS ElastiCache, Azure Cache, Upstash) show it in their console. Make sure every component (app, workers, Sidekiq/Celery/BullMQ, health checks) gets it.

## Cause 4: health checks and tooling

A `healthcheck` that runs `redis-cli ping` without a password fails with NOAUTH and marks the container unhealthy:

```yaml
healthcheck:
  test: ["CMD-SHELL", "REDISCLI_AUTH=$$REDIS_PASSWORD redis-cli ping | grep PONG"]
```

## Cause 5: you expected no password

If this is a local dev instance and you didn't intend a password, check `requirepass` in `redis.conf` (often `/etc/redis/redis.conf`) and comment it out, then restart Redis. Don't remove authentication on any Redis reachable from a network; unauthenticated exposed Redis instances are routinely compromised.
