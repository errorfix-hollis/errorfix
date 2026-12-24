---
error: "Error response from daemon: Pool overlaps with other one on this address space"
error_full: |
  Error response from daemon: Pool overlaps with other one on this address space
  failed to create network myapp_default: Error response from daemon: Pool overlaps with other one on this address space
cat: docker
description: "Docker refused to create a network because the subnet you asked for (in `docker network create --subnet` or a Compose `ipam` block) is already used by another Docker network. Find the conflicting network and remove it or pick a different subnet."
tldr: "List subnets with `docker network inspect $(docker network ls -q) --format '{{.Name}} {{range .IPAM.Config}}{{.Subnet}}{{end}}'`, then remove the old network (`docker network rm NAME` or `docker network prune`) or change the `subnet:` in your compose file to a free range."
keywords: docker pool overlaps with other one on this address space network create subnet compose ipam config docker network prune default-address-pools daemon.json 172.18.0.0/16
related: [docker-network-not-found, docker-network-has-active-endpoints, docker-found-orphan-containers]
---
## What it means

Every Docker network gets an IP address pool (a subnet). Two networks on the same daemon can't use overlapping subnets. You get this error when you set a subnet explicitly and another Docker network already covers part of it, for example:

```yaml
networks:
  backend:
    ipam:
      config:
        - subnet: 172.20.0.0/16
```

while an older network (often left over from another Compose project, or the same project under a different folder name) already has `172.20.0.0/16` or a range inside it.

## Step 1: find the network that owns the subnet

```bash
docker network inspect $(docker network ls -q) \
  --format '{{.Name}} {{range .IPAM.Config}}{{.Subnet}} {{end}}'
```

Look for a subnet that overlaps yours. `172.20.0.0/16` overlaps `172.20.5.0/24`, for example. The [subnet calculator](/tools/subnet-calculator/) shows exactly which addresses a CIDR covers.

## Fix 1: remove the old network

If it belongs to a stopped project:

```bash
docker network rm old_project_default
```

If containers are still attached you get `network has active endpoints`; stop that project first (`docker compose -p old_project down`) or disconnect them with `docker network disconnect`.

To remove all networks not used by any container:

```bash
docker network prune
```

## Fix 2: pick a free subnet

Change your compose file or command to a range nothing else uses:

```bash
docker network create --subnet 10.50.0.0/24 mynet
```

```yaml
networks:
  backend:
    ipam:
      config:
        - subnet: 10.50.0.0/24
```

Then `docker compose down && docker compose up -d`.

## Fix 3: don't hard-code a subnet at all

Unless something outside Docker needs a fixed range (firewall rules, a VPN), remove the `ipam` block. Docker then picks a free pool automatically and the conflict can't happen.

## Related: "could not find an available, non-overlapping IPv4 address pool"

```text
could not find an available, non-overlapping IPv4 address pool among the defaults to assign to the network
```

This is the opposite case: you didn't set a subnet, and Docker ran out of its default pools (common after many Compose projects, each creating its own network). Fix by pruning unused networks:

```bash
docker network prune
```

or by giving the daemon more, smaller pools in `/etc/docker/daemon.json`:

```json
{
  "default-address-pools": [
    { "base": "10.200.0.0/16", "size": 24 }
  ]
}
```

```bash
sudo systemctl restart docker
```

That gives 256 networks of /24 each. Choose a `base` that doesn't clash with your LAN or VPN ranges, otherwise containers can't reach those hosts.
