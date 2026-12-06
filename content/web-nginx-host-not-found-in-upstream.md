---
error: "nginx: [emerg] host not found in upstream"
error_full: |
  nginx: [emerg] host not found in upstream "app:3000" in /etc/nginx/conf.d/default.conf:12
  nginx: configuration file /etc/nginx/nginx.conf test failed
cat: web
description: "nginx resolves hostnames in `proxy_pass` and `upstream` blocks once, at startup. If the name can't be resolved at that moment (typo, container not on the same Docker network, DNS not ready yet), nginx refuses to start."
tldr: "Check the name resolves from where nginx runs: `getent hosts app`. In Docker Compose, use the service name, put both services on the same network and start the backend first. To stop nginx failing when the backend isn't up yet, resolve at request time: `resolver 127.0.0.11 valid=10s; set $backend http://app:3000; proxy_pass $backend;`."
keywords: nginx emerg host not found in upstream proxy_pass docker compose service name network resolver 127.0.0.11 depends_on nginx -t restart
related: [web-nginx-502-bad-gateway, web-nginx-unknown-directive, web-nginx-upstream-timed-out-110-connection-timed-out]
---
## What it means

When nginx loads its config, every hostname used in `proxy_pass http://name:port`, `fastcgi_pass`, or a `server` line inside an `upstream {}` block is looked up via the system resolver. If any lookup fails, the whole config is rejected with `[emerg]` and nginx doesn't start (or `nginx -s reload` keeps the old config).

Test the config and the name:

```bash
sudo nginx -t
getent hosts app            # on the nginx host or inside the nginx container
```

## Cause 1: typo or wrong hostname

Check the exact name in the error. `localhost` vs a service name, a missing domain suffix, or an old hostname are common. For a local backend, use the IP to rule out DNS:

```nginx
proxy_pass http://127.0.0.1:3000;
```

## Cause 2: Docker — the backend isn't reachable by that name

Inside Docker, names resolve through Docker's embedded DNS, and only for containers on the **same user-defined network**.

- In Compose, use the **service name** (`app`), not `container_name` of another project or `localhost`. Inside the nginx container, `localhost` is nginx itself.
- Both services must share a network. Compose puts them on a default network automatically if they're in the same file; across projects you need a shared external network.
- With plain `docker run`, the default `bridge` network has no name resolution. Create a network:

```bash
docker network create web
docker run -d --name app --network web my-app
docker run -d --name proxy --network web -p 80:80 nginx
```

## Cause 3: the backend isn't running yet

Docker only registers a container's name while it exists. If nginx starts before `app` (or `app` crashed), the name doesn't resolve. In Compose:

```yaml
services:
  nginx:
    image: nginx
    depends_on:
      - app
  app:
    build: .
```

`depends_on` controls start order but not readiness, and doesn't help if `app` later restarts or is removed. For that, use Fix 4.

## Fix 4: resolve at request time with a variable

When `proxy_pass` contains a variable, nginx resolves the name per request using the `resolver` you configure, so startup no longer fails:

```nginx
server {
    listen 80;
    resolver 127.0.0.11 valid=10s;    # Docker's embedded DNS
    set $backend http://app:3000;

    location / {
        proxy_pass $backend;
    }
}
```

While the backend is down, requests get a 502 instead of nginx refusing to start. Outside Docker, set `resolver` to your DNS server.

Caveat: with a variable, nginx doesn't rewrite the URI the way it does for `proxy_pass http://app:3000/;` inside a `location /api/` block. If you relied on that prefix stripping, add a `rewrite` such as `rewrite ^/api/(.*)$ /$1 break;`.

## Cause 5: DNS not ready at boot

On a VM, nginx may start before the network is up and fail on public hostnames, though `systemctl restart nginx` later works. Ensure the unit waits for the network:

```bash
sudo systemctl edit nginx
```

```ini
[Unit]
Wants=network-online.target
After=network-online.target
```
