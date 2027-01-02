---
error: "Missing privilege separation directory: /run/sshd"
error_full: |
  Missing privilege separation directory: /run/sshd
  sshd.service: Main process exited, code=exited, status=255/EXCEPTION
cat: ssh
description: "OpenSSH's server needs an empty, root-owned directory (`/run/sshd` on Debian/Ubuntu) for its unprivileged child process. `/run` is a tmpfs that is emptied at boot, so when sshd is started without its systemd unit (in a container, WSL, or by hand) the directory doesn't exist and sshd refuses to start."
tldr: "Create it: `sudo mkdir -p /run/sshd && sudo chmod 0755 /run/sshd`, then start sshd. In a Dockerfile add `RUN mkdir -p /run/sshd` (or do it in the entrypoint before `exec /usr/sbin/sshd -D`). On a normal systemd host, start sshd with `sudo systemctl start ssh` so the unit creates it."
keywords: sshd missing privilege separation directory /run/sshd /var/run/sshd docker container wsl sshd -t status=255 exception openssh server ubuntu debian
related: [ssh-sshd-no-hostkeys-available-exiting, ssh-kex-exchange-identification-connection-closed, ssh-connect-to-host-port-22-connection-refused]
---
## What it means

For privilege separation, sshd forks an unprivileged child that `chroot`s into an empty directory before handling network input. On Debian and Ubuntu that directory is `/run/sshd` (`/var/run/sshd` is the same place via a symlink). sshd checks it on startup — even `sudo sshd -t` (config test) fails with this message if it's missing.

`/run` lives in RAM and is wiped on every boot. On a regular Ubuntu/Debian server, the packaged `ssh.service` unit creates the directory each time it starts. You see this error when that unit isn't what started sshd.

## Fix 1: create the directory now

```bash
sudo mkdir -p /run/sshd
sudo chmod 0755 /run/sshd
sudo /usr/sbin/sshd -t        # config test, should print nothing
```

Then start sshd the way you normally do. The directory must be owned by root and not writable by group or others.

## Fix 2: Docker containers

Containers have no systemd, so nothing creates `/run/sshd`. Create it in the image and run sshd in the foreground:

```dockerfile
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y --no-install-recommends openssh-server \
 && rm -rf /var/lib/apt/lists/* \
 && mkdir -p /run/sshd
EXPOSE 22
CMD ["/usr/sbin/sshd", "-D", "-e"]
```

`-D` keeps sshd in the foreground (so the container stays up) and `-e` sends logs to stderr, visible with `docker logs`. If you mount a fresh tmpfs over `/run`, the directory from the image is hidden; create it in an entrypoint script instead:

```sh
#!/bin/sh
mkdir -p /run/sshd
exec /usr/sbin/sshd -D -e
```

If sshd complains about `no hostkeys available`, generate them with `ssh-keygen -A` (see the related page).

## Fix 3: WSL or systems without systemd

On WSL distributions without systemd, or when starting sshd from a script, the directory is gone after every restart. `sudo service ssh start` creates it for you on Debian/Ubuntu, because the init script `/etc/init.d/ssh` makes the directory first. Or enable systemd in WSL (`/etc/wsl.conf`):

```ini
[boot]
systemd=true
```

then `wsl --shutdown` from Windows and start again, and use `sudo systemctl enable --now ssh`. If you launch `/usr/sbin/sshd` from your own script, create the directory there first.

## Fix 4: make it permanent with tmpfiles.d

On a systemd host where something else launches sshd, let systemd recreate the directory at boot:

```bash
echo 'd /run/sshd 0755 root root -' | sudo tee /etc/tmpfiles.d/sshd.conf
sudo systemd-tmpfiles --create /etc/tmpfiles.d/sshd.conf
```

## Check how sshd is being started

```bash
systemctl status ssh      # Debian/Ubuntu unit name is "ssh"
journalctl -u ssh -b      # logs for this boot
```

If the unit is active and working, the error probably came from running `sshd` by hand. Ubuntu 22.10 and later use socket activation (`ssh.socket`) by default, so `ssh.service` may not have started yet, and until it has, `sudo sshd -t` fails because `/run/sshd` doesn't exist. Use `sudo systemctl restart ssh` instead of invoking the binary directly. Need to check permissions on the directory? The [chmod calculator](/tools/chmod-calculator/) explains `0755`.
