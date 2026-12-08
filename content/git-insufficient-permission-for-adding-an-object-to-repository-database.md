---
error: "error: insufficient permission for adding an object to repository database .git/objects"
error_full: |
  error: insufficient permission for adding an object to repository database .git/objects
  error: Error building trees
  fatal: failed to write object
  fatal: unpack-objects failed
cat: git
description: "Git cannot write into `.git/objects` because some of those directories are owned by another user, almost always root after running `sudo git ...` or a root process (Docker, CI) in the repo."
tldr: "Give the repository back to your user: `sudo chown -R \"$(id -un)\":\"$(id -gn)\" .git` from the repo root. Then stop running git with sudo. For shared repositories, use a common group with `git config core.sharedRepository group` and group-writable permissions."
keywords: git insufficient permission for adding an object to repository database .git/objects failed to write object unpack-objects failed sudo chown root owner shared repository core.sharedRepository
related: [git-dubious-ownership, git-index-lock-file-exists, git-object-file-is-empty]
---
## What it means

Every commit, `add`, `fetch` or `pull` writes object files into subdirectories of `.git/objects/` (like `.git/objects/3f/`). If one of those subdirectories was created by a different user, your user can't write into it and Git stops with this error.

Find the files you don't own:

```bash
find .git ! -user "$(id -un)" | head
ls -l .git/objects | head
```

If you see `root` in the owner column, that's the cause.

## Cause 1: you ran a git command with sudo

A single `sudo git pull` or `sudo git commit` creates root-owned objects. Fix it from the top of the repository:

```bash
sudo chown -R "$(id -un)":"$(id -gn)" .git
```

To also fix files in the working tree that root may have created:

```bash
sudo chown -R "$(id -un)":"$(id -gn)" .
```

Then run git without sudo. If you needed sudo because the files are in a system directory (e.g. `/var/www`), own that directory or use a deploy user instead of root.

## Cause 2: a container or CI job wrote to the repo as root

Running `git` inside a Docker container with the repo bind-mounted (or a build step that does `git` operations as root) leaves root-owned objects on the host. Run the container as your user:

```bash
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD":/src -w /src alpine/git status
```

Then fix the existing files with the `chown` above.

## Cause 3: a shared repository used by several users

On a server where several accounts push to the same bare repository, each user creates directories with their own umask, so others can't write to them. Set it up as a group-shared repo:

```bash
cd /srv/git/project.git
sudo chgrp -R developers .
sudo chmod -R g+rwX .
sudo find . -type d -exec chmod g+s {} +
git config core.sharedRepository group
```

`g+s` on directories makes new files inherit the group; `core.sharedRepository group` makes Git create group-writable files. Add every user to the `developers` group (`sudo usermod -aG developers alice`, then log in again).

New repositories can be created shared from the start:

```bash
git init --bare --shared=group project.git
```

## Cause 4: a read-only or network filesystem

If ownership looks correct, check whether the filesystem is mounted read-only (`touch .git/test`), or if the repo is on a network share that maps all writes to another user. Moving the repository to a local disk is the most reliable fix.

## After fixing permissions

Verify the repository is intact:

```bash
git fsck
```

If it reports missing or empty objects from the interrupted write, see [object file is empty](/git/git-object-file-is-empty/).
