---
error: "ERR_ADDRESS_UNREACHABLE"
error_full: |
  This site can't be reached
  192.168.1.50 is unreachable.
  ERR_ADDRESS_UNREACHABLE
cat: web
description: "Chrome could not find any network route to the IP address. Usually the host is on a different or unreachable network, it is offline, a VPN is taking over routing, or the browser is blocked from the local network."
tldr: "Check basic reachability from the same machine: `ping 192.168.1.50` and `ip route get 192.168.1.50` (Windows `route print`). Make sure you're on the same network/subnet as the device, disconnect any VPN, and on macOS allow the browser under Privacy & Security > Local Network."
keywords: err_address_unreachable chrome this site cant be reached is unreachable local ip router 192.168 vpn subnet local network permission macos android dev server
related: [web-err-connection-refused, web-err-connection-timed-out, web-err-name-not-resolved]
---
## What it means

The browser resolved the name (or you typed an IP), but the operating system said there is no way to reach that address: the network stack returned "host unreachable" or "network unreachable". This differs from:

- `ERR_CONNECTION_REFUSED`: the host answered but nothing listens on that port.
- `ERR_CONNECTION_TIMED_OUT`: packets went out but no reply came back.

It happens mostly with private addresses (`192.168.x.x`, `10.x.x.x`, `172.16-31.x.x`), such as a router admin page, a NAS, or a dev server on another machine.

## Cause 1: the device is offline or has another IP

If the target is on your LAN and doesn't answer ARP, the OS reports it unreachable. Check:

```bash
ping 192.168.1.50
ip neigh | grep 192.168.1.50      # Linux: FAILED/INCOMPLETE means no ARP reply
arp -a                            # macOS / Windows
```

Confirm the device is powered on and connected, and look up its current address in the router's DHCP client list. DHCP can hand out a different IP after a reboot; give servers a static lease.

## Cause 2: you're on a different network

Your laptop is on guest Wi-Fi, mobile data, or a different subnet (e.g. `192.168.0.x` while the device is on `192.168.1.x`). Compare addresses:

```bash
ip -4 addr          # Linux
ipconfig            # Windows
ifconfig            # macOS
```

To find the router's own address, look at the default gateway (`ip route | grep default`, or "Default Gateway" in `ipconfig`) instead of guessing `192.168.1.1`.

## Cause 3: a VPN captures the route

Many VPN clients route all traffic, including private ranges, through the tunnel, or block LAN access outright. Ask the OS which interface it would use:

```bash
ip route get 192.168.1.50                 # Linux
route -n get 192.168.1.50                 # macOS
```

If the answer is the VPN interface (`tun0`, `utun3`, `wg0`), disconnect the VPN or enable its "allow LAN access" / split tunneling option. The same applies when your home subnet overlaps the corporate subnet behind the VPN.

## Cause 4: macOS Local Network permission

Since macOS Sequoia, apps need permission to talk to devices on the local network. If it was denied for Chrome, local addresses fail while internet sites work. Open System Settings > Privacy & Security > Local Network and enable the browser, then restart it.

## Cause 5: a dev server on a phone or another machine

Opening `http://192.168.1.20:5173` from a phone fails if the phone is on mobile data or a guest network isolated from other clients (AP/client isolation). Put both devices on the same non-guest network. Also start the dev server on all interfaces (`vite --host`, `next dev -H 0.0.0.0`) — though that mistake usually gives `ERR_CONNECTION_REFUSED` instead.

## Still failing

Restart the router and the device, then try another browser or `curl -v http://192.168.1.50/` to rule out browser extensions or a stale socket pool (`chrome://net-internals/#sockets` > Flush socket pools).
