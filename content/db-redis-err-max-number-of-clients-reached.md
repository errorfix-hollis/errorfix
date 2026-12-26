---
error: "ERR max number of clients reached"
error_full: |
  (error) ERR max number of clients reached
  redis.exceptions.ConnectionError: max number of clients reached
  ReplyError: ERR max number of clients reached
cat: database
description: "Redis refused a new connection because it already has maxclients connections open. Usually an app is leaking connections; find who holds them, fix the client, and raise maxclients only if the load is real."
tldr: "Check usage with `redis-cli INFO clients` and `redis-cli CLIENT LIST`. Fix the leak: create one Redis client or pool per process and reuse it instead of connecting per request. Close idle connections with `CONFIG SET timeout 300`. Raise the limit with `CONFIG SET maxclients 20000` (and `maxclients` in redis.conf), making sure the OS file descriptor limit is high enough."
keywords: redis err max number of clients reached maxclients connected_clients client list info clients connection leak connection pool timeout ulimit nofile ioredis redis-py jedis
related: [db-redis-could-not-connect-to-redis-connection-refused, linux-too-many-open-files, db-redis-noauth-authentication-required]
---
## What it means

Redis limits the number of simultaneous client connections with the `maxclients` setting (10000 by default). When that many connections are open, every new one is accepted, sent this error and closed. Existing connections keep working.

Check where you are:

```bash
redis-cli INFO clients
redis-cli CONFIG GET maxclients
```

`connected_clients` close to `maxclients` confirms it. If Redis itself refuses you, connect from a host that already has a session, or temporarily restart Redis to regain access.

## Cause 1: the application leaks connections

By far the most common cause. Typical patterns:

- creating a new client inside a request handler, job or Lambda invocation and never closing it
- creating a new connection pool per request
- serverless or autoscaled apps where each instance opens its own pool

See who holds the connections:

```bash
redis-cli CLIENT LIST | awk '{print $2}' | cut -d= -f2 | cut -d: -f1 | sort | uniq -c | sort -rn | head
```

This counts connections per client IP. `CLIENT LIST` also shows `age` and `idle` (seconds) and `name` for each connection.

Fix it by creating the client once and reusing it:

```python
# redis-py: module-level client, shared by all requests
import redis
r = redis.Redis(host="localhost", port=6379, max_connections=50)
```

```js
// Node (ioredis): create once at startup, import everywhere
const Redis = require("ioredis");
module.exports = new Redis(process.env.REDIS_URL);
```

Set a sensible pool size per process (for example `max_connections` in redis-py) so `pool size x processes x instances` stays below `maxclients`.

## Cause 2: idle connections never closed

By default `timeout` is 0, so Redis never closes idle clients. Dead clients from crashed workers can pile up. Close idle connections after a number of seconds:

```bash
redis-cli CONFIG SET timeout 300
```

Persist it in `redis.conf` (`timeout 300`). Clients blocked in commands such as `BLPOP` or subscribed with `SUBSCRIBE` aren't closed by this timeout.

To clear connections right now, kill them by address or type:

```bash
redis-cli CLIENT KILL ADDR 10.0.0.12:53122
redis-cli CLIENT KILL TYPE normal   # drops ALL normal clients, including apps
```

## Cause 3: the limit is genuinely too low

If the connections are legitimate, raise the limit:

```bash
redis-cli CONFIG SET maxclients 20000
```

and in `redis.conf`:

```
maxclients 20000
```

Redis needs one file descriptor per client plus some for itself. At startup it lowers `maxclients` if the process's open-file limit is too small, and logs a warning about it. Raise the limit for the service, e.g. with systemd:

```bash
sudo systemctl edit redis-server
```

```ini
[Service]
LimitNOFILE=65535
```

```bash
sudo systemctl restart redis-server
```

In Docker: `docker run --ulimit nofile=65535:65535 redis`.

## Managed Redis (ElastiCache, Azure Cache, Upstash...)

Hosted plans have fixed connection limits per tier. Fix leaks first; otherwise move to a bigger tier or put a proxy/pooler in front of Redis.
