---
error: "Authentication refused: bad ownership or modes for directory /home/user/.ssh"
error_full: |
  sshd[1234]: Authentication refused: bad ownership or modes for directory /home/deploy
  sshd[1234]: Authentication refused: bad ownership or modes for directory /home/deploy/.ssh
  sshd[1234]: Authentication refused: bad ownership or modes for file /home/deploy/.ssh/authorized_keys
cat: ssh
description: "sshd ignored the user's authorized_keys because the home directory, ~/.ssh or authorized_keys is writable by other users or owned by someone else. The client just sees `Permission denied (publickey)`; this line is only in the server's log."
tldr: "On the server, as root: `chown -R deploy:deploy /home/deploy/.ssh`, `chmod go-w /home/deploy`, `chmod 700 /home/deploy/.ssh`, `chmod 600 /home/deploy/.ssh/authorized_keys`. Then retry. Don't disable `StrictModes`."
keywords: ssh sshd authentication refused bad ownership or modes for directory file authorized_keys strictmodes chmod 700 .ssh chmod 600 authorized_keys home directory permissions permission denied publickey
related: [ssh-permission-denied-publickey, ssh-unprotected-private-key-file, ssh-bad-owner-or-permissions-on-ssh-config]
---
## What it means

With `StrictModes yes` (the default), sshd checks that nobody except the user (and root) can modify the files that decide who may log in. If another user could write to `~/.ssh/authorized_keys`, or to any directory above it, they could add their own key. So sshd refuses key authentication and logs which path failed the check.

From the client side it looks like a plain [Permission denied (publickey)](/ssh/ssh-permission-denied-publickey/). You only see the reason in the server log:

```bash
# Debian / Ubuntu
sudo journalctl -u ssh -n 50
sudo tail -n 50 /var/log/auth.log
# RHEL / Fedora
sudo journalctl -u sshd -n 50
sudo tail -n 50 /var/log/secure
```

The message names the exact path: `/home/deploy` (the home directory), `.ssh`, or `authorized_keys`.

## Fix: correct ownership and permissions

Run on the server as root or with sudo (replace `deploy`):

```bash
sudo chown deploy:deploy /home/deploy
sudo chmod go-w /home/deploy
sudo chown -R deploy:deploy /home/deploy/.ssh
sudo chmod 700 /home/deploy/.ssh
sudo chmod 600 /home/deploy/.ssh/authorized_keys
```

Check the result:

```bash
ls -ld /home/deploy /home/deploy/.ssh
ls -l /home/deploy/.ssh/authorized_keys
# drwxr-xr-x deploy deploy /home/deploy        (755 or 750/700 is fine)
# drwx------ deploy deploy /home/deploy/.ssh
# -rw------- deploy deploy authorized_keys
```

The key point is that the home directory must not be group- or world-writable (`775` or `777` fails). Unsure what an octal mode means? Use the [chmod calculator](/tools/chmod-calculator/).

## How it usually happens

- **Created as root.** `mkdir ~/.ssh` and `echo key >> ~/.ssh/authorized_keys` run via `sudo` for another user leaves them owned by root. Fix ownership with `chown` as above, or use `ssh-copy-id`, which sets permissions correctly.
- **`chmod -R 777` or `775` on the home directory**, often to fix a web server or shared folder problem. Put shared files elsewhere and set the home back to `755` or tighter.
- **Home on a shared/mounted filesystem** (NFS, some Windows-mounted drives) where permissions can't be set as expected.
- **Restored from a backup or copied** with `cp -r` / `rsync` without preserving owners.

## SELinux (RHEL, Fedora, CentOS)

If the permissions are right but keys still don't work, and the log doesn't show this message, check SELinux labels; a `.ssh` directory created in an unusual way can have the wrong context:

```bash
ls -Z ~/.ssh
sudo restorecon -Rv /home/deploy/.ssh
```

## Don't disable StrictModes

Setting `StrictModes no` in `sshd_config` makes the error go away, but it means any user who can write to that home directory can grant themselves SSH access as that account. Fix the permissions instead.

## Client-side permission errors

Problems with permissions on *your* machine produce different messages: [UNPROTECTED PRIVATE KEY FILE](/ssh/ssh-unprotected-private-key-file/) for the key, and [Bad owner or permissions on ~/.ssh/config](/ssh/ssh-bad-owner-or-permissions-on-ssh-config/) for the config file.
