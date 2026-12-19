---
error: "Error: connect ECONNREFUSED 127.0.0.1:3000"
error_full: |
  Error: connect ECONNREFUSED 127.0.0.1:3000
      at TCPConnectWrap.afterConnect [as oncomplete] (node:net:1555:16) {
    errno: -111,
    code: 'ECONNREFUSED',
    syscall: 'connect',
    address: '127.0.0.1',
    port: 3000
  }
cat: npm
description: "Your Node process tried to open a TCP connection and the target machine actively refused it: nothing is listening on that address and port. The server isn't running, is on a different port or interface, localhost resolved to IPv6 (::1) while the server only listens on IPv4, or inside Docker 'localhost' is the wrong container."
tldr: "Check something listens on the port: `ss -ltnp | grep 3000` (Windows: `netstat -ano | findstr :3000`). Start the server, or fix host/port in your config. If the error shows `::1`, use `127.0.0.1` instead of `localhost` (or make the server listen on both). In Docker Compose, connect to the service name (`http://api:3000`, `postgres://db:5432`), not localhost."
keywords: node error connect econnrefused 127.0.0.1 ::1 localhost 3000 5432 27017 6379 3306 errno -111 axios fetch failed docker compose service name ipv6 ipv4 dns result order server not running
related: [java-connectexception-connection-refused, python-requests-connectionerror-max-retries-exceeded, node-typeerror-fetch-failed]
---
## What it means

`ECONNREFUSED` is the OS saying "I reached that host, but nothing accepted the connection on that port" (the host replied with a TCP reset). It is not a timeout and not a DNS problem. The `address` and `port` in the error tell you exactly where Node tried to connect.

Common ports: 3000/5173/8080 (your own API or dev server), 5432 (Postgres), 3306 (MySQL), 27017 (MongoDB), 6379 (Redis).

## Cause 1: the server isn't running

```bash
ss -ltnp | grep ':3000'          # Linux
lsof -iTCP:3000 -sTCP:LISTEN     # macOS
netstat -ano | findstr :3000     # Windows
```

No output means nothing is listening. Start the server (or database service) and check its own logs for a crash on startup. In dev setups the frontend often starts faster than the backend; the first requests fail, later ones work.

## Cause 2: localhost resolved to ::1 (IPv6)

If the error says `connect ECONNREFUSED ::1:3000`, Node resolved `localhost` to the IPv6 loopback, but the server listens only on IPv4 `127.0.0.1`. Node 17 changed DNS lookups to return addresses in the order the OS gives them instead of preferring IPv4, so this started appearing after Node upgrades.

### Fix 2

Pick one:

```js
// 1. connect to IPv4 explicitly
const url = "http://127.0.0.1:3000";

// 2. or prefer IPv4 for all lookups in this process
import dns from "node:dns";
dns.setDefaultResultOrder("ipv4first");
```

```bash
# 3. or as a flag
node --dns-result-order=ipv4first app.js
```

Or make the server listen on both stacks (e.g. bind to `::`, which on most systems also accepts IPv4).

## Cause 3: wrong host or port

The server may listen on a different port than your client uses (`PORT` env var, `.env` not loaded, Vite picking 5174 because 5173 was busy). Print the actual values your code uses:

```js
console.log(process.env.DATABASE_URL, process.env.API_URL);
```

Also check the server's bind address: a server listening on `127.0.0.1` is unreachable from another machine or container; bind to `0.0.0.0` to accept external connections.

## Cause 4: Docker and localhost

Inside a container, `localhost` is the container itself. If your Node app runs in one container and Postgres in another, `localhost:5432` is refused.

```yaml
services:
  app:
    environment:
      DATABASE_URL: postgres://user:pass@db:5432/app   # service name, not localhost
  db:
    image: postgres:16
```

From a container to a service running on the **host**, use `host.docker.internal` (Docker Desktop; on Linux add `extra_hosts: ["host.docker.internal:host-gateway"]`).

Also remember `depends_on` only waits for the container to *start*, not for the database to accept connections. Use a healthcheck with `condition: service_healthy`, or retry on startup.

## Cause 5: the server crashed or is restarting

If it worked before and now fails intermittently, the process is probably crashing (out of memory, unhandled exception) and being restarted by nodemon/pm2/Docker. Check `pm2 logs`, `docker logs <container>` or the terminal running the server.

## Quick test outside Node

```bash
curl -v http://127.0.0.1:3000/
nc -vz 127.0.0.1 5432
```

If curl is refused too, the problem is the server, not your Node code.
