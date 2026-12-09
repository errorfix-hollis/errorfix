---
error: "ERR_CONNECTION_CLOSED"
error_full: |
  This site can't be reached
  example.com unexpectedly closed the connection.
  ERR_CONNECTION_CLOSED
cat: web
description: "Chrome connected to the server, but the connection was closed before any response arrived. The cause is either on your side (VPN, proxy, antivirus, firewall, broken network stack) or the server dropped the connection (TLS misconfigured, wrong port, overloaded)."
tldr: "Check if other devices/networks can open the site. Locally: disable VPN/proxy and extensions, try Incognito, flush DNS and reset the network stack (Windows: `ipconfig /flushdns` and `netsh winsock reset`, then reboot). If it's your server, test with `curl -v https://example.com` and `openssl s_client -connect example.com:443 -servername example.com` and check the web server's error log."
keywords: err_connection_closed chrome unexpectedly closed the connection this site can't be reached err connection closed vpn proxy winsock reset tls handshake server closed connection
related: [web-err-connection-reset, web-err-empty-response, web-err-ssl-protocol-error]
---
## What it means

The TCP connection was established, then closed by one side (or something in between) before the browser got an HTTP response. Compare:

- `ERR_CONNECTION_REFUSED`: nothing is listening on the port
- `ERR_CONNECTION_RESET`: the connection was reset abruptly (TCP RST)
- `ERR_EMPTY_RESPONSE`: closed after the request was sent, with zero bytes back
- `ERR_CONNECTION_CLOSED`: closed cleanly, often during the TLS handshake

First decide whose problem it is: open the site on another device, on mobile data, or via `curl` from a server. If it only fails for you, it's local.

## Cause 1: VPN, proxy or security software

VPNs, corporate proxies, antivirus "web shields" and parental filters intercept connections and can close the ones they block or fail to inspect.

**Fix:**

- Disconnect the VPN and test again.
- Chrome uses system proxy settings. Windows: Settings → Network & internet → Proxy (turn off "Use a proxy server" if you don't need it). macOS: System Settings → Network → Details → Proxies.
- Temporarily disable antivirus HTTPS scanning or the firewall to test.

## Cause 2: browser state or extensions

Try an Incognito window (extensions are off by default there). If it works, disable extensions one by one. Also clear the site's data: click the icon left of the address bar → Site settings → Clear data. `chrome://net-internals/#sockets` → "Flush socket pools" closes stale connections.

## Cause 3: broken local network stack or DNS

Windows (Command Prompt as administrator):

```bat
ipconfig /flushdns
netsh winsock reset
netsh int ip reset
```

Reboot afterwards. On macOS flush the DNS cache:

```bash
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

Also try another DNS server (1.1.1.1 or 8.8.8.8), and restart your router. ISPs and networks that block a site sometimes close the connection instead of showing a block page.

## Cause 4 (site owners): TLS misconfiguration

If the server closes connections during the handshake, all visitors are affected. Test:

```bash
curl -v https://example.com/
openssl s_client -connect example.com:443 -servername example.com
```

Look for:

- **no certificate for that hostname (SNI):** a server block or load balancer listener missing for the domain; some servers close the connection instead of serving a default certificate
- **HTTPS sent to an HTTP-only port**, or a port that speaks another protocol
- **certificate or key files unreadable** after renewal: check the web server's error log (`/var/log/nginx/error.log`) and reload the service
- **no protocol or cipher in common** with the browser

## Cause 5 (site owners): the server drops connections

Overloaded servers, connection limits, `fail2ban`/WAF rules that ban your IP, or a crashed upstream behind a proxy can all close connections. Check the server's logs, connection counts (`ss -s`), and whether your own IP has been banned (`sudo fail2ban-client status`).
