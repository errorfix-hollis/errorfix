---
error: "su: Authentication failure"
error_full: |
  $ su -
  Password:
  su: Authentication failure
cat: linux
description: "`su` asks for the password of the *target* account (root by default), not yours. On Ubuntu and many cloud images root has no password at all, so every attempt fails; PAM rules or a missing setuid bit on `su` can also cause it."
tldr: "Use sudo instead: `sudo -i` (or `sudo su -`) for a root shell, `sudo -u otheruser -i` for another user. To use `su` itself, give root a password first with `sudo passwd root`. If even correct passwords fail, check `ls -l /bin/su` shows `-rwsr-xr-x` and look for `pam_wheel` in `/etc/pam.d/su`."
keywords: linux su authentication failure su - root password ubuntu root account locked sudo -i sudo passwd root pam_wheel setuid /bin/su su permission denied
related: [linux-user-is-not-in-the-sudoers-file, linux-sudo-a-terminal-is-required-to-read-the-password, linux-sudo-command-not-found]
---
## What it means

`su` ("switch user") starts a shell as another user after PAM authenticates you **as that user**. `su` and `su -` target root, so they want root's password. That's the key difference from `sudo`, which asks for *your own* password and checks the sudoers file.

"Authentication failure" just means PAM said no. Find out why below.

## Cause 1: root has no password (Ubuntu, cloud images)

Ubuntu and most cloud images ship with the root account locked: it has no usable password, so no input will ever work. Check:

```bash
sudo passwd -S root
# root L ...   -> L = locked
```

Use sudo, which is the intended way on these systems:

```bash
sudo -i            # root login shell
sudo su -          # same effect, via su (sudo authenticates you)
sudo -s            # root shell keeping your environment
```

If you really want `su` with a root password:

```bash
sudo passwd root       # set a password, which also unlocks it
```

Re-lock later with `sudo passwd -l root`.

## Cause 2: you typed your own password

On systems where root does have a password (common on Debian if you set one during install, or Fedora/RHEL), `su` needs root's password, not yours. If you don't know it but are in the `sudo`/`wheel` group, use `sudo -i`.

## Cause 3: switching to a service account

Accounts like `postgres`, `www-data` or `jenkins` normally have no password, so `su postgres` fails. Use sudo:

```bash
sudo -u postgres -i          # login shell as postgres
sudo -u postgres psql        # run one command
sudo su - postgres           # su variant
```

If you then see `This account is currently not available`, the account's shell is `/usr/sbin/nologin`; run a specific shell instead: `sudo -u www-data /bin/bash`.

## Cause 4: PAM restricts su to the wheel group

Some systems only allow members of `wheel` to use `su`. Look for an active (uncommented) `pam_wheel` line:

```bash
grep -n pam_wheel /etc/pam.d/su
# auth  required  pam_wheel.so use_uid
```

If it's active, add your user to the group (`sudo usermod -aG wheel youruser`, then log in again), or use sudo.

## Cause 5: su lost its setuid bit

`su` must run as root to check passwords, so the binary is setuid root. If someone ran `chmod` on it, or a container image stripped the bit, *every* password fails, even correct ones:

```bash
ls -l "$(command -v su)"
# expected: -rwsr-xr-x 1 root root ... /usr/bin/su
```

Restore it:

```bash
sudo chown root:root /usr/bin/su
sudo chmod 4755 /usr/bin/su
```

The [chmod calculator](/tools/chmod-calculator/) shows what `4755` means (the leading `4` is setuid). Inside Docker containers you're usually root already, so use `docker exec -u 0 -it <container> sh` instead of `su`.

## Check the logs

Failed attempts are logged with the reason:

```bash
sudo journalctl -t su --since today
sudo tail /var/log/auth.log        # Debian/Ubuntu
sudo tail /var/log/secure          # RHEL/Fedora
```
