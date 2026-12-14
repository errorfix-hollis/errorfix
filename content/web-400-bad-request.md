---
error: "400 Bad Request"
error_full: |
  400 Bad Request
  Your browser sent a request that this server could not understand.
  HTTP/1.1 400 Bad Request
cat: web
description: "The server rejected the request as malformed: bad JSON or wrong Content-Type, invalid URL characters, oversized cookies or headers, or plain HTTP sent to an HTTPS port."
tldr: "In a browser, clear the site's cookies and retry. In code, send valid JSON with `Content-Type: application/json`, URL-encode query values, and read the response body, which usually names the bad field. `curl -v` shows exactly what was sent."
keywords: 400 bad request http error malformed request syntax invalid json content-type cookie too large url encoding plain http request sent to https port api
related: [web-nginx-400-request-header-or-cookie-too-large, web-405-method-not-allowed, web-401-unauthorized]
---
## What it means

HTTP 400 is a client error: the server (or a proxy in front of it) decided the request itself is invalid, so it didn't process it. Retrying the same request gives the same result. Something in the request has to change.

Always read the response body first. APIs usually explain the problem (`"missing field email"`, `"invalid JSON at position 12"`). Look up other codes with the [HTTP status code reference](/tools/http-status-codes/).

```bash
curl -v -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ann"}'
```

`-v` prints the request and response headers so you can compare with what your code sends.

## Cause 1 (browser): corrupted or oversized cookies

If a website suddenly shows 400 for you but works in a private window, a cookie is the problem. nginx says `400 Bad Request - Request Header Or Cookie Too Large`.

Fix: clear cookies for that site only (Chrome: lock icon in the address bar → Cookies and site data → delete; Firefox: lock icon → Clear cookies and site data). Server owners can raise the header limit; see [request header or cookie too large](/web/web-nginx-400-request-header-or-cookie-too-large/).

## Cause 2 (API): invalid JSON body or wrong Content-Type

A trailing comma, single quotes, or an unescaped character makes the body invalid. Validate it with the [JSON formatter](/tools/json-formatter/).

Also, the server only parses JSON if you say it's JSON:

```javascript
await fetch("/api/users", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "Ann" }),   // not the object itself
});
```

```python
requests.post(url, json={"name": "Ann"})   # sets body and Content-Type
# not: requests.post(url, data={"name": "Ann"}) when the API expects JSON
```

## Cause 3: missing or invalid parameters

Validation frameworks (Spring, ASP.NET, FastAPI uses 422 instead) return 400 for a missing required field, wrong type (`"age": "ten"`), or bad date format. Compare your payload with the API docs field by field.

## Cause 4: characters that aren't URL-encoded

Spaces, `#`, `&`, `%` or non-ASCII characters in a URL or query string can produce a malformed request. Encode values:

```javascript
const url = `/search?q=${encodeURIComponent(query)}`;
```

```python
requests.get(url, params={"q": query})   # requests encodes for you
```

Test strings with the [URL encoder](/tools/url-encode-decode/).

## Cause 5: plain HTTP sent to the HTTPS port

nginx answers `400 Bad Request: The plain HTTP request was sent to HTTPS port` when a client uses `http://host:443`. Use `https://`, or check that the proxy in front forwards to the right port and scheme.

## Cause 6: invalid Host header or bad framing

Proxies return 400 for a missing or invalid `Host` header, duplicate `Content-Length` headers, or a body that doesn't match `Content-Length`. This mostly happens with hand-built requests; let your HTTP library build them.

## Cause 7: expired or malformed tokens

Some OAuth endpoints return 400 (`invalid_grant`, `invalid_request`) rather than 401 for an expired authorization code, a wrong `redirect_uri`, or a reused refresh token. Inspect a JWT with the [JWT decoder](/tools/jwt-decoder/) to check its `exp` claim.
