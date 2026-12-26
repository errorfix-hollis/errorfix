---
error: "curl: (7) Failed to connect to localhost port 8080: Connection refused"
error_full: |
  curl: (7) Failed to connect to localhost port 8080 after 0 ms: Connection refused
  curl: (7) Failed to connect to 127.0.0.1 port 3000 after 2 ms: Couldn't connect to server
cat: web
description: "curl reached the host but nothing accepted the connection on that port: the server isn't running, listens on a different address or port, or a container port isn't published. Here's how to find which."
tldr: "Check something is listening: `ss -ltnp | grep :8080` (macOS: `lsof -nP -iTCP:8080 -sTCP:LISTEN`). Start the server or fix the port. If it listens on 127.0.0.1 only, bind to 0.0.0.0 for remote access. Try `curl -4 http://127.0.0.1:8080` in case localhost resolves to IPv6. For Docker, publish the port with `-p 8080:8080`."
keywords: curl 7 failed to connect connection refused couldn't connect to server localhost port ss lsof listening 0.0.0.0 127.0.0.1 ipv6 ::1 docker publish port firewall proxy
related: [web-err-connection-refused, node-error-connect-econnrefused, docker-ports-are-not-available]
---
## What it means

curl exit code 7 means it could not open a TCP connection. "Connection refused" specifically means the target machine answered and actively rejected it: no process is listening on that address and port (or a firewall sends a reject). It is not a DNS or certificate problem. A timeout would show "Connection timed out" instead.

Run with `-v` to see exactly which IP and port curl tried:

```bash
curl -v http://localhost:8080/
```

## Cause 1: the server isn't running (or crashed)

Check whether anything listens on the port.

Linux:

```bash
ss -ltnp | grep :8080
```

macOS:

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN
```

No output means nothing is listening. Start the service and check its logs for startup errors (port already in use, config error, crash):

```bash
sudo systemctl status myapp
journalctl -u myapp -n 50
```

## Cause 2: wrong port or scheme

The app may be on a different port than you think (3000 vs 8080, 5173 for Vite, 8000 for Django/uvicorn). The `ss`/`lsof` output shows the real one. Also check `http` vs `https`: that gives a different error, but people often fix one and break the other.

## Cause 3: localhost resolves to IPv6, server is on IPv4

`localhost` can resolve to `::1` first. If the server only listens on `127.0.0.1`, the IPv6 attempt is refused. In the `curl -v` output you'll see `Trying [::1]:8080`. Force IPv4 or use the address directly:

```bash
curl -4 http://localhost:8080/
curl http://127.0.0.1:8080/
```

Or make the server listen on both (`::` or a dual-stack bind).

## Cause 4: server listens on 127.0.0.1 only

A server bound to `127.0.0.1` accepts connections only from the same machine. From another host (or from a container to the host) you get refused. In `ss` output, `127.0.0.1:8080` means local only; `0.0.0.0:8080` or `*:8080` means all interfaces.

Bind to all interfaces, e.g.:

```bash
python -m http.server 8080 --bind 0.0.0.0
uvicorn main:app --host 0.0.0.0 --port 8080
npm run dev -- --host 0.0.0.0     # Vite
```

## Cause 5: Docker port not published or wrong target

From the host, a container port is only reachable if it's published:

```bash
docker run -p 8080:80 nginx     # host 8080 -> container 80
docker ps                        # PORTS column shows 0.0.0.0:8080->80/tcp
```

Inside a container, `localhost` is the container itself, not the host or another container. Use the Compose service name (`curl http://api:8080`) or, for the host on Docker Desktop, `host.docker.internal`. The app inside the container must listen on `0.0.0.0`, not `127.0.0.1`.

## Cause 6: firewall or proxy

A host firewall with REJECT rules produces "refused" too. Check `sudo ufw status` or `sudo iptables -L -n`. If `http_proxy`/`https_proxy` are set, curl connects to the proxy instead; `curl -v` shows this. Bypass for a test:

```bash
curl --noproxy '*' http://localhost:8080/
```
