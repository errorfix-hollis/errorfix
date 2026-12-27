---
error: "curl: (56) Recv failure: Connection reset by peer"
error_full: |
  curl: (56) Recv failure: Connection reset by peer
  curl: (56) OpenSSL SSL_read: Connection reset by peer, errno 104
cat: web
description: "curl exit code 56 means the connection was established but then the other side (or something in between) killed it with a TCP reset. Usually a wrong protocol or port, a crashed or not-ready server, or a proxy/firewall. Here's how to find it."
tldr: "Run `curl -v` and see when the reset happens. Right after connecting to a port mapped from Docker: the app inside listens on 127.0.0.1, so bind it to 0.0.0.0. Using `https://` on an HTTP port (or the reverse): fix the scheme. Server just started: wait for it to be ready. Otherwise check the server logs, proxy settings (`env | grep -i proxy`) and firewalls/IDS between you and the host."
keywords: curl 56 recv failure connection reset by peer errno 104 docker port 0.0.0.0 127.0.0.1 ssl_read openssl proxy firewall http https wrong port
related: [web-curl-7-failed-to-connect-connection-refused, web-err-connection-reset, node-error-socket-hang-up-econnreset]
---
## What it means

Exit code 56 (`CURLE_RECV_ERROR`) is a failure while *receiving* data. "Connection reset by peer" (errno 104, `ECONNRESET`) means a TCP RST packet arrived: the connection existed, then the remote end, or a device in the middle, aborted it. Compare:

- exit 7 `Connection refused`: nothing listening, connection never opened
- exit 28: no answer at all
- exit 56 reset: connected, then killed

`curl -v` shows the timing. If the reset arrives straight after `Connected to`, suspect causes 1-3. If it comes after the request was sent, or mid-download, suspect causes 4-5.

## Cause 1: Docker port published, but the app listens on 127.0.0.1

This is the classic case with `docker run -p 8080:8080`. Docker's proxy accepts the connection on the host, tries the container, finds nothing listening on the container's external interface, and resets. Bind the app to all interfaces inside the container:

```bash
# Flask
flask run --host=0.0.0.0 --port=8080
# Django
python manage.py runserver 0.0.0.0:8080
# Uvicorn
uvicorn main:app --host 0.0.0.0 --port 8080
# Vite dev server
vite --host 0.0.0.0
```

For Node, `app.listen(8080)` without a host binds all interfaces; `app.listen(8080, '127.0.0.1')` does not. Check inside the container: `docker exec <c> ss -ltn` (or `netstat -ltn`) should show `0.0.0.0:8080` or `:::8080`, not `127.0.0.1:8080`. Also confirm the right container port: `-p host:container`.

## Cause 2: wrong protocol for the port

Sending TLS to a plain HTTP server, or talking to a non-HTTP service (database, SSH, Redis) on that port, often ends in a reset. Check the scheme: `http://host:8080` vs `https://host:8443`.

## Cause 3: server not ready or crashing

A server that is still starting, or crashes on each request, resets connections. Check its logs (`docker logs <c>`, `journalctl -u <service>`), and retry after it reports ready. With curl in scripts: `curl --retry 5 --retry-connrefused --retry-delay 2 ...`.

## Cause 4: a proxy, load balancer or firewall cuts it

Corporate proxies, IDS/IPS appliances and some ISPs reset connections they don't like (blocked domains, unknown TLS, large uploads). Check for proxy variables:

```bash
env | grep -i proxy
curl -v --noproxy '*' https://example.com/
```

Try from another network to confirm. Load balancers may also reset connections that stay idle longer than their idle timeout.

## Cause 5: server limits hit during upload/download

The server may abort when a request body is too large or a request runs past its timeout. Look at the server's error log for the request; for nginx see `client_max_body_size` ([413 Request Entity Too Large](/web/web-nginx-413-request-entity-too-large/)). For HTTP/2 issues, test with `curl --http1.1`.

## Cause 6: TLS version or cipher rejected (old servers)

`OpenSSL SSL_read: Connection reset by peer` during the handshake can mean the server rejected the TLS version. Test explicitly:

```bash
curl -v --tlsv1.2 https://example.com/
openssl s_client -connect example.com:443 -servername example.com
```
