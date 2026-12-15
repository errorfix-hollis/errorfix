---
error: "dmesg: read kernel buffer failed: Operation not permitted"
error_full: |
  $ dmesg
  dmesg: read kernel buffer failed: Operation not permitted
cat: linux
description: "The kernel restricts reading its log buffer to privileged users (`kernel.dmesg_restrict = 1`), which many distributions enable by default. Your user, or your container, lacks the permission."
tldr: "Run it with root: `sudo dmesg` (or `sudo dmesg -T` for readable timestamps). Alternatively read the kernel log from the journal: `journalctl -k`. To allow all users, set `kernel.dmesg_restrict=0` with `sudo sysctl -w kernel.dmesg_restrict=0` (persist in /etc/sysctl.d/)."
keywords: linux dmesg read kernel buffer failed operation not permitted dmesg_restrict sysctl sudo dmesg journalctl -k cap_syslog docker container ubuntu debian
related: [linux-user-is-not-in-the-sudoers-file, linux-out-of-memory-killed-process, linux-chmod-changing-permissions-operation-not-permitted]
---
## What it means

The kernel ring buffer can contain addresses and hardware details that help attackers, so the sysctl `kernel.dmesg_restrict` limits reading it. When it is `1`, only processes with the `CAP_SYSLOG` capability (normally root) may read it, and `dmesg` as a normal user fails with `EPERM`.

Check the current setting:

```bash
sysctl kernel.dmesg_restrict
# kernel.dmesg_restrict = 1
```

## Fix 1: use sudo

The intended way:

```bash
sudo dmesg
sudo dmesg -T          # human-readable timestamps
sudo dmesg -w          # follow new messages
sudo dmesg --level=err,warn
```

If you are not allowed to use sudo, see [user is not in the sudoers file](/linux/linux-user-is-not-in-the-sudoers-file/).

## Fix 2: read the kernel log from journald

On systemd systems the kernel messages are also in the journal:

```bash
journalctl -k            # kernel messages since this boot
journalctl -k -b -1      # previous boot
journalctl -k -p err     # errors only
```

Regular users can read the system journal if they are in the `adm` or `systemd-journal` group (depending on the distribution):

```bash
sudo usermod -aG adm "$USER"     # or systemd-journal; log out and back in
```

This is a good option on shared machines because it doesn't loosen the kernel setting. The journal also keeps messages from previous boots, which `dmesg` doesn't.

## Fix 3: allow unprivileged dmesg (your own machine only)

```bash
sudo sysctl -w kernel.dmesg_restrict=0
```

To keep it after reboot:

```bash
echo "kernel.dmesg_restrict = 0" | sudo tee /etc/sysctl.d/99-dmesg.conf
sudo sysctl --system
```

Only do this on single-user/dev machines; the restriction exists for a reason on servers.

## Inside a Docker container

A container shares the host kernel. Docker's default capability set does not include `CAP_SYSLOG`, so `dmesg` fails even as root inside the container when the host has `dmesg_restrict=1`. Options:

- Run `dmesg` (or `journalctl -k`) on the **host** instead; that is usually what you want anyway, e.g. to see why a container was OOM-killed.
- For debugging only, add the capability: `docker run --cap-add SYSLOG ...`.

Avoid `--privileged` just to read logs.

## Looking for something specific?

The most common reason people run `dmesg` is to find out why a process died. Search for the OOM killer and segfaults:

```bash
sudo dmesg -T | grep -iE "killed process|out of memory|segfault"
```

See [Out of memory: Killed process](/linux/linux-out-of-memory-killed-process/) for what to do next.
