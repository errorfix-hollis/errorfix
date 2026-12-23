---
error: "error: cannot open .git/FETCH_HEAD: Permission denied"
error_full: |
  error: cannot open .git/FETCH_HEAD: Permission denied
cat: git
description: "Files inside .git are owned by another user, usually root after an earlier `sudo git pull`. Give the files back to your user and stop running git with sudo."
tldr: "Check ownership with `ls -l .git/FETCH_HEAD` and `find .git ! -user \"$(id -un)\" | head`. Fix it with `sudo chown -R \"$(id -un)\": .git` (or the whole repo) run from the repo root, then run `git pull` without sudo."
keywords: git error cannot open .git/fetch_head permission denied sudo git pull root owned chown git fetch shared repository insufficient permission
related: [git-insufficient-permission-for-adding-an-object-to-repository-database, git-dubious-ownership, git-index-lock-file-exists]
---
## What it means

`git fetch` (and `git pull`, which runs fetch first) writes the fetched refs to `.git/FETCH_HEAD`. Your user can't write that file, so Git stops.

The usual story: someone ran `sudo git pull` or `sudo git fetch` once. Git ran as root, created or rewrote `.git/FETCH_HEAD` (and often objects and refs), and those files are now owned by root.

Confirm:

```bash
ls -l .git/FETCH_HEAD
find .git ! -user "$(id -un)" | head
```

## Fix 1: give the repository back to your user

From the repo root:

```bash
sudo chown -R "$(id -un)": .git
```

If the working tree files were also touched by root (a sudo checkout or build), fix the whole repo:

```bash
sudo chown -R "$(id -un)": .
```

Then fetch normally:

```bash
git pull
```

Don't use `sudo git ...` again in this repo. If you need root for a deploy step after pulling, run only that step with sudo.

## Fix 2: the repo belongs to a service account

On servers the checkout is often owned by a deploy user like `www-data` or `deploy`. Run Git as that user instead of chowning to yourself:

```bash
sudo -u www-data git -C /var/www/app pull
```

If you also get `detected dubious ownership in repository`, that's Git's ownership safety check, which also expects you to run as the owner.

## Fix 3: shared repository for a group

When several users must pull into the same checkout, put them in one group and make the repo group-writable:

```bash
sudo chgrp -R devs /srv/app
sudo chmod -R g+rwX /srv/app
sudo find /srv/app -type d -exec chmod g+s {} +
git -C /srv/app config core.sharedRepository group
```

`core.sharedRepository group` makes Git create new files group-writable, so the problem doesn't come back.

## Fix 4: it's not ownership

If ownership looks right:

- **Read-only file system or mount:** `touch .git/test` fails too. Remount or work on a writable copy.
- **Windows / WSL:** another program (an IDE, antivirus, a running git GUI) may hold the file locked, or the repo is on a Windows drive under `/mnt/c` with mismatched permissions. Close other Git tools and retry; prefer keeping WSL repos in the Linux filesystem.
- **Immutable flag:** `lsattr .git/FETCH_HEAD` shows `i`. Remove it with `sudo chattr -i .git/FETCH_HEAD`.

Deleting `.git/FETCH_HEAD` is harmless (Git recreates it on the next fetch), but on its own it won't help if the `.git` directory itself isn't writable by you.
