---
error: "groupadd: group 'docker' already exists"
error_full: |
  groupadd: group 'docker' already exists
cat: linux
description: "The group you're creating is already in /etc/group (often created by a package install such as Docker). It's harmless: here's how to check the group and just add your user to it, plus how to make scripts idempotent."
tldr: "The group exists, so you don't need to create it. Add your user: `sudo usermod -aG docker $USER`, then log out and back in (or run `newgrp docker`). Check with `getent group docker` and `id`. In scripts use `sudo groupadd -f docker` (no error if it exists) or `getent group docker || sudo groupadd docker`."
keywords: groupadd group already exists docker usermod -aG newgrp getent group id log out gpasswd idempotent script -f force exit code 9
related: [docker-permission-denied-docker-sock, linux-useradd-user-already-exists, linux-user-is-not-in-the-sudoers-file]
---
## What it means

`groupadd` refused because a group with that name is already listed in `/etc/group` (or your directory service). It exits with status 9 and changes nothing. Nothing is broken.

This shows up most often while following the Docker post-install steps: the Docker packages already create a `docker` group, so `sudo groupadd docker` reports it exists. You can skip that step and go on to the next one.

## Check the group

```bash
getent group docker
# docker:x:999:alice      <- name:password:GID:members
```

The last field lists users whose *supplementary* group it is. Your current memberships:

```bash
id            # groups of the current session
id alice      # groups configured for a user (as read from the system now)
```

## Fix 1: add your user to the existing group

```bash
sudo usermod -aG docker "$USER"
```

`-a` (append) matters: `usermod -G docker` without `-a` replaces all supplementary groups, which can remove you from `sudo`/`wheel`. Alternatively `sudo gpasswd -a "$USER" docker`.

## Fix 2: make the change take effect

Group membership is read at login. Existing shells keep the old list, so `id` still won't show the group. Either:

```bash
newgrp docker      # starts a new shell with the group active (this terminal only)
```

or log out of the desktop session completely and back in. SSH sessions need a new connection. On some desktops a full reboot is the simplest way. Then:

```bash
id | grep docker
docker run hello-world
```

## Fix 3: idempotent scripts

In provisioning scripts, don't fail when the group exists:

```bash
sudo groupadd -f docker
```

With `-f`, groupadd exits successfully if the group already exists. Or check first:

```bash
getent group docker >/dev/null || sudo groupadd docker
```

In a Dockerfile, the same pattern works for build-time users:

```dockerfile
RUN getent group app || groupadd -g 1000 app
```

If a base image already has a group with GID 1000 under another name, `groupadd -g 1000 app` fails with `GID '1000' already exists` instead. Reuse that group, or pick another GID.

## You wanted a specific GID

If the existing group has the wrong GID (for example to match a host volume), change it rather than recreating it:

```bash
sudo groupmod -g 1001 docker
```

Files owned by the old GID keep that number, so fix them afterwards, e.g. `sudo find / -xdev -gid 999 -exec chgrp -h docker {} +`. Restart services that use the group.

## Group exists but user creation fails

`useradd alice` can fail with `group alice exists - if you want to add this user to that group, use -g` when a group with the user's name already exists. Use `sudo useradd -g alice alice`, or see [useradd: user already exists](/linux/linux-useradd-user-already-exists/).
