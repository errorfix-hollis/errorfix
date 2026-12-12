---
error: "503 Service Unavailable"
error_full: |
  HTTP/1.1 503 Service Unavailable
  503 Service Temporarily Unavailable
  no healthy upstream
cat: web
description: "The server (or a proxy/load balancer in front of it) is up but can't handle the request right now: the backend is down, overloaded, in maintenance, or has no healthy instances."
tldr: "Find which layer returns the 503: check the response headers (`curl -sI https://example.com`) and the proxy/load balancer logs. Then fix that layer: restart or scale the backend, fix failing health checks so targets are healthy, check Kubernetes Service endpoints with `kubectl get endpoints <svc>`, or raise nginx `limit_req`/`limit_conn` limits if they're rejecting traffic."
keywords: 503 service unavailable service temporarily unavailable no healthy upstream load balancer health check nginx limit_req kubernetes ingress endpoints aws alb retry-after maintenance overloaded
related: [web-nginx-502-bad-gateway, web-504-gateway-timeout, web-429-too-many-requests]
---
## What it means

503 means "temporarily can't serve". Unlike 502 (bad reply from upstream) or 504 (upstream too slow), a 503 is usually generated on purpose by something that knows the service isn't available: a load balancer with no healthy targets, a proxy whose rate limit was hit, an app server whose worker pool is full, or a maintenance page. Servers may send a `Retry-After` header saying when to try again. See the [HTTP status codes reference](/tools/http-status-codes/).

As a **visitor**, all you can do is wait and retry. The rest of this page is for whoever runs the site.

## Step 1: find who sends the 503

```bash
curl -sI https://example.com/ | head -20
```

The `Server` header and body text are clues: `no healthy upstream` is Envoy/Istio, `503 Service Temporarily Unavailable` with `nginx` is nginx itself, `awselb/2.0` is an AWS load balancer, Cloudflare and CDNs have their own branded pages. Then read that component's logs.

## Cause 1: no healthy backends behind the load balancer

The load balancer marks targets unhealthy when health checks fail, and returns 503 when none are left (for example an AWS ALB with no healthy registered targets).

- Check that the app is running and listening on the port the health check uses.
- Request the health check path yourself from inside the network: `curl -i http://10.0.1.5:8080/health`.
- Make sure the health endpoint returns 200 quickly and doesn't depend on slow external services.

## Cause 2: Kubernetes Service has no endpoints

An ingress controller returns 503 when the Service has no ready Pods:

```bash
kubectl get endpoints myapp -n myns     # empty = no ready pods selected
kubectl get pods -n myns -l app=myapp
kubectl describe svc myapp -n myns
```

Typical reasons: the Service `selector` doesn't match the Pod labels, readiness probes fail, Pods are in `CrashLoopBackOff`, or the deployment is scaled to 0.

## Cause 3: nginx rate or connection limits

`limit_req` and `limit_conn` reject excess requests with 503 by default. The error log shows `limiting requests, excess: ...`. Raise the limits, add `burst`, or return 429 instead, which is clearer for clients:

```nginx
limit_req zone=api burst=20 nodelay;
limit_req_status 429;
limit_conn_status 429;
```

## Cause 4: backend overloaded or out of workers

App servers return 503 when their queue is full (PHP-FPM `max_children` reached, a thread pool exhausted, Gunicorn workers all busy behind a proxy that gives up). Check CPU/memory, the app server's own logs, and slow database queries. Scale horizontally, add workers if there's spare CPU and RAM, and fix slow endpoints.

## Cause 5: maintenance mode or a deploy in progress

Frameworks have maintenance switches (`php artisan down` in Laravel returns 503 until `php artisan up`). WordPress shows "Briefly unavailable for scheduled maintenance" while a `.maintenance` file exists in the site root; delete it if an update crashed. Rolling deploys that stop all instances at once also cause short 503 bursts.

## Cause 6: the service crashed

On a plain server:

```bash
systemctl status myapp
journalctl -u myapp -n 100
```

Fix the crash and set `Restart=on-failure` in the unit so it comes back automatically.

## For API clients

Treat 503 as retryable: retry with exponential backoff and honour `Retry-After` if present. Don't retry non-idempotent requests blindly.
