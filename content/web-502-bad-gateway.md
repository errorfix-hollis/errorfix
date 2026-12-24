---
error: "502 Bad Gateway"
error_full: |
  502 Bad Gateway
  Error 502 Ray ID: 8f1c2a3b4c5d6e7f - Bad gateway (Cloudflare)
  Proxy Error: The proxy server received an invalid response from an upstream server. (Apache)
  HTTP/1.1 502 Bad Gateway (AWS Application Load Balancer)
cat: web
description: "A proxy, load balancer or CDN in front of your app got no valid response from the server behind it: the app is down, on a different port, crashed mid-request, or closed the connection. Here's how to find which layer failed and fix it."
tldr: "Check the app directly from the proxy host (`curl -v http://127.0.0.1:3000/`). If that fails, start/fix the app or correct the proxy's upstream address and port (and bind the app to 0.0.0.0 in containers). If it works, read the proxy's error log; for AWS ALB set the app's keep-alive timeout above the ALB idle timeout (Node: `server.keepAliveTimeout = 65000`)."
keywords: 502 bad gateway error proxy load balancer cloudflare 502 apache proxy error invalid response from upstream aws alb 502 keepalive timeout upstream down port docker 0.0.0.0 gunicorn node
related: [web-nginx-502-bad-gateway, web-504-gateway-timeout, web-503-service-unavailable]
---
## What it means

`502` is always sent by an **intermediary**: a reverse proxy (nginx, Apache, Caddy, Traefik), a load balancer (AWS ALB/ELB, GCP, Azure), or a CDN (Cloudflare). It means: "I forwarded your request to the upstream server, and what came back was not a valid HTTP response" (connection refused, reset, closed early, or garbage).

Compare: `504` means the upstream answered too slowly; `503` usually means no healthy upstream at all. See the [HTTP status codes reference](/tools/http-status-codes/).

If you only visit the site: reload after a minute, and if it persists the site owner must fix it. The rest is for whoever runs the server.

## Step 1: find out which layer returns the 502

The error page tells you. A Cloudflare-branded page with a Ray ID means Cloudflare couldn't get a valid response from your origin. A plain `nginx` or `Apache` page means that proxy couldn't reach the app behind it. The `Server:` header helps:

```bash
curl -sI https://example.com | grep -i '^server'
```

## Cause 1: the app isn't running or listens elsewhere

From the proxy machine (or container), call the upstream directly, using exactly the address in the proxy config:

```bash
curl -v http://127.0.0.1:3000/
ss -ltnp | grep 3000
```

`Connection refused` means nothing listens there. Start the app or fix the port in the proxy config:

- Apache: `ProxyPass / http://127.0.0.1:3000/`
- Caddy: `reverse_proxy 127.0.0.1:3000`
- nginx: `proxy_pass http://127.0.0.1:3000;` (see the [nginx 502 page](/web/web-nginx-502-bad-gateway/) for nginx specifics)

Check why it stopped: `journalctl -u myapp -n 100`, `docker logs app`, `pm2 logs`.

## Cause 2: Docker networking

Inside a container, `127.0.0.1` is the container itself. Two classic mistakes:

1. The app binds to `127.0.0.1` inside its container, so nothing outside can connect. Bind to all interfaces: `--host 0.0.0.0` (uvicorn, Vite), `-b 0.0.0.0:8000` (gunicorn), `app.listen(3000, "0.0.0.0")`.
2. The proxy container uses `localhost:3000` to reach another container. Use the Compose service name instead: `http://app:3000`.

## Cause 3: the app crashes or is killed during the request

If simple pages work but some requests return 502, the worker dies while handling them: an unhandled exception that kills the process, an out-of-memory kill (`dmesg | grep -i kill`), or a worker timeout (gunicorn logs `WORKER TIMEOUT` and kills the worker after 30 s by default). Fix the crash, add memory, or raise the worker timeout for slow endpoints.

## Cause 4: keep-alive race with a load balancer (intermittent 502s)

AWS ALB reuses connections to your targets. If your app closes an idle connection *before* the ALB does, the ALB sometimes sends a request on a connection that is just closing, and returns 502. Make the app's keep-alive timeout longer than the ALB idle timeout (60 s by default):

```js
// Node.js http server
server.keepAliveTimeout = 65000;
server.headersTimeout = 66000;
```

```bash
gunicorn app:app --keep-alive 75
```

## Cause 5: Cloudflare-specific

The Cloudflare error page shows a diagram of Browser, Cloudflare and Host, with the failing part marked. If the **Host** is marked, the problem is your origin server: it is down, or a firewall blocks Cloudflare's IP ranges. Allow those ranges and test the origin directly (bypassing Cloudflare) with `curl -v --resolve example.com:443:ORIGIN_IP https://example.com/`.

## Cause 6: invalid response from the upstream

Huge response headers (many cookies), speaking HTTPS to an HTTP upstream (or the reverse), or a malformed response. The proxy's error log names the reason, e.g. Apache: `/var/log/apache2/error.log`, Caddy: `journalctl -u caddy`.
