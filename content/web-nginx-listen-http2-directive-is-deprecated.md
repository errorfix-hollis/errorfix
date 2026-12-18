---
error: "nginx: [warn] the \"listen ... http2\" directive is deprecated, use the \"http2\" directive instead"
error_full: |
  nginx: [warn] the "listen ... http2" directive is deprecated, use the "http2" directive instead in /etc/nginx/sites-enabled/example.conf:3
  nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
  nginx: configuration file /etc/nginx/nginx.conf test is successful
cat: web
description: "Since nginx 1.25.1, HTTP/2 is enabled with a separate `http2 on;` directive instead of the `http2` parameter of `listen`. The old form still works but prints this warning on every config test and reload."
tldr: "Replace `listen 443 ssl http2;` with `listen 443 ssl;` plus `http2 on;` inside the server block (do the same for `listen [::]:443 ssl http2;`). Then `sudo nginx -t && sudo systemctl reload nginx`. Only do this on nginx 1.25.1 or newer (`nginx -v`); older versions don't know `http2 on`."
keywords: nginx warn listen http2 directive is deprecated use the http2 directive instead http2 on nginx 1.25.1 listen 443 ssl http2 certbot sites-enabled reload
related: [web-nginx-ssl-directive-is-deprecated, web-nginx-unknown-directive, web-err-http2-protocol-error]
---
## What it means

Older configs enable HTTP/2 like this:

```nginx
listen 443 ssl http2;
```

nginx 1.25.1 added a standalone `http2` directive and deprecated the `listen` parameter. It's a warning, not an error: `nginx -t` still reports success and HTTP/2 still works. But it shows up on every reload and in logs, and the old form may be removed in a future release.

Check your version first:

```bash
nginx -v
```

## Fix: use `http2 on;`

Before:

```nginx
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name example.com;
    ...
}
```

After:

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name example.com;
    ...
}
```

Then test and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

The warning includes the file and line (`example.conf:3`). Find all occurrences at once:

```bash
sudo grep -rn "listen.*http2" /etc/nginx/
```

Look in `sites-available` / `sites-enabled`, `conf.d`, and any included snippets. Certbot-managed blocks are fine to edit; Certbot doesn't rewrite the `listen` line on renewal.

## Several server blocks on the same port

The `http2` parameter on `listen` applied to the whole address:port, so adding it to one server block effectively enabled HTTP/2 for every block on `443`. `http2 on;` is set per server block (it can also go in the `http` block to apply to all). If you want HTTP/2 everywhere, the simplest option is:

```nginx
http {
    http2 on;
    ...
}
```

## Don't use it on old nginx

On nginx older than 1.25.1, `http2 on;` fails the config test with `unknown directive "http2"`, so keep `listen ... http2` there. Distribution packages lag: for example, Ubuntu 24.04 ships nginx 1.24, which needs the old syntax, while the nginx.org packages are newer. If you share one config across servers with different versions, keep the old syntax until all are upgraded; the warning is harmless.

## Related warnings

- `the "ssl" directive is deprecated, use the "listen ... ssl" directive instead`: the older `ssl on;` form; see [nginx ssl directive is deprecated](/web/web-nginx-ssl-directive-is-deprecated/).
- HTTP/3: also configured with its own directives (`listen 443 quic;` plus `http3 on;`, available since 1.25.0), separate from `http2`.

## Verify HTTP/2 still works

```bash
curl -sI --http2 https://example.com | head -1
# HTTP/2 200
```

If you see `HTTP/1.1`, check that the server block you edited is the one serving that name and that `ssl` is still on the `listen` line.
