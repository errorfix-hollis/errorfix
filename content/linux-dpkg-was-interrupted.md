---
error: "E: dpkg was interrupted, you must manually run 'sudo dpkg --configure -a' to correct the problem."
error_full: |
  E: dpkg was interrupted, you must manually run 'sudo dpkg --configure -a' to correct the problem.
cat: linux
description: "A previous package install or upgrade stopped half-way (closed terminal, reboot, power loss, full disk, crashed script), leaving packages unpacked but not configured. apt refuses to do anything until dpkg finishes that work."
tldr: "Run exactly what it says: `sudo dpkg --configure -a`, then `sudo apt-get install -f` and `sudo apt-get update && sudo apt-get upgrade`. If dpkg complains about a lock, find and wait for the other apt process. If a specific package's script keeps failing, read its error and fix or reinstall that package."
keywords: linux ubuntu debian e dpkg was interrupted you must manually run sudo dpkg --configure -a apt install interrupted upgrade broken packages apt-get install -f
related: [linux-could-not-get-lock-dpkg, linux-dpkg-returned-an-error-code-1, linux-no-space-left-on-device]
---
## What it means

Installing a Debian package happens in two steps: **unpack** (files copied into place) and **configure** (post-install scripts run, services set up). dpkg records progress under `/var/lib/dpkg/`. If it's killed between the two, some packages are left "unpacked" or "half-configured" and the journal in `/var/lib/dpkg/updates/` is non-empty. apt sees this and stops with the message above.

Typical triggers: closing the terminal or SSH session mid-upgrade, rebooting while unattended-upgrades was running, Ctrl+C during `apt upgrade`, the disk filling up, or a Docker build step being cancelled.

## Fix 1: let dpkg finish

```bash
sudo dpkg --configure -a
sudo apt-get install -f          # fix broken dependencies
sudo apt-get update
sudo apt-get upgrade
```

`--configure -a` configures every unpacked-but-unconfigured package. It may ask the same config questions the original upgrade would have (e.g. whether to keep a modified config file). Answer them; the default keeps your current version.

Run it over a stable session. On a remote server, use `tmux` or `screen` so a dropped connection doesn't interrupt it again.

## Fix 2: "Could not get lock /var/lib/dpkg/lock-frontend"

Another apt/dpkg process is running (often unattended-upgrades right after boot):

```bash
ps aux | grep -E 'apt|dpkg' | grep -v grep
```

Wait for it to finish, then rerun Fix 1. Don't delete lock files while a process holds them. See [Could not get lock](/linux/linux-could-not-get-lock-dpkg/) for details.

## Fix 3: a package's script fails during configure

If `dpkg --configure -a` ends with something like:

```
dpkg: error processing package foo (--configure):
 installed foo package post-installation script subprocess returned error exit status 1
Errors were encountered while processing:
 foo
```

then dpkg is no longer "interrupted"; one package's script is failing. Read the lines above the error for the reason (a service that won't start, a missing file, bad config). Then:

```bash
sudo apt-get install --reinstall foo
# or, if you don't need it:
sudo apt-get remove --purge foo
sudo dpkg --configure -a
```

For services, `journalctl -xe` or `systemctl status <service>` usually shows why the post-install restart failed.

## Fix 4: disk full

An upgrade that ran out of space leaves dpkg in exactly this state. Check:

```bash
df -h / /boot /var
```

A full `/boot` from old kernels is common. Free space (e.g. `sudo apt-get clean`, remove old kernels carefully, clear logs), then rerun Fix 1.

## Last resort: stuck journal files

If `dpkg --configure -a` itself errors on a corrupt entry in `/var/lib/dpkg/updates/`, some guides suggest moving those files aside. Only do this after the steps above fail, and make a backup first:

```bash
sudo mkdir -p /root/dpkg-updates-backup
sudo mv /var/lib/dpkg/updates/* /root/dpkg-updates-backup/
sudo dpkg --configure -a
sudo apt-get install -f
```

Then reinstall any package that looks incomplete.
