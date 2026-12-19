---
error: "AH00072: make_sock: could not bind to address"
error_full: |
  (98)Address already in use: AH00072: make_sock: could not bind to address [::]:80
  (98)Address already in use: AH00072: make_sock: could not bind to address 0.0.0.0:80
  no listening sockets available, shutting down
  AH00015: Unable to open logs
  Action 'start' failed.
cat: web
description: "Apache could not open its listening port. Either another process (nginx, another Apache, Skype/IIS on Windows) already holds the port, Apache's config has the same Listen twice, or it lacks permission to bind (SELinux or a non-root user on a port below 1024)."
tldr: "Find what owns the port: `sudo ss -ltnp 'sport = :80'`. Stop it (`sudo systemctl stop nginx`) or move Apache to another port in `/etc/apache2/ports.conf`. Remove duplicate `Listen 80` lines (`grep -rn '^\\s*Listen' /etc/apache2 /etc/httpd`). For `(13)Permission denied` on a custom port with SELinux: `sudo semanage port -a -t http_port_t -p tcp 8081`."
keywords: apache ah00072 make_sock could not bind to address 80 443 address already in use no listening sockets available shutting down ah00015 unable to open logs httpd apache2 ports.conf listen selinux permission denied xampp
related: [web-apache-ah00558-could-not-reliably-determine-the-servers-fully-qualified-domain-name, linux-address-already-in-use, web-nginx-bind-address-already-in-use]
---
## What it means

At startup Apache opens a socket for every `Listen` directive. `AH00072` means one of those `bind()` calls failed. The number in parentheses is the OS error and tells you why:

- `(98)Address already in use` (Linux) / `(OS 10048)Only one usage of each socket address...` (Windows): something already listens on that address and port.
- `(13)Permission denied`: Apache isn't allowed to bind that port.
- `(99)Cannot assign requested address`: the IP in `Listen 192.0.2.10:80` isn't configured on this machine.

`no listening sockets available, shutting down` and `AH00015: Unable to open logs` are follow-on messages. Fix the bind error and they go away.

## Cause 1: another program owns the port

```bash
sudo ss -ltnp 'sport = :80'
sudo ss -ltnp 'sport = :443'
# or
sudo lsof -i :80
```

Common culprits are nginx, a second Apache instance, Docker containers that publish port 80, Caddy, or a dev server.

### Fix 1

Stop and disable the other service, or move one of them:

```bash
sudo systemctl stop nginx
sudo systemctl disable nginx
sudo systemctl restart apache2     # httpd on RHEL/Fedora
```

If an old Apache process is stuck (for example after a failed reload), `sudo systemctl stop apache2`, check `ss` again, and kill any remaining `apache2`/`httpd` PIDs before starting.

To run Apache on another port, edit `/etc/apache2/ports.conf` (Debian/Ubuntu) or `/etc/httpd/conf/httpd.conf` (RHEL), change `Listen 80` to e.g. `Listen 8080`, and update the matching `<VirtualHost *:8080>`.

## Cause 2: the same Listen appears twice

Apache tries to bind each `Listen` line. Two identical lines means it binds once, then fails on the second with "Address already in use", even though nothing else is running.

```bash
grep -rn '^\s*Listen' /etc/apache2/ 2>/dev/null
grep -rn '^\s*Listen' /etc/httpd/  2>/dev/null
```

Typical duplicates: `Listen 443` in both `ports.conf` and a site file, or `Listen 80` added to `httpd.conf` *and* a file under `conf.d/`. Keep one, then:

```bash
sudo apachectl configtest
sudo systemctl restart apache2
```

## Cause 3: permission denied

### Ports below 1024 as a normal user

Only root (or a process with `CAP_NET_BIND_SERVICE`) can bind ports under 1024. Start Apache through systemd/`sudo`, not as your own user, or use a port such as 8080.

### SELinux (RHEL, CentOS, Fedora, Rocky, Alma)

SELinux only lets httpd bind ports labelled `http_port_t`. For a custom port:

```bash
sudo semanage port -l | grep http_port_t
sudo semanage port -a -t http_port_t -p tcp 8081
sudo systemctl restart httpd
```

`semanage` is in the `policycoreutils-python-utils` package.

## Cause 4: Windows / XAMPP / WAMP

On Windows, port 80 is often taken by IIS (World Wide Web Publishing Service), Skype (older versions) or another web stack. Find the PID:

```bat
netstat -ano | findstr :80
tasklist /FI "PID eq 1234"
```

Stop that service, or in XAMPP change `Listen 80` in `httpd.conf` and `Listen 443` in `httpd-ssl.conf` to free ports. If `netstat` shows PID 4 (System), it's usually IIS or `http.sys`; stopping the *World Wide Web Publishing Service* frees it.

## Check

```bash
sudo apachectl configtest
sudo systemctl status apache2 --no-pager
sudo journalctl -u apache2 -n 30 --no-pager
```

Once the port is free and Listen lines are unique, Apache starts normally.
