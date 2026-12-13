---
error: "401 Unauthorized"
error_full: |
  HTTP/1.1 401 Unauthorized
  WWW-Authenticate: Bearer error="invalid_token"
  {"message":"Unauthorized","statusCode":401}
cat: web
description: "The server did not accept the request's credentials: the Authorization header is missing, malformed, expired or wrong. 401 means \"who are you?\"; 403 means \"I know who you are, and the answer is no\"."
tldr: "Send valid credentials in the right format: `curl -H \"Authorization: Bearer $TOKEN\" https://api.example.com/me`. Check the token isn't expired (decode it), that the header name and `Bearer ` prefix are correct, that you're using the right key for the environment, and that CORS preflight `OPTIONS` requests are allowed without auth."
keywords: 401 unauthorized http 401 authorization header bearer token expired jwt api key www-authenticate basic auth 401 vs 403 preflight options
related: [web-cors-no-access-control-allow-origin, web-nginx-403-forbidden, git-the-requested-url-returned-error-401]
---
## What it means

The server requires authentication for this resource and the request either had no credentials or had ones it rejected. A correct 401 response includes a `WWW-Authenticate` header naming the expected scheme (`Basic`, `Bearer`, ...), sometimes with a reason:

```bash
curl -i https://api.example.com/me
```

Compare with **403 Forbidden**: there, the server recognised you but you lack permission. Re-logging in fixes a 401; it usually doesn't fix a 403.

## Cause 1: the Authorization header is missing or malformed

Common mistakes: forgetting the `Bearer ` prefix, a typo in the header name, quotes or a newline inside the token, or the header not being forwarded.

```bash
# correct
curl -H "Authorization: Bearer $TOKEN" https://api.example.com/me

# HTTP Basic
curl -u alice:secret https://api.example.com/me
```

```js
fetch('/api/me', {
  headers: { Authorization: `Bearer ${token}` },
});
```

If you read the token from a file or env var, strip whitespace: `TOKEN=$(tr -d '\n' < token.txt)`.

## Cause 2: the token is expired or for a different audience

JWT access tokens are short-lived. Paste the token into the [JWT decoder](/tools/jwt-decoder/) and check `exp` (expiry, Unix seconds — convert it with the [timestamp converter](/tools/unix-timestamp-converter/)), `aud` and `iss`. Fix by refreshing the token, or by requesting it for the API's audience. A server clock that is off by minutes also causes valid tokens to be rejected; check `timedatectl` on the server.

## Cause 3: wrong key or wrong environment

A test-mode API key sent to the live endpoint, a key that was rotated or revoked, or a staging token sent to production all produce 401. Regenerate the key in the provider's dashboard and make sure the deployed app reads the new value (restart it after changing env vars).

## Cause 4: the proxy drops the header

Some setups strip `Authorization` before it reaches the app. With nginx, `proxy_pass` forwards it by default, but check you're not overriding it. With Apache + PHP-FPM/CGI the header is often lost; a common workaround is:

```apache
SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1
```

Log the incoming headers in the app to confirm what actually arrives.

## Cause 5: CORS preflight is being authenticated

When a browser sends a cross-origin request with an `Authorization` header, it first sends an `OPTIONS` preflight **without** credentials. If your auth middleware runs on `OPTIONS` too, the preflight gets a 401 and the browser reports a CORS error. Let `OPTIONS` requests through before the auth check (most CORS middleware does this when registered before the auth middleware).

## Cause 6: cookies not sent

For cookie-based sessions on a different origin, `fetch` needs `credentials: 'include'`, and the cookie needs `SameSite=None; Secure`. Otherwise the session cookie is never sent and every request is anonymous.
