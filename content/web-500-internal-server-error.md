---
error: "500 Internal Server Error"
error_full: |
  500 Internal Server Error
  HTTP ERROR 500
  This page isn't working. example.com is currently unable to handle this request.
  The server encountered an internal error or misconfiguration and was unable to complete your request.
cat: web
description: "The server hit an unhandled error while building the response. The browser can't tell you why; the real message is in the server's error log or application log."
tldr: "Read the server log first: `sudo tail -n 50 /var/log/nginx/error.log` or `/var/log/apache2/error.log`, and your app's log (`journalctl -u myapp -n 100`). Fix the exception or config error it shows, e.g. a bad `.htaccess` directive, wrong file permissions, a missing env var or a crashed database connection."
keywords: 500 internal server error http error 500 server log apache htaccess php error nginx application exception misconfiguration
related: [web-nginx-502-bad-gateway, web-503-service-unavailable, java-spring-whitelabel-error-page]
---
## What it means

HTTP 500 is the generic "something went wrong on the server" status. The request reached the server, but the code or configuration handling it failed and no more specific status was chosen. The page in the browser almost never contains the cause — by design, so internals are not leaked to visitors. Your job is to find the log line written at the same moment. (See the [HTTP status codes reference](/tools/http-status-codes/) for how 500 differs from 502/503/504.)

## Step 1: find the real error

```bash
# nginx (also shows upstream/PHP-FPM errors)
sudo tail -n 50 /var/log/nginx/error.log

# Apache
sudo tail -n 50 /var/log/apache2/error.log      # Debian/Ubuntu
sudo tail -n 50 /var/log/httpd/error_log        # RHEL/Fedora

# app running as a systemd service
journalctl -u myapp -n 100 --no-pager

# container
docker logs --tail 100 mycontainer
```

Reproduce the request while running `tail -f` on the log so you see the matching line.

## Cause 1: unhandled exception in your application

Most 500s are a stack trace in the app log: a `NullPointerException`, `KeyError`, undefined variable, failed DB query, and so on. Fix the exception, then add error handling so expected failures return a proper 4xx instead.

For local debugging only, turn on detailed errors:

- PHP: `ini_set('display_errors', 1); error_reporting(E_ALL);`
- Django: `DEBUG = True` in settings (never in production)
- Flask: `flask run --debug`
- Express: errors are printed to the terminal running `node`

## Cause 2: bad `.htaccess` or server config (Apache)

A typo or a directive for a module that isn't enabled gives a 500 for every request. The error log shows something like:

```
/var/www/html/.htaccess: Invalid command 'RewriteEngine', perhaps misspelled or defined by a module not included in the server configuration
```

Enable the module or fix the line:

```bash
sudo a2enmod rewrite
sudo apachectl configtest
sudo systemctl reload apache2
```

To confirm `.htaccess` is the culprit, rename it temporarily and reload the page.

## Cause 3: file permissions

The web server user (`www-data`, `nginx`, `apache`) must be able to read your files and traverse every parent directory; upload/cache folders need write access.

```bash
namei -l /var/www/html/index.php        # shows permissions on each path component
sudo chown -R www-data:www-data /var/www/html/storage
```

Use the [chmod calculator](/tools/chmod-calculator/) if you are unsure which mode to set. Avoid `chmod 777`.

## Cause 4: missing configuration or environment variables

The app starts but crashes per request because a secret, API key or `DATABASE_URL` isn't set in the production environment (it worked locally because of a `.env` file). Check the variables the service actually sees:

```bash
sudo cat /proc/$(pgrep -f myapp | head -1)/environ | tr '\0' '\n'
```

## Cause 5: a dependency is down

If the database, cache or an upstream API is unreachable, many frameworks surface it as a 500. The log will show a connection refused or timeout; fix that service first.

## After fixing

Clear any framework/opcode caches, reload the server, and request the page again with `curl -i https://example.com/path` to confirm the status line is no longer `500`.
