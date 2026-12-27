---
error: "curl: (28) Operation timed out"
error_full: |
  curl: (28) Failed to connect to example.com port 443 after 75003 ms: Couldn't connect to server
  curl: (28) Operation timed out after 30001 milliseconds with 0 bytes received
  curl: (28) Connection timed out after 10001 milliseconds
cat: web
description: "curl exit code 28 means a timeout fired: either the TCP connection never completed (firewall, wrong IP, blocked port) or the server accepted it but didn't answer in time. Here's how to tell them apart and fix each."
tldr: "Run `curl -v --connect-timeout 10 https://host/` and see where it stops. Stuck at `Trying 1.2.3.4:443...` means a network/firewall/security-group problem or IPv6 not routed (try `curl -4`). Connected but `0 bytes received` means the server is slow: raise `--max-time`, or fix the slow endpoint. Check proxies with `env | grep -i proxy`."
keywords: curl 28 operation timed out connection timed out after milliseconds 0 bytes received connect-timeout max-time firewall security group ipv6 curl -4 proxy slow server
related: [web-curl-7-failed-to-connect-connection-refused, web-err-connection-timed-out, ssh-connection-timed-out]
---
## What it means

Exit code 28 (`CURLE_OPERATION_TIMEDOUT`) means a time limit ran out. There are two very different situations:

- **Connect phase timed out**: `Failed to connect ... after N ms` or `Connection timed out after N milliseconds`. Packets to the server got no reply. Usually a firewall silently dropping traffic, a wrong IP, or a broken route.
- **Transfer timed out**: `Operation timed out after N milliseconds with 0 bytes received` (or some bytes). The connection worked, but the response didn't finish within `--max-time` / `-m`.

Use verbose mode to see which:

```bash
curl -v --connect-timeout 10 https://example.com/
```

If the last line is `* Trying 203.0.113.10:443...`, it's the connect phase. If you see `* Connected to ...` and TLS/request lines, then a pause, it's the server.

## Cause 1: firewall or security group drops the port

A dropped packet gives a timeout; a rejected one gives `Connection refused` (exit 7). Check the cloud security group / network ACL, `ufw`/`firewalld`/`iptables` on the server, and whether the service listens on a public interface:

```bash
# on the server
ss -ltnp | grep ':443'                 # Linux
lsof -nP -iTCP:443 -sTCP:LISTEN        # macOS
sudo ufw status
```

Test raw TCP from the client: `nc -vz -w 5 example.com 443`.

## Cause 2: IPv6 address that isn't routed

If `Trying` shows an IPv6 address (`[2001:db8::1]:443`) and hangs, your network may have broken IPv6. Force IPv4 to confirm:

```bash
curl -4 -v https://example.com/
```

If that works, fix IPv6 on the network or keep `-4` for scripts.

## Cause 3: wrong IP (DNS points somewhere stale)

Compare what curl tries with what you expect:

```bash
getent hosts example.com                      # Linux
dscacheutil -q host -a name example.com       # macOS
```

An old A record, an `/etc/hosts` entry, or a private IP not reachable from where you run curl all produce timeouts.

## Cause 4: proxy required or wrongly set

In corporate networks direct connections are dropped and only the proxy works; elsewhere, a stale `https_proxy` points at a proxy that no longer exists. Check `env | grep -i proxy`, then try with `-x http://proxy:3128` or `--noproxy '*'`.

## Cause 5: the server is slow (transfer timeout)

If you set `-m 30` / `--max-time 30` and the endpoint needs longer, raise it or remove it. For large downloads use a low-speed limit instead of a total time:

```bash
curl --connect-timeout 10 --speed-limit 1000 --speed-time 60 -O https://example.com/big.iso
```

That aborts only if speed stays under 1000 bytes/s for 60 seconds. For APIs that hang with `0 bytes received`, check the server's logs: a stuck database query or an upstream call is the usual reason, and a reverse proxy in front may return [504 Gateway Timeout](/web/web-504-gateway-timeout/) instead.

## Cause 6: Docker / localhost confusion

From inside a container, `localhost` is the container itself. Use the service name on a shared network, or `host.docker.internal` (Docker Desktop; on Linux add `--add-host=host.docker.internal:host-gateway`).

## Retries in scripts

For flaky networks:

```bash
curl --retry 3 --retry-delay 2 --connect-timeout 10 -m 60 https://example.com/api
```
