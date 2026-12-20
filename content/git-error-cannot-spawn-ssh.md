---
error: "error: cannot spawn ssh: No such file or directory"
error_full: |
  error: cannot spawn ssh: No such file or directory
  fatal: unable to fork
cat: git
description: "Git tried to start the SSH client for a `git@...` remote and couldn't find the program. Either no SSH client is installed (common in minimal Docker images), or `GIT_SSH`/`core.sshCommand` points to a path that doesn't exist."
tldr: "Install an SSH client (`apt-get install -y openssh-client` / `apk add openssh-client`), or fix the configured path: check `git config --show-origin --get core.sshCommand` and `echo $GIT_SSH`, then unset or correct them, e.g. `git config --global core.sshCommand \"C:/Windows/System32/OpenSSH/ssh.exe\"`."
keywords: git error cannot spawn ssh no such file or directory fatal unable to fork GIT_SSH core.sshCommand openssh-client docker alpine windows plink
related: [git-could-not-read-from-remote-repository, git-permission-denied-publickey, git-remote-end-hung-up-unexpectedly]
---
## What it means

For SSH remotes (`git@github.com:user/repo.git` or `ssh://...`), Git runs an external program to make the connection. It uses, in order: the `GIT_SSH_COMMAND` environment variable, `core.sshCommand` from git config, the `GIT_SSH` environment variable, and finally plain `ssh` from your `PATH`. "cannot spawn" means the chosen program couldn't be executed. The text after `spawn` shows which one it tried.

Find out what's configured:

```bash
git config --show-origin --get core.sshCommand
echo "$GIT_SSH" "$GIT_SSH_COMMAND"
which ssh          # Windows cmd: where ssh
```

## Cause 1: no SSH client installed

Slim Docker images and CI runners often have `git` but not `ssh`.

```bash
# Debian/Ubuntu
apt-get update && apt-get install -y openssh-client
# Alpine
apk add --no-cache openssh-client
# Fedora/RHEL
dnf install -y openssh-clients
```

In a Dockerfile, install it in the same stage that runs `git clone`.

If you don't need SSH, use the HTTPS URL instead:

```bash
git remote set-url origin https://github.com/user/repo.git
```

## Cause 2: `core.sshCommand` or `GIT_SSH` points to a missing file (Windows)

This is common after uninstalling PuTTY, moving Git, or copying a `.gitconfig` from another machine:

```
error: cannot spawn C:\Program Files\PuTTY\plink.exe: No such file or directory
```

Remove the setting to go back to Git's bundled ssh:

```bash
git config --global --unset core.sshCommand
```

and remove a stale `GIT_SSH` variable (System Properties -> Environment Variables, or for the current PowerShell session `Remove-Item Env:GIT_SSH`).

To use Windows' built-in OpenSSH (so Git shares keys with `ssh-agent` service), point to it with forward slashes:

```bash
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

Backslashes in `.gitconfig` must be doubled, which is why forward slashes are simpler. If the path contains spaces, quote it inside the value.

## Cause 3: PATH is missing ssh in a non-interactive context

IDEs, services and cron jobs may run Git with a reduced `PATH` where `ssh` isn't found even though it works in your terminal. Set an absolute path:

```bash
git config --global core.sshCommand /usr/bin/ssh
```

or set `GIT_SSH_COMMAND=/usr/bin/ssh` in the service's environment.

## Verify

```bash
GIT_SSH_COMMAND="ssh -v" git ls-remote git@github.com:user/repo.git
```

If ssh now starts but you get `Permission denied (publickey)`, the spawn problem is fixed and you have a key issue instead; see [Permission denied (publickey)](/git/git-permission-denied-publickey/).
