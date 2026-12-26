---
error: "useradd: user 'name' already exists"
error_full: |
  useradd: user 'deploy' already exists
cat: linux
description: "useradd refuses to create an account whose name is already in /etc/passwd. Check the existing user, then modify it with usermod, remove it with userdel, or make your script skip creation when it exists."
tldr: "Check it: `id deploy` or `getent passwd deploy`. Change the existing account with `sudo usermod` (e.g. `sudo usermod -aG docker deploy`) instead of recreating it. Recreate only if you mean it: `sudo userdel -r deploy && sudo useradd -m deploy`. In scripts/Dockerfiles: `id -u deploy >/dev/null 2>&1 || useradd -m deploy`."
keywords: useradd user already exists adduser usermod userdel getent passwd id idempotent script dockerfile uid 1000 is not unique group exists if you want to add this user to that group use -g ubuntu user
related: [linux-chown-invalid-user, linux-user-is-not-in-the-sudoers-file, linux-systemd-status-217-user]
---
## What it means

`useradd` adds a line to `/etc/passwd` (and `/etc/shadow`, `/etc/group`). If an account with that name is already there, it stops without changing anything. On Debian/Ubuntu, `adduser` reports the same situation as `The user 'deploy' already exists.`

Inspect the existing account:

```bash
id deploy
getent passwd deploy        # name:x:UID:GID:comment:home:shell
getent group deploy
```

`getent` also finds users from LDAP/SSSD, which aren't in `/etc/passwd`.

## Fix 1: modify the existing user instead

Usually you wanted to change something about the account, not create it:

```bash
sudo usermod -aG docker deploy          # add to a supplementary group (-a = append)
sudo usermod -s /bin/bash deploy        # change login shell
sudo usermod -d /srv/deploy -m deploy   # move home directory
sudo passwd deploy                      # set a password
```

Without `-a`, `usermod -G` replaces the user's supplementary groups. Group changes apply at the user's next login.

## Fix 2: delete and recreate

Only if you really want a clean account:

```bash
sudo userdel -r deploy      # -r also removes home and mail spool
sudo useradd -m -s /bin/bash deploy
```

`userdel` refuses if the user has running processes; stop them first (`sudo pkill -u deploy`). Files owned by the old UID outside the home directory stay behind; find them with `sudo find / -xdev -uid <old-uid>`.

## Fix 3: make scripts idempotent

Provisioning scripts fail on their second run if they create users blindly:

```bash
if ! id -u deploy >/dev/null 2>&1; then
    sudo useradd -m -s /bin/bash deploy
fi
```

In Ansible, the `user` module is already idempotent; use it instead of `command: useradd`.

## Cause 4: Dockerfile on a base image that already has the user (or UID)

Some base images ship a non-root user. For example, recent `ubuntu` images include a user `ubuntu` with UID 1000, and the official `node` images include `node` (UID 1000). Creating a user with the same name or UID fails:

```
useradd: UID 1000 is not unique
```

Options:

```dockerfile
# Reuse the existing user
USER node

# Or create yours only if missing, with a free UID
RUN id -u app >/dev/null 2>&1 || useradd -m -u 1001 app
```

If you need UID 1000 (to match host file ownership), remove or rename the existing user first:

```dockerfile
RUN userdel -r ubuntu && useradd -m -u 1000 app
```

## Related: a group with that name exists

```
useradd: group deploy exists - if you want to add this user to that group, use -g.
```

By default `useradd` tries to create a group with the same name as the user. If that group already exists (left over from an earlier user), tell useradd to use it:

```bash
sudo useradd -m -g deploy deploy
```

or delete the stale group first with `sudo groupdel deploy`.
