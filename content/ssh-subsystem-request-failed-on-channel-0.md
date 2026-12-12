---
error: "subsystem request failed on channel 0"
error_full: |
  subsystem request failed on channel 0
  scp: Connection closed
cat: ssh
description: "The SSH client asked the server for the sftp subsystem and the server refused. Since OpenSSH 9.0, scp uses SFTP by default, so scp breaks on servers without SFTP enabled."
tldr: "For scp, fall back to the old protocol with `scp -O file user@host:/path`. To fix the server, enable SFTP in /etc/ssh/sshd_config with `Subsystem sftp internal-sftp` (or the sftp-server path for your distro), then check with `sudo sshd -t` and `sudo systemctl restart ssh` (or `sshd`)."
keywords: ssh subsystem request failed on channel 0 scp connection closed sftp scp -O legacy protocol openssh 9 sshd_config Subsystem sftp internal-sftp sftp-server
related: [ssh-connection-closed-by-remote-host, ssh-permission-denied-publickey, ssh-bad-configuration-option]
---
## What it means

SSH carries several "subsystems" over one connection. `sftp`, and in OpenSSH 9.0 and later also `scp`, open a channel and request the `sftp` subsystem. If the server has no `Subsystem sftp` line, or the configured binary is missing, it rejects the request and the client prints `subsystem request failed on channel 0`.

Plain `ssh user@host` still works in this case, because an interactive shell doesn't use a subsystem. That's the giveaway.

## Cause 1: new scp client, server without SFTP

Since OpenSSH 9.0 the `scp` command uses the SFTP protocol under the hood. Older servers, embedded devices, routers, some NAS boxes and minimal containers often run only the legacy scp protocol.

Fix 1: use the legacy protocol for this transfer:

```bash
scp -O backup.tar.gz admin@192.168.1.1:/tmp/
scp -O -r admin@nas:/volume1/photos ./photos
```

To make it permanent for one host, use a shell alias or wrapper; `-O` is a command-line option, not an `ssh_config` setting.

## Cause 2: Subsystem line missing or commented out in sshd_config

Check on the server:

```bash
grep -ri '^ *subsystem' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/ 2>/dev/null
```

Fix 2: add one of these to `/etc/ssh/sshd_config`:

```text
# built into sshd, no external binary needed
Subsystem sftp internal-sftp

# or the external server (path differs per distro)
# Debian/Ubuntu: Subsystem sftp /usr/lib/openssh/sftp-server
# RHEL/Fedora:   Subsystem sftp /usr/libexec/openssh/sftp-server
```

Then validate and reload:

```bash
sudo sshd -t                     # prints nothing if the config is valid
sudo systemctl restart ssh       # Debian/Ubuntu; "sshd" on RHEL/Fedora/Arch
```

Keep your current session open while you restart, in case the config is broken.

## Cause 3: the sftp-server path is wrong

If the line exists but points to a file that isn't there (common after copying a config from another distro), the request fails the same way. Verify:

```bash
ls -l /usr/lib/openssh/sftp-server /usr/libexec/openssh/sftp-server 2>&1
```

Switching to `internal-sftp` avoids the path problem entirely.

## Cause 4: ForceCommand, chroot or a restricted shell

A `Match` block with `ForceCommand` (for example a git-only or rsync-only user), or a login shell that prints text on startup, can break subsystem requests. Look at the server log while reproducing:

```bash
sudo journalctl -u ssh -f          # or -u sshd
```

For chrooted SFTP users, use `ForceCommand internal-sftp` inside the `Match` block, since an external `sftp-server` binary isn't available inside the chroot.

## Debugging from the client

```bash
sftp -v user@host        # shows "Sending subsystem: sftp" and the refusal
scp -v file user@host:   # same for scp
```

If `sftp` fails but `scp -O` works, the server simply has no SFTP; fix the server or keep using `-O`.
