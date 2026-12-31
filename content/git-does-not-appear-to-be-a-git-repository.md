---
error: "fatal: 'origin' does not appear to be a git repository"
error_full: |
  fatal: 'origin' does not appear to be a git repository
  fatal: Could not read from remote repository.

  Please make sure you have the correct access rights
  and the repository exists.
cat: git
description: "Git has no remote named origin in this repository, so it tried to treat the word 'origin' as a path or URL and failed. Common after `git init`, or when the remote has a different name."
tldr: "List remotes with `git remote -v`. If there are none, add one: `git remote add origin git@github.com:user/repo.git`, then `git push -u origin main`. If the remote has another name (e.g. `upstream`), push to that name or rename it with `git remote rename upstream origin`."
keywords: git fatal origin does not appear to be a git repository could not read from remote repository git remote add origin git remote -v git init push upstream wrong remote name
related: [git-remote-origin-already-exists, git-could-not-read-from-remote-repository, git-fatal-remote-not-found]
---
## What it means

When you run `git push origin main`, Git looks up a remote called `origin` in `.git/config`. If no such remote exists, Git falls back to treating `origin` as a repository location (a local path or URL). There's no repository at the path `./origin`, so you get this error. The quoted name in the message is whatever you typed, e.g. `'upstream'` or `'orgin'`.

Start by checking what remotes exist:

```bash
git remote -v
```

## Cause 1: no remote configured yet

A repo created with `git init` has no remotes. Create the repository on GitHub/GitLab first, then add it:

```bash
git remote add origin git@github.com:user/repo.git
# or HTTPS
git remote add origin https://github.com/user/repo.git

git push -u origin main
```

`-u` sets the upstream, so later `git push` / `git pull` work without arguments. If you get `remote origin already exists`, the remote was there after all — use `git remote set-url origin <url>` to change it.

## Cause 2: the remote has a different name

`git remote -v` may show something like:

```
upstream  https://github.com/project/repo.git (fetch)
fork      git@github.com:me/repo.git (fetch)
```

Use the actual name, or rename it:

```bash
git push fork main
# or
git remote rename fork origin
```

Tools and clone options can also set non-default names (`git clone -o upstream ...`).

## Cause 3: a typo

`git push orgin main`, `git pull orign` — the message quotes the misspelled name. Retype it.

## Cause 4: you're in the wrong directory

If you're in a different repository (or a nested one, or a fresh `git init` inside a subfolder), its config doesn't have your remote. Check where Git thinks the repository root is:

```bash
git rev-parse --show-toplevel
```

`cd` into the right project and try again.

## Cause 5: remote URL points to a local path that's gone

If the remote URL is a filesystem path (e.g. a repo cloned from `/mnt/backup/project.git` or a network share), and that path moved or isn't mounted, you get the same message for the path:

```
fatal: '/mnt/backup/project.git' does not appear to be a git repository
```

Point the remote at the correct location:

```bash
git remote set-url origin /new/path/project.git
```

## Cause 6: SSH URL with a wrong path on a self-hosted server

For `ssh://user@server/srv/git/project.git`, the server can't find a repository at that path. Check the directory really exists there (`ls /srv/git/project.git` on the server) and that it is a Git repository; repositories you push to are normally created with `git init --bare`.

## Checking the result

```bash
git remote -v
git ls-remote origin     # contacts the remote; lists its branches if everything works
```
