---
error: "AH00558: apache2: Could not reliably determine the server's fully qualified domain name"
error_full: |
  AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
cat: web
description: "A warning, not an error: Apache has no global `ServerName` and couldn't work out a fully qualified hostname for the machine, so it guessed an address. Apache still starts; set `ServerName` globally to silence it."
tldr: "Debian/Ubuntu: `echo 'ServerName localhost' | sudo tee /etc/apache2/conf-available/servername.conf && sudo a2enconf servername && sudo apache2ctl configtest && sudo systemctl reload apache2`. RHEL/Fedora: add `ServerName localhost` to `/etc/httpd/conf/httpd.conf`. If Apache still fails to start, the real error is a different line."
keywords: apache ah00558 could not reliably determine the server's fully qualified domain name using 127.0.1.1 set the servername directive globally apache2ctl configtest httpd ubuntu docker
related: [web-nginx-bind-address-already-in-use, linux-sudo-unable-to-resolve-host, linux-job-for-service-failed-because-the-control-process-exited-with-error-code]
---
## What it means

Apache uses the server-wide `ServerName` to build self-referencing URLs (redirects, `UseCanonicalName`). When it's not set at the global level, Apache asks the OS for the machine's hostname and tries to resolve it to a fully qualified name. If that fails — common on fresh VMs, containers and laptops — it falls back to an IP address (often `127.0.1.1` from `/etc/hosts` on Debian/Ubuntu) and prints AH00558.

`ServerName` inside a `<VirtualHost>` does **not** suppress it; the check is for the main server config.

## Fix 1: set ServerName globally (Debian/Ubuntu)

```bash
echo 'ServerName localhost' | sudo tee /etc/apache2/conf-available/servername.conf
sudo a2enconf servername
sudo apache2ctl configtest      # should print "Syntax OK"
sudo systemctl reload apache2
```

Use your real hostname instead of `localhost` if you like (e.g. `ServerName www.example.com`). Appending the line directly to `/etc/apache2/apache2.conf` also works; the separate conf file just survives package upgrades more cleanly.

## Fix 2: RHEL, CentOS, Rocky, Fedora (httpd)

Edit `/etc/httpd/conf/httpd.conf`; there is a commented `#ServerName www.example.com:80` line. Replace it with:

```apache
ServerName localhost
```

```bash
sudo apachectl configtest
sudo systemctl reload httpd
```

## Fix 3: Docker `httpd` and `php:apache` images

The message appears on every container start. Add the directive in the image:

```dockerfile
# php:*-apache (Debian-based, apache2 layout)
RUN echo 'ServerName localhost' > /etc/apache2/conf-available/servername.conf \
 && a2enconf servername
```

```dockerfile
# official httpd image
RUN echo 'ServerName localhost' >> /usr/local/apache2/conf/httpd.conf
```

## Fix 4: fix the hostname instead

If you'd rather have Apache detect the name correctly, give the host a resolvable FQDN:

```bash
hostnamectl                       # current hostname
sudo hostnamectl set-hostname web1.example.com
```

and make sure `/etc/hosts` maps it:

```
127.0.1.1   web1.example.com web1
```

## Apache still doesn't start?

AH00558 never stops Apache on its own. If `systemctl start apache2` fails, read the full output:

```bash
sudo apache2ctl configtest
sudo journalctl -u apache2 -n 50 --no-pager
```

The usual real causes are a port already in use (`AH00072: make_sock: could not bind to address [::]:80`), a syntax error in a site config, or a module directive used without the module enabled (e.g. `Invalid command 'RewriteEngine'` → `sudo a2enmod rewrite`).
