---
error: "ERR_NETWORK_CHANGED"
error_full: |
  Your connection was interrupted
  A network change was detected.
  ERR_NETWORK_CHANGED
cat: web
description: "Chrome (and other Chromium browsers) cancelled a request because the computer's network configuration changed while it was loading: an adapter came up or went down, the IP address changed, or a VPN connected. Find what keeps changing the network and stop it."
tldr: "If it happens once, just reload. If it keeps happening, look for something that adds or removes network adapters: VPN clients, Docker/WSL/VirtualBox/Hyper-V virtual adapters, or Wi-Fi switching between networks. Disable unused adapters, pin one Wi-Fi network, then reset the network stack (Windows: `ipconfig /flushdns`, `netsh winsock reset`, reboot)."
keywords: err_network_changed chrome your connection was interrupted a network change was detected vpn docker virtual adapter wifi ipv6 netsh winsock reset flushdns edge brave
related: [web-err-connection-reset, web-err-name-not-resolved, web-dns-probe-finished-no-internet]
---
## What it means

Chromium watches the operating system's network state. When an interface appears or disappears, or an address or route changes, it throws away its open connections and fails in-flight requests with `ERR_NETWORK_CHANGED`, because they may now go out through a different network. A single occurrence after you join a Wi-Fi network or connect a VPN is normal. It's a problem when it keeps happening while "nothing" changes, because then something on the machine is flapping.

Firefox doesn't show this exact error, but the same flapping makes it load slowly or stall.

## Cause 1: VPN or proxy clients

VPN clients that reconnect, refresh their tunnel, or use split tunnelling change routes and add/remove a virtual adapter.

**Fix:** disconnect the VPN and test. If that helps, update the VPN client, turn off its "auto-reconnect"/"network lock" experiments, or switch it to a different protocol. Corporate VPNs that reconnect on a schedule show this error every time.

## Cause 2: virtual network adapters (Docker, WSL, VMs)

Docker Desktop, WSL 2, Hyper-V, VirtualBox and VMware create virtual adapters. When containers or VMs start and stop, adapters and routes change. On Linux, every `docker network create` or `docker compose up` adds a bridge interface, which Chrome sees as a network change.

**Fix:**
- Expect the error while you start/stop containers or VMs, and reload.
- Disable adapters you don't use. On Windows: *Control Panel → Network and Sharing Center → Change adapter settings*, right-click → *Disable*.
- Clean up unused Docker networks so fewer bridges come and go: `docker network prune`.

## Cause 3: Wi-Fi roaming or a weak connection

A laptop that jumps between two networks (a 2.4 GHz and a 5 GHz network with different names, a phone hotspot, a mesh node) gets a new address each time.

**Fix:** "forget" networks you don't want, turn off auto-connect for the hotspot, or use a cable to confirm the Wi-Fi is the cause. Restart the router if many devices see drops.

## Cause 4: IPv6 address changes

Some routers and ISPs change IPv6 prefixes or privacy addresses often. If the error goes away when IPv6 is disabled on the adapter, the network side is at fault. Disabling IPv6 on the adapter is a workaround; updating router firmware or contacting the ISP is the real fix.

## Fix: reset network settings and browser caches

**Windows (Command Prompt as administrator):**

```bat
ipconfig /flushdns
netsh winsock reset
netsh int ip reset
```

Reboot afterwards.

**macOS:**

```bash
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

**Chrome:** open `chrome://net-internals/#dns` and click *Clear host cache*, then `chrome://net-internals/#sockets` → *Flush socket pools*. Also try with extensions disabled (an incognito window without extensions), because proxy and VPN extensions change the network path too.

## For web developers

Your site can't prevent this error; it's caused by the visitor's machine. If your app makes long-running requests (uploads, streaming, websockets), retry them when they fail with a network error, and reconnect websockets automatically.
