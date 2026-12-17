---
error: "nginx: [warn] the \"ssl\" directive is deprecated, use the \"listen ... ssl\" directive instead"
error_full: |
  nginx: [warn] the "ssl" directive is deprecated, use the "listen ... ssl" directive instead in /etc/nginx/sites-enabled/example.conf:4
  nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
  nginx: configuration file /etc/nginx/nginx.conf test is successful
cat: web
description: "Your server block enables TLS with the old `ssl on;` directive. It has been deprecated since nginx 1.15.0; the supported way is to add the ssl parameter to the listen directive."
tldr: "Delete `ssl on;` and add `ssl` to the listen lines instead: `listen 443 ssl;` and `listen [::]:443 ssl;`. Then run `sudo nginx -t && sudo systemctl reload nginx`. Search all configs with `grep -rn \"ssl on\" /etc/nginx/`."
keywords: nginx warn the ssl directive is deprecated use the listen ssl directive instead ssl on listen 443 ssl http2 directive deprecated nginx -t server block certbot
related: [web-nginx-no-ssl-certificate-is-defined, web-nginx-unknown-directive, web-ssl-error-rx-record-too-long]
---
## What it means

Older nginx guides enable HTTPS like this:

```nginx
server {
    listen 443;
    ssl on;
    ...
}
```

`ssl on;` was deprecated in **nginx 1.15.0** in favour of the `ssl` parameter on `listen`. It is still only a `[warn]` on versions that accept it, and `nginx -t` reports success, so the site keeps working. But it's worth fixing: deprecated directives can be dropped in later releases (turning the warning into an `unknown directive` error that stops nginx from starting), and `ssl on;` applies TLS to *every* `listen` in the block, which breaks plain-HTTP listeners in the same server block.

The warning includes the file and line number. To find every occurrence:

```bash
grep -rn "ssl on" /etc/nginx/
```

## Fix: move ssl to the listen directive

Before:

```nginx
server {
    listen 443;
    listen [::]:443;
    server_name example.com;

    ssl on;
    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
}
```

After:

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
}
```

Test and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Keep all the other `ssl_*` directives (`ssl_certificate`, `ssl_protocols`, `ssl_ciphers` ...); only the bare `ssl on;` / `ssl off;` goes away.

## One server block for HTTP and HTTPS

With the `listen` parameter you can serve both ports from the same block, which `ssl on;` couldn't do:

```nginx
server {
    listen 80;
    listen 443 ssl;
    server_name example.com;
    ssl_certificate     /etc/ssl/example.crt;
    ssl_certificate_key /etc/ssl/example.key;
}
```

If HTTP on port 80 returned "The plain HTTP request was sent to HTTPS port" before, `ssl on;` was the reason.

## Every listen on 443 needs the ssl parameter

If you remove `ssl on;` but forget `ssl` on one of the `listen` lines (often the IPv6 one), that listener serves plain HTTP on port 443. Browsers then show errors like `SSL_ERROR_RX_RECORD_TOO_LONG` or `ERR_SSL_PROTOCOL_ERROR`. Also, if a `listen ... ssl` has no `ssl_certificate` in scope, nginx complains with [no "ssl_certificate" is defined](/web/web-nginx-no-ssl-certificate-is-defined/).

## The similar http2 warning

On nginx 1.25.1 and newer you may also see:

```
nginx: [warn] the "listen ... http2" directive is deprecated, use the "http2" directive instead
```

Fix it the opposite way: remove `http2` from the `listen` line and add a separate directive:

```nginx
listen 443 ssl;
http2 on;
```

Keep `listen 443 ssl http2;` if you also need to support nginx older than 1.25.1, since the `http2` directive doesn't exist there.
