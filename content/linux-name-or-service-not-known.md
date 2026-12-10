---
error: "Name or service not known"
error_full: |
  ping: api.example.com: Name or service not known
  ssh: Could not resolve hostname db01: Name or service not known
  socket.gaierror: [Errno -2] Name or service not known
cat: linux
description: "The system resolver looked the hostname up and got a definitive \"doesn't exist\" answer (EAI_NONAME). The name is misspelled or malformed, isn't in DNS or /etc/hosts, or the lookup goes to a DNS server that doesn't know it."
tldr: "Check the exact name you passed (no `https://`, no port, no trailing spaces). Test resolution with `getent hosts name` and `dig name` (or `resolvectl query name`). Add internal names to DNS or `/etc/hosts`. In Docker, put containers on a user-defined network and use the service/container name."
keywords: linux name or service not known errno -2 gaierror eai_noname ping ssh curl could not resolve host dns /etc/hosts resolv.conf resolvectl getent docker container hostname python socket
related: [linux-temporary-failure-in-name-resolution, ssh-could-not-resolve-hostname, git-could-not-resolve-host]
---
## What it means

Programs resolve names with `getaddrinfo()`, which follows `/etc/nsswitch.conf` (usually `/etc/hosts` first, then DNS). `Name or service not known` (`EAI_NONAME`, `[Errno -2]` in Python) means the lookup completed and the name wasn't found.

That's different from [Temporary failure in name resolution](/linux/linux-temporary-failure-in-name-resolution/) (`EAI_AGAIN`, `[Errno -3]`), which means no DNS server could be reached at all.

Test the same path your programs use, then DNS directly:

```bash
getent hosts api.example.com          # uses nsswitch: /etc/hosts + DNS
dig +short api.example.com            # asks DNS only (package dnsutils / bind-utils)
resolvectl query api.example.com      # on systemd-resolved systems
```

## Cause 1: the name is malformed

Very common, especially in config files and environment variables:

```bash
ping https://api.example.com     # wrong: ping wants a hostname
ping api.example.com             # right
```

Also check for a port in the host field (`db:5432` passed where only a host is expected), a trailing space or newline, or a Windows `\r` at the end of a value read from a `.env` file:

```bash
printf '%s' "$DB_HOST" | od -c
```

## Cause 2: the name doesn't exist in DNS

Typos, an expired domain, or a record that hasn't been created yet. Compare with a public resolver:

```bash
dig +short api.example.com @1.1.1.1
```

If public DNS knows it but your machine doesn't, your configured DNS server is the problem (Cause 3).

## Cause 3: internal name, wrong DNS server

Names like `db01` or `service.internal` only exist on a company/VPN DNS server. Check which servers you're using:

```bash
resolvectl status          # systemd-resolved
cat /etc/resolv.conf
```

Connect the VPN, fix the search domain, or use the fully qualified name (`db01.corp.example.com`). A short name like `db01` only resolves if a `search` domain is configured.

## Cause 4: missing /etc/hosts entry

For local names, or a machine's own hostname (which also causes `sudo: unable to resolve host`):

```
# /etc/hosts
127.0.0.1   localhost
127.0.1.1   myhost
10.0.0.15   db01
```

## Cause 5: Docker containers can't see each other by name

On the default `bridge` network, containers can't resolve each other's names. Use a user-defined network (Compose creates one automatically):

```bash
docker network create appnet
docker run -d --name db --network appnet postgres
docker run --rm --network appnet alpine ping -c1 db
```

In Compose, use the **service name** (`db`), not `localhost`, and make sure both services are on the same network.

## Cause 6: Kubernetes service names

Use `service.namespace` or the full `service.namespace.svc.cluster.local` when calling across namespaces; a bare `service` only works inside the same namespace. Test from a pod:

```bash
kubectl run -it --rm dnstest --image=busybox:1.36 --restart=Never -- nslookup my-svc.my-namespace
```
