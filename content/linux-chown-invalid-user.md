---
error: "chown: invalid user: 'www-data'"
error_full: |
  $ sudo chown www-data:www-data /var/www/html
  chown: invalid user: 'www-data:www-data'
  $ chown app:app /data
  chown: invalid group: 'app:app'
cat: linux
description: "chown couldn't find the user (or group) name in this system's user database. The account doesn't exist here (different distro, minimal Docker image, typo), or the `user:group` syntax is wrong. Check with `getent` and create the account or use numeric IDs."
tldr: "Check the name exists: `getent passwd www-data` and `getent group www-data`. Create it if missing (`sudo useradd -r -s /usr/sbin/nologin app` / `addgroup -S app && adduser -S -G app app` on Alpine), use the distro's name (`nginx`/`apache` on RHEL, `www-data` on Debian), or use numeric IDs: `chown 1000:1000 path`."
keywords: chown invalid user invalid group www-data nginx apache docker alpine adduser useradd getent passwd numeric uid gid user:group syntax
related: [linux-chmod-changing-permissions-operation-not-permitted, linux-mkdir-cannot-create-directory-permission-denied, docker-exec-entrypoint-permission-denied]
---
## What it means

`chown NAME:GROUP file` looks up `NAME` and `GROUP` in the system's account database (`/etc/passwd`, `/etc/group`, LDAP, etc.). If a lookup fails:

- `invalid user: 'NAME:GROUP'` means the **user** part wasn't found.
- `invalid group: 'NAME:GROUP'` means the user exists but the **group** wasn't found.

Check:

```bash
getent passwd www-data
getent group www-data
id www-data
```

No output from `getent` means the account doesn't exist on this machine (or in this container).

## Cause 1: the user has a different name on this distro

Web server users differ between distributions:

| Distro | nginx | Apache |
|---|---|---|
| Debian / Ubuntu | `www-data` | `www-data` |
| RHEL / Fedora / Rocky | `nginx` | `apache` |
| Alpine | `nginx` (after installing nginx) | `apache` |

See which user your service actually runs as:

```bash
ps -o user= -C nginx
grep -E '^\s*user' /etc/nginx/nginx.conf
```

Use that name in `chown`.

## Cause 2: the account was never created

Create a system user and group:

```bash
# Debian/Ubuntu/RHEL
sudo groupadd --system app
sudo useradd --system --gid app --no-create-home --shell /usr/sbin/nologin app
sudo chown -R app:app /srv/app
```

## Cause 3: inside a Docker image

Minimal images (Alpine, `-slim`, distroless) have very few users, and a `RUN chown` placed before the user is created fails the build.

Alpine (BusyBox tools):

```dockerfile
RUN addgroup -S app && adduser -S -G app app
RUN chown -R app:app /app
USER app
```

Debian-based:

```dockerfile
RUN groupadd -r app && useradd -r -g app app
```

Better: set ownership while copying, which also avoids an extra layer:

```dockerfile
COPY --chown=app:app . /app
```

## Cause 4: syntax mistakes

```bash
chown app: app file      # space: "app:" is the owner, "app" is treated as a file
chown app.app file       # dot separator is obsolete; use a colon
chown "app:app " file    # trailing space inside quotes
```

Correct form: `chown user:group path`. `chown user: path` sets the group to the user's login group; `chown :group path` changes only the group.

## Fix: numeric IDs always work

`chown` accepts numeric UID/GID even if no account with that ID exists. This is the usual approach for volumes shared with containers:

```bash
sudo chown -R 1000:1000 ./data
```

Find the IDs a container runs as with `docker run --rm IMAGE id`.

## Cause 5: user exists but lookups fail

For LDAP/SSSD users, `getent passwd name` failing means the directory service is down or not configured on this host. Check `systemctl status sssd` and `/etc/nsswitch.conf` (the `passwd:` and `group:` lines).

Note: a different error, `Operation not permitted`, means the name was fine but you lack permission (not root, or the filesystem doesn't support ownership, like some FAT/NTFS or network mounts).
