---
error: "sshd: no hostkeys available -- exiting."
error_full: |
  sshd: no hostkeys available -- exiting.
  sshd.service: Main process exited, code=exited, status=1/FAILURE
  Could not load host key: /etc/ssh/ssh_host_rsa_key
  Could not load host key: /etc/ssh/ssh_host_ecdsa_key
  Could not load host key: /etc/ssh/ssh_host_ed25519_key
cat: ssh
description: "The SSH server could not load any of its host keys, so it refuses to start. The key files under /etc/ssh were never generated (common in Docker images and cloned VMs), were deleted, or have permissions sshd won't accept."
tldr: "Generate the missing default host keys with `sudo ssh-keygen -A`, make the private keys readable by root only (`sudo chmod 600 /etc/ssh/ssh_host_*_key`), test the config with `sudo sshd -t`, then `sudo systemctl restart ssh` (or `sshd`). In a Dockerfile, run `ssh-keygen -A` at build or container start."
keywords: sshd no hostkeys available exiting could not load host key ssh_host_rsa_key ssh_host_ed25519_key ssh-keygen -A docker openssh-server permissions too open systemctl ssh failed
related: [ssh-connect-to-host-port-22-connection-refused, ssh-unprotected-private-key-file, ssh-kex-exchange-identification-connection-closed]
---
## What it means

Every SSH server has host keys that identify it to clients (that's what the "authenticity of host can't be established" fingerprint is). `sshd` reads the files listed by `HostKey` in `/etc/ssh/sshd_config` (or the defaults: RSA, ECDSA and Ed25519 under `/etc/ssh/`). If **none** of them can be loaded, it exits with this message, and clients see `Connection refused`.

See the details:

```bash
ls -l /etc/ssh/ssh_host_*
sudo sshd -t
sudo journalctl -u ssh -u sshd -n 30
```

The service is called `ssh` on Debian/Ubuntu and `sshd` on RHEL, Fedora and Arch.

## Cause 1: the keys were never generated

Package installs normally create them, but they are missing in:

- Docker images that install `openssh-server` (some images remove keys so containers don't share them).
- VM templates and cloud images where keys were deleted to be regenerated on first boot, and the first-boot step didn't run.
- Systems where someone deleted `/etc/ssh/ssh_host_*` to "reset" keys.

Fix: generate all missing default key types:

```bash
sudo ssh-keygen -A
sudo systemctl restart ssh      # or: sudo systemctl restart sshd
```

`ssh-keygen -A` only creates keys that don't exist yet; it won't overwrite existing ones.

## Cause 2: wrong permissions or ownership

`sshd` refuses private host keys that other users can read. The log then shows something like:

```
Permissions 0644 for '/etc/ssh/ssh_host_ed25519_key' are too open.
```

Fix:

```bash
sudo chown root:root /etc/ssh/ssh_host_*
sudo chmod 600 /etc/ssh/ssh_host_*_key
sudo chmod 644 /etc/ssh/ssh_host_*_key.pub
```

This happens after copying keys between machines or restoring from a backup that didn't preserve modes.

## Cause 3: `HostKey` points to files that don't exist

A custom `sshd_config` can name non-default paths:

```bash
grep -rn HostKey /etc/ssh/sshd_config /etc/ssh/sshd_config.d/ 2>/dev/null
sudo sshd -t      # names each key file it can't load
```

(`sshd -T`, which normally prints the effective config, exits with the same error while no key can be loaded.) Either create the key at that path:

```bash
sudo mkdir -p /etc/ssh/custom
sudo ssh-keygen -t ed25519 -f /etc/ssh/custom/ssh_host_ed25519_key -N ""
```

or remove/correct the `HostKey` line.

## In Docker

A minimal Dockerfile for an SSH container:

```dockerfile
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y openssh-server \
 && mkdir -p /run/sshd \
 && ssh-keygen -A
EXPOSE 22
CMD ["/usr/sbin/sshd", "-D", "-e"]
```

Generating keys at build time means every container from that image shares the same host key. To get unique keys per container, run `ssh-keygen -A` in an entrypoint script before starting `sshd`. The `mkdir -p /run/sshd` avoids the related error `Missing privilege separation directory: /run/sshd`.

## After the fix

If you generated new keys, clients that connected before will see [REMOTE HOST IDENTIFICATION HAS CHANGED](/ssh/ssh-remote-host-identification-has-changed/). That is expected here; remove the old entry with `ssh-keygen -R hostname`.
