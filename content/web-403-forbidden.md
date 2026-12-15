---
error: "403 Forbidden"
error_full: |
  HTTP/1.1 403 Forbidden
  403 Forbidden - You don't have permission to access this resource.
  Forbidden: You don't have permission to access / on this server.
cat: web
description: "The server understood the request and knows what you asked for, but refuses to serve it. Unlike 401, logging in again usually doesn't help: the server, a firewall or the app decided this client may not access this resource."
tldr: "Check who sends the 403 (`curl -I https://site/path` and look at the `Server` header). For your own server: fix file permissions (`chmod 644` files, `755` directories), add an index file or allow access in the config (Apache `Require all granted`). For an API: the token lacks the required scope/role. Behind Cloudflare/WAF: check its firewall events."
keywords: 403 forbidden http status you don't have permission to access this resource apache require all granted file permissions index html waf cloudflare api scope s3 accessdenied django csrf
related: [web-nginx-403-forbidden, web-401-unauthorized, web-405-method-not-allowed]
---
## What it means

`403 Forbidden` is a deliberate refusal. Compare it with similar codes (see the [HTTP status code reference](/tools/http-status-codes/)):

- **401 Unauthorized**: you are not authenticated; send credentials.
- **403 Forbidden**: you may be authenticated, but you are not allowed.
- **404 Not Found**: some servers return 404 instead of 403 to hide that a resource exists.

First find out **which layer** returned it. Check the response headers and body:

```bash
curl -sI https://example.com/path
curl -s https://example.com/path | head -20
```

A `Server: cloudflare` header or a WAF branded page means the block is in front of your server. `Server: Apache` / `nginx` with their default error page points at the web server config. A JSON body usually comes from the application or API.

## Cause 1: file system permissions (Apache, nginx)

The web server user (`www-data`, `apache`, `nginx`) must be able to read the file **and** traverse every parent directory:

```bash
namei -l /var/www/site/index.html
sudo chmod 755 /var/www /var/www/site
sudo find /var/www/site -type d -exec chmod 755 {} \;
sudo find /var/www/site -type f -exec chmod 644 {} \;
```

Files in a home directory (`/home/user/site`) often fail because `/home/user` is `750` or `700`. Use the [chmod calculator](/tools/chmod-calculator/) if the octal modes are unclear. On RHEL/Fedora, SELinux can also deny access: `ls -Z` and `sudo restorecon -Rv /var/www`.

For nginx specifically, see [403 Forbidden nginx](/web/web-nginx-403-forbidden/).

## Cause 2: no index file and directory listing disabled

Requesting a directory (`/` or `/docs/`) with no `index.html` / `index.php` gives 403 when listing is off. Add the index file, or for Apache make sure `DirectoryIndex` lists it:

```apache
DirectoryIndex index.php index.html
```

## Cause 3: access rules in the server config

Apache 2.4 denies access unless a `Require` directive allows it:

```apache
<Directory /var/www/site>
    Require all granted
    AllowOverride All
</Directory>
```

Also look for `Deny from`, `Require ip ...` or `Require all denied` in `.htaccess` files, and restart/reload after changes (`sudo apachectl configtest && sudo systemctl reload apache2`).

## Cause 4: a WAF, CDN or bot protection blocked you

Cloudflare, AWS WAF, ModSecurity and hosting firewalls return 403 for blocked IPs, countries, user agents or suspicious request bodies. Signs: it works in the browser but not from a script, or it works from one network but not another.

- If you own the site, check the firewall/security event log for the request and add an exception.
- If you are scripting someone else's site, a default `python-requests` or `curl` user agent is often blocked. Respect their terms and robots rules; use an official API where one exists.

## Cause 5: the API says you lack permission

For APIs, 403 usually means the credentials are valid but missing a scope, role or plan feature:

- GitHub: the token lacks a scope, or an org SSO/fine-grained token rule blocks it.
- AWS S3: `AccessDenied` from the bucket policy, IAM policy, or an object owned by another account.
- Google APIs: the API is not enabled for the project, or the account lacks the role.

Read the error body; it normally names the missing permission.

## Cause 6: CSRF protection in web frameworks

Django returns `403 Forbidden (CSRF verification failed)` for POST requests without a valid CSRF token. Add `{% csrf_token %}` to forms, send the `X-CSRFToken` header from JavaScript, and add your domain to `CSRF_TRUSTED_ORIGINS` when serving over HTTPS behind a proxy.
