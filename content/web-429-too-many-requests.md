---
error: "429 Too Many Requests"
error_full: |
  HTTP/1.1 429 Too Many Requests
  Retry-After: 30
  requests.exceptions.HTTPError: 429 Client Error: Too Many Requests for url: https://api.example.com/v1/items
cat: web
description: "The server is rate limiting you: the client sent more requests than allowed in a time window. Slow down, honour Retry-After, or raise the limit if you own the server."
tldr: "On the client, wait the number of seconds in the `Retry-After` header and retry with exponential backoff; batch or cache requests and authenticate (API keys usually get higher limits). On your own nginx, tune `limit_req zone=... burst=20 nodelay` and set `limit_req_status 429`."
keywords: 429 too many requests rate limit rate limited retry-after exponential backoff api limit nginx limit_req throttling http 429 status code
related: [web-504-gateway-timeout, web-405-method-not-allowed, docker-toomanyrequests-pull-rate-limit]
---
## What it means

`429` is the HTTP status for rate limiting. The server counts requests per client (by IP, API key, token or account) and rejects them once you go over a quota. Many APIs send a `Retry-After` header (seconds, or an HTTP date) and headers such as `X-RateLimit-Remaining` / `X-RateLimit-Reset` (names vary by provider). See the [HTTP status codes reference](/tools/http-status-codes/) for related codes.

Look at the response headers first:

```bash
curl -sI https://api.example.com/v1/items | grep -i -E 'retry-after|ratelimit'
```

## Cause 1: your client sends requests too fast

Loops that fire requests back to back, parallel workers, or retries without delay all hit limits quickly.

**Fix:** retry with backoff and respect `Retry-After`. Python:

```python
import time, random, requests

def get_with_retry(url, max_tries=6, **kw):
    for attempt in range(max_tries):
        r = requests.get(url, timeout=30, **kw)
        if r.status_code != 429:
            r.raise_for_status()
            return r
        wait = r.headers.get("Retry-After")
        delay = int(wait) if wait and wait.isdigit() else 2 ** attempt
        time.sleep(delay + random.random())
    raise RuntimeError("still rate limited")
```

JavaScript:

```js
async function fetchRetry(url, opts = {}, tries = 6) {
  for (let i = 0; i < tries; i++) {
    const res = await fetch(url, opts);
    if (res.status !== 429) return res;
    const ra = Number(res.headers.get("retry-after"));
    await new Promise(r => setTimeout(r, (ra || 2 ** i) * 1000));
  }
  throw new Error("still rate limited");
}
```

Also limit concurrency (a small worker pool instead of `Promise.all` over thousands of URLs).

## Cause 2: unauthenticated or shared quota

Anonymous requests often get a much lower limit, and the quota is shared by everyone behind the same IP (office NAT, CI runners, cloud functions). GitHub's API is a well known example.

**Fix:** send your API key or token, cache responses you request repeatedly, and use bulk/batch endpoints where the API offers them. If you need more, check the provider's plan or ask for a quota increase.

## Cause 3: your own server's rate limiter is too strict

nginx's `limit_req` rejects excess requests with **503** by default; many setups change it to 429. A burst of page assets or an SPA making many API calls can trip it.

```nginx
http {
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

    server {
        location /api/ {
            limit_req zone=api burst=20 nodelay;
            limit_req_status 429;
            proxy_pass http://backend;
        }
    }
}
```

`burst` lets short spikes through instead of rejecting every request above the rate. Behind a load balancer or CDN, make sure `$binary_remote_addr` is the real client IP (use the `realip` module), otherwise all users share one bucket.

For app-level limiters (express-rate-limit, Django Ratelimit, Spring/Bucket4j), check the same two things: the limit value and which key identifies a client.

## Cause 4: bot protection / WAF

Cloudflare and other WAFs can return 429 for scrapers or traffic that looks automated. Slow down, identify your client with a real `User-Agent`, and use the site's official API if there is one.
