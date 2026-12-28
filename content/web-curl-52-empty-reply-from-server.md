---
error: "curl: (52) Empty reply from server"
error_full: |
  * Empty reply from server
  * Closing connection
  curl: (52) Empty reply from server
cat: web
description: "curl connected and sent the request, but the server closed the connection without sending a single byte back. Typical reasons are http:// used on an HTTPS port, or a server process that crashed while handling the request."
tldr: "Try the other scheme first: `curl -v https://host:port/` (add `-k` for a self-signed certificate). If that isn't it, look at the server's log at the moment of the request: the process or worker probably crashed or was killed. Test the app directly, without the proxy or load balancer, to see which hop closes the connection."
keywords: curl 52 empty reply from server curle_got_nothing http on https port docker crash worker proxy load balancer connection closed
related: [web-curl-56-recv-failure-connection-reset-by-peer, web-err-empty-response, web-curl-7-failed-to-connect-connection-refused]
---
## What it means

The TCP connection worked and curl sent its request. Then the server closed the connection normally, without a status line, headers or body. curl treats "nothing at all" as an error (`CURLE_GOT_NOTHING`). Browsers show the same situation as `ERR_EMPTY_RESPONSE`.

How it differs from its neighbours:

- **(7)**: couldn't connect; nothing is listening.
- **(28)**: timed out waiting.
- **(52)**: connected, then closed cleanly with no data.
- **(56)**: connected, then the connection was reset or failed while receiving.

Because the connection succeeded, DNS and basic networking are fine. Something accepted the request and hung up.

```bash
curl -v http://localhost:8080/
```

Look for the lines starting with `>` (your request) followed directly by `Empty reply from server`.

## Cause 1: http:// on an HTTPS port

A TLS server expects an encrypted handshake. When it gets plain `GET / HTTP/1.1`, some servers simply close the connection. Try:

```bash
curl -v https://localhost:8443/
curl -vk https://localhost:8443/    # self-signed certificate, for testing only
```

If this works, correct the URL. Check health checks and proxy settings that point to the same port, too.

## Cause 2: the server crashed while handling the request

If the process or worker dies in the middle of a request, the operating system closes its connections. Watch the log while you repeat the request:

```bash
docker logs -f <container>
journalctl -u myapp -f
```

Look for a stack trace, a segmentation fault or a restart. Then check whether the kernel killed it for using too much memory:

```bash
sudo dmesg | grep -i "killed process"
docker inspect --format '{{.State.OOMKilled}} {{.State.ExitCode}}' <container>
```

If only one URL or only large requests fail, that code path is the suspect.

## Cause 3: the port belongs to something that isn't HTTP

The port may be used by another service, or by a program that speaks its own protocol. See what's listening:

```bash
sudo ss -ltnp | grep :8080            # Linux
sudo lsof -nP -iTCP:8080 -sTCP:LISTEN # macOS and Linux
```

With Docker, compare the mapping in `docker ps` with the port the app really uses inside the container.

## Cause 4: a proxy or load balancer closes the connection

Skip the hops one at a time. First, ignore any proxy configured on your own machine:

```bash
env | grep -i proxy
curl -v --noproxy '*' http://example.com/
```

Then run curl on the server itself, against the app's own port. If that works, the component in front of it is closing the connection; check its log and timeouts.

A server can also do this on purpose. In nginx, `return 444;` closes the connection without a response, and is often used in a default server block for unknown host names. Send the right name:

```bash
curl -v -H "Host: www.example.com" http://203.0.113.10/
```

## Cause 5: the server is still starting

In scripts, retry instead of failing on the first attempt. A plain `--retry` doesn't cover this error, so add `--retry-all-errors` (curl 7.71.0 or newer):

```bash
curl --retry 10 --retry-delay 2 --retry-all-errors http://localhost:8080/health
```

Don't use this for requests that aren't safe to repeat, such as a payment `POST`: the server may have processed the first one before it closed the connection.
