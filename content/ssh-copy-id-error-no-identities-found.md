---
error: "/usr/bin/ssh-copy-id: ERROR: No identities found"
error_full: |
  /usr/bin/ssh-copy-id: ERROR: No identities found
cat: ssh
description: "ssh-copy-id couldn't find a public key to copy. You haven't generated a key pair yet, your key has a non-default name, or you ran it as a different user (e.g. with sudo) whose ~/.ssh is empty."
tldr: "Create a key if you have none: `ssh-keygen -t ed25519`, then `ssh-copy-id user@host`. If the key has a custom name, point at it: `ssh-copy-id -i ~/.ssh/mykey.pub user@host`. Don't run ssh-copy-id with sudo (it looks in /root/.ssh)."
keywords: ssh-copy-id error no identities found ssh-keygen ed25519 rsa id_ed25519.pub -i identity file public key authorized_keys sudo root windows powershell
related: [ssh-permission-denied-publickey, ssh-authentication-refused-bad-ownership-or-modes, ssh-agent-refused-operation]
---
## What it means

`ssh-copy-id` appends a public key to `~/.ssh/authorized_keys` on the remote host. To find the key, it first asks your ssh-agent (`ssh-add -L`) for loaded keys and otherwise looks for the default public key files in your `~/.ssh` (like `id_ed25519.pub`, `id_rsa.pub`). If neither gives it anything, it stops with *No identities found* before connecting.

Check what you have:

```bash
ls -l ~/.ssh/
ssh-add -L
```

## Cause 1: you have no key yet

### Fix 1: generate one

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Accept the default path (`~/.ssh/id_ed25519`) and optionally set a passphrase. Then:

```bash
ssh-copy-id user@server
ssh user@server          # should log in without the account password
```

Use `-t rsa -b 4096` only if the server is too old to support Ed25519.

## Cause 2: the key has a custom name or location

Keys like `~/.ssh/work_key` or `~/.ssh/aws.pem` aren't picked up automatically.

### Fix 2: pass it with -i

```bash
ssh-copy-id -i ~/.ssh/work_key.pub user@server
```

If you only have the private key (common with `.pem` files from cloud providers), derive the public key first:

```bash
ssh-keygen -y -f ~/.ssh/aws.pem > ~/.ssh/aws.pub
ssh-copy-id -i ~/.ssh/aws.pub user@server
```

For later logins with a non-default key, add it to `~/.ssh/config`:

```
Host server
    HostName server.example.com
    User user
    IdentityFile ~/.ssh/work_key
```

## Cause 3: running with sudo or as another user

`sudo ssh-copy-id user@server` runs as root and looks in `/root/.ssh/`, where you probably have no key. Run it as the user whose key you want to install, without sudo. The remote side doesn't need sudo either: the key goes into the home directory of the *remote* user you log in as.

The same applies to scripts run by cron or CI: they use the home directory of whatever user they run as.

## Cause 4: Windows has no ssh-copy-id

Windows' built-in OpenSSH client doesn't include `ssh-copy-id`. In PowerShell, do the same thing manually:

```powershell
ssh-keygen -t ed25519
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh user@server "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

(This assumes the server is Linux/macOS. For a Windows OpenSSH server, admin accounts use `C:\ProgramData\ssh\administrators_authorized_keys` instead.)

## After copying: still asked for a password?

If ssh-copy-id succeeded but login still prompts for a password, the server is ignoring the key. Common reasons: wrong permissions on the remote `~/.ssh` (must be `700`) or `authorized_keys` (`600`), home directory writable by others, or `PubkeyAuthentication no` in `sshd_config`. Debug with:

```bash
ssh -v user@server
```

and look for `Offering public key` / `Server accepts key` lines.
