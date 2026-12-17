---
error: "Invalid command 'RewriteEngine', perhaps misspelled or defined by a module not included in the server configuration"
error_full: |
  AH00526: Syntax error on line 3 of /etc/apache2/sites-enabled/000-default.conf:
  Invalid command 'RewriteEngine', perhaps misspelled or defined by a module not included in the server configuration
  /var/www/html/.htaccess: Invalid command 'RewriteEngine', perhaps misspelled or defined by a module not included in the server configuration
cat: web
description: "Apache doesn't know the RewriteEngine directive because mod_rewrite isn't loaded. In a vhost config Apache refuses to start; in an .htaccess file every request under that folder returns 500 Internal Server Error."
tldr: "On Debian/Ubuntu: `sudo a2enmod rewrite && sudo systemctl restart apache2`. On RHEL/Fedora make sure `LoadModule rewrite_module modules/mod_rewrite.so` is present (in /etc/httpd/conf.modules.d/00-base.conf) and restart httpd. Verify with `apachectl -M | grep rewrite`."
keywords: apache invalid command rewriteengine perhaps misspelled or defined by a module not included in the server configuration mod_rewrite a2enmod rewrite htaccess 500 internal server error loadmodule rewrite_module httpd apache2 ah00526 wordpress laravel
related: [web-500-internal-server-error, web-apache-ah00558-could-not-reliably-determine-the-servers-fully-qualified-domain-name, web-403-forbidden]
---
## What it means

Most Apache directives come from modules. `RewriteEngine`, `RewriteRule` and `RewriteCond` belong to **mod_rewrite**. If that module isn't loaded, Apache treats them as unknown words and stops:

- In the main config or a virtual host, `apachectl configtest` fails with `AH00526: Syntax error ...` and Apache won't (re)start.
- In an `.htaccess` file, Apache keeps running, but requests to that directory get **500 Internal Server Error**, and the message appears in the error log (`/var/log/apache2/error.log` or `/var/log/httpd/error_log`).

This is common on fresh installs, since Debian/Ubuntu don't enable mod_rewrite by default, and with WordPress, Laravel or other apps whose `.htaccess` relies on pretty URLs.

Check which modules are loaded:

```bash
apachectl -M | grep -i rewrite      # Debian/Ubuntu also: apache2ctl -M
```

## Fix 1: Debian / Ubuntu

```bash
sudo a2enmod rewrite
sudo apache2ctl configtest
sudo systemctl restart apache2
```

`a2enmod` creates the symlink `/etc/apache2/mods-enabled/rewrite.load`. A `reload` is not always enough to load a new module; use `restart`.

## Fix 2: RHEL, CentOS, Rocky, Fedora

mod_rewrite is normally loaded in `/etc/httpd/conf.modules.d/00-base.conf`. Make sure this line exists and isn't commented out:

```apache
LoadModule rewrite_module modules/mod_rewrite.so
```

```bash
sudo apachectl configtest
sudo systemctl restart httpd
```

## Fix 3: Windows, XAMPP, WAMP, custom builds

Open `httpd.conf` (e.g. `C:\xampp\apache\conf\httpd.conf`) and remove the `#` in front of:

```apache
LoadModule rewrite_module modules/mod_rewrite.so
```

Restart Apache from the control panel. In WAMP you can also tick *Apache → Apache modules → rewrite_module* in the tray menu.

## Fix 4: rules are ignored after enabling the module

Once the module loads, the error disappears, but `.htaccess` rules only take effect if overrides are allowed for that directory. In your vhost or `apache2.conf`:

```apache
<Directory /var/www/html>
    AllowOverride All
    Require all granted
</Directory>
```

Restart Apache again. With `AllowOverride None`, Apache doesn't even read `.htaccess`.

## Make config portable with IfModule

If the same `.htaccess` must work on servers where mod_rewrite may be missing, wrap the rules. Missing module then means "rules skipped" instead of 500:

```apache
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteRule ^index\.php$ - [L]
</IfModule>
```

Only do this when the site works without the rewrites; otherwise the error hides a real problem.

## Same error for other directives

The same message with another directive means another module is missing:

| Directive | Module | Debian/Ubuntu |
|-----------|--------|---------------|
| `Header` | mod_headers | `a2enmod headers` |
| `ExpiresActive` | mod_expires | `a2enmod expires` |
| `ProxyPass` | mod_proxy + mod_proxy_http | `a2enmod proxy proxy_http` |
| `SSLEngine` | mod_ssl | `a2enmod ssl` |

Restart Apache after enabling.
