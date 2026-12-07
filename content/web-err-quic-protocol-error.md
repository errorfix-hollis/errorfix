---
error: "ERR_QUIC_PROTOCOL_ERROR"
error_full: |
  This site can't be reached
  The webpage at https://example.com/ might be temporarily down or it may have moved permanently to a new web address.
  ERR_QUIC_PROTOCOL_ERROR
cat: web
description: "Chrome tried to load the site over HTTP/3 (QUIC, which runs on UDP port 443) and the QUIC connection failed. Usually a firewall, VPN, proxy or antivirus is interfering with UDP, or the server's HTTP/3 setup is broken."
tldr: "Quick test: open `chrome://flags/#enable-quic`, set Experimental QUIC protocol to Disabled, relaunch. If that fixes it, something on your network blocks or breaks UDP 443 (VPN, antivirus HTTPS scanning, corporate firewall); allow it or keep QUIC off. Site owners: check the Alt-Svc header and that UDP 443 is open, or temporarily disable HTTP/3 (e.g. the Cloudflare HTTP/3 toggle)."
keywords: err_quic_protocol_error chrome quic http3 udp 443 disable quic chrome flags experimental quic protocol vpn antivirus firewall alt-svc cloudflare http/3 nginx quic edge
related: [web-err-http2-protocol-error, web-err-connection-reset, web-err-ssl-protocol-error]
---
## What it means

Chrome (and Edge, Brave, Opera) use HTTP/3 when a site advertises it in an `Alt-Svc` response header. HTTP/3 runs over QUIC on **UDP** port 443, while normal HTTPS uses TCP 443. `ERR_QUIC_PROTOCOL_ERROR` means the QUIC session broke: packets were dropped, modified or rejected. Browsers normally fall back to TCP, but not always, especially after a QUIC connection was established and then fails mid-way.

If the site works in another browser or on another network (e.g. phone hotspot), the problem is on your side.

## Fix 1: disable QUIC in the browser (quick test)

1. Open `chrome://flags/#enable-quic` (Edge: `edge://flags/#enable-quic`).
2. Set **Experimental QUIC protocol** to **Disabled**.
3. Click Relaunch.

The browser now uses HTTP/2 over TCP. If the error is gone, find the network component that breaks UDP (below) or leave QUIC off. In managed Chrome, admins can turn it off with the `QuicAllowed` policy.

## Fix 2: VPN, proxy and antivirus

Common culprits:

- **Antivirus / security suites with HTTPS or web scanning** (they inspect TCP traffic but mishandle QUIC). Turn off web/HTTPS scanning briefly to test, then add an exception or update the product.
- **VPN clients** that tunnel UDP poorly or have a low MTU. Try disconnecting, or switch the VPN protocol.
- **Proxy extensions or system proxies**. Disable extensions in an Incognito window to test.

## Fix 3: firewall / router / corporate network

Some firewalls block or rate-limit UDP 443 but don't reject it cleanly, so the browser waits and then fails. On networks you control, allow outbound UDP 443, or block it with a clear reject so browsers fall back to TCP immediately. On corporate networks, ask IT; many intentionally block QUIC so traffic goes through their inspection proxy.

Also reset the browser's network state: `chrome://net-internals/#sockets` -> Flush socket pools, and `chrome://net-internals/#dns` -> Clear host cache.

## Fix 4: for site owners

If many users see it, your HTTP/3 endpoint is the problem:

- Check what you advertise:

```bash
curl -sI https://example.com | grep -i alt-svc
# alt-svc: h3=":443"; ma=86400
```

- Make sure UDP 443 is open in the server firewall and cloud security group (TCP 443 alone isn't enough), and that a load balancer in front actually supports QUIC.
- In nginx (1.25+ with HTTP/3 support), both `listen 443 quic reuseport;` and `listen 443 ssl;` must be set up, and the `Alt-Svc` header should only be sent when QUIC really works.
- On Cloudflare, HTTP/3 is a toggle under Speed / Network settings; turn it off temporarily to confirm.

Removing the `Alt-Svc` header (or lowering its `ma` max-age) stops browsers from trying QUIC; clients that cached it retry over QUIC until the max-age expires.

## Related

Similar protocol-level failures over TCP show up as [ERR_HTTP2_PROTOCOL_ERROR](/web/web-err-http2-protocol-error/) or [ERR_CONNECTION_RESET](/web/web-err-connection-reset/).
