---
error: "Permission denied (publickey)"
error_full: |
  user@203.0.113.10: Permission denied (publickey).
cat: ssh
description: The server only accepts key authentication and rejected every key you offered. Check the key, the username, file permissions and authorized_keys.
tldr: "Connect with the right key and user: `ssh -i ~/.ssh/mykey user@host`. Debug with `ssh -v`. On the server, the public key must be in `~/.ssh/authorized_keys` with permissions 700 on `~/.ssh` and 600 on the file."
keywords: ssh permission denied publickey server ec2 authorized_keys pem key ubuntu user root login
related: [git-permission-denied-publickey, ssh-unprotected-private-key-file]
---
## What it means

The SSH server has password login disabled, and your client either sent no key or none that matches an entry in the target user's `~/.ssh/authorized_keys`.

## Step 1: see what's happening

```bash
ssh -v user@host
```

Look for `Offering public key:` lines (which keys were tried) and `Authentications that can continue: publickey`.

## Step 2: client-side checks

**Use the right username.** Cloud images use a default user, not root:

| Image | User |
|---|---|
| Ubuntu | `ubuntu` |
| Amazon Linux, RHEL | `ec2-user` |
| Debian | `admin` (AWS) or `debian` |
| Fedora / CentOS | `fedora` / `centos` |

**Use the right key:**

```bash
ssh -i ~/.ssh/mykey.pem ubuntu@host
```

**Fix key file permissions** (SSH ignores keys that others can read):

```bash
chmod 600 ~/.ssh/mykey.pem
```

**Too many keys in your agent.** The server may disconnect after a few failed keys. Force one key: `ssh -o IdentitiesOnly=yes -i ~/.ssh/mykey user@host`.

## Step 3: server-side checks (if you have console access)

Run these as the user you want to log in as:

```bash
sudo chown -R "$(id -un):$(id -gn)" ~/.ssh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

The home directory must not be writable by others either (`chmod go-w ~`).

Make sure the **public** key (the `.pub` line, starting with `ssh-ed25519` or `ssh-rsa`) is on a single line in `authorized_keys`. If you can still log in some other way (a password or another key), the easiest way to install it is from the client:

```bash
ssh-copy-id -i ~/.ssh/mykey.pub user@host
```

Otherwise `ssh-copy-id` fails with the same `Permission denied`, and you have to paste the line through the server's console.

The server log often says why a key was refused (for more detail, set `LogLevel VERBOSE` in `sshd_config` and restart SSH):

```bash
sudo journalctl -u ssh -n 50      # Debian/Ubuntu; "-u sshd" on Fedora/RHEL
```

## Old RSA keys

OpenSSH 8.8+ disables `ssh-rsa` signatures with SHA-1. RSA keys still work with servers that support the newer SHA-2 signatures, but fail with very old servers. Best fix: update the server, or use an Ed25519 key (`ssh-keygen -t ed25519`) if it supports them. Temporary workaround for an old server: `ssh -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa user@host`.
