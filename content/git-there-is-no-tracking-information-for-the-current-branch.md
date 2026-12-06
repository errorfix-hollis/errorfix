---
error: "There is no tracking information for the current branch."
error_full: |
  There is no tracking information for the current branch.
  Please specify which branch you want to merge with.
  See git-pull(1) for details.

      git pull <remote> <branch>

  If you wish to set tracking information for this branch you can do so with:

      git branch --set-upstream-to=origin/<branch> feature-x
cat: git
description: "Your local branch has no upstream (remote-tracking) branch configured, so `git pull` doesn't know what to merge. Typical for branches created locally and never pushed with `-u`."
tldr: "If the branch exists on the remote: `git branch --set-upstream-to=origin/<branch>` (short: `git branch -u origin/<branch>`). If it doesn't exist there yet: `git push -u origin <branch>`. To make new branches track automatically on first push: `git config --global push.autoSetupRemote true`."
keywords: git there is no tracking information for the current branch please specify which branch you want to merge with set-upstream-to git pull upstream branch -u push.autoSetupRemote
related: [git-no-upstream-branch, git-need-to-specify-how-to-reconcile-divergent-branches, git-fatal-couldnt-find-remote-ref]
---
## What it means

A local branch can have an *upstream*: a remote branch that `git pull`, `git push` and `git status` ("Your branch is ahead by 2 commits") use by default. It's stored in `.git/config`:

```ini
[branch "feature-x"]
    remote = origin
    merge = refs/heads/feature-x
```

When those lines are missing, plain `git pull` stops with this message. See what each branch tracks:

```bash
git branch -vv
# * feature-x  3f2c1a0 Add login form          <- no [origin/...] = no upstream
#   main       9b8e7d6 [origin/main] Merge ...
```

## Fix 1: the branch exists on the remote — set the upstream

```bash
git fetch origin
git branch --set-upstream-to=origin/feature-x     # for the current branch
# or
git branch -u origin/feature-x
git pull
```

To set it for a branch you're not on: `git branch -u origin/feature-x feature-x`.

## Fix 2: the branch only exists locally — push it with -u

```bash
git push -u origin feature-x
```

`-u` (`--set-upstream`) pushes and records the tracking info in one step. After that, `git pull` and `git push` work without arguments.

To never hit this again for new branches (Git 2.37+):

```bash
git config --global push.autoSetupRemote true
```

Then a plain `git push` on a new branch creates it on the remote and sets the upstream.

## Fix 3: just pull once without tracking

If you don't want to configure anything:

```bash
git pull origin main
```

This merges `origin/main` into your current branch one time; it doesn't change the config.

## Cause 4: the remote branch was renamed or deleted

After a `master` → `main` rename on GitHub/GitLab, the old upstream disappears. You may see this error, or `Your configuration specifies to merge with the ref 'refs/heads/master' from the remote, but no such ref was fetched.` Fix:

```bash
git fetch origin --prune
git branch -m master main            # rename local branch if needed
git branch -u origin/main main
git remote set-head origin -a        # update origin/HEAD
```

If the remote branch was deleted after merging a pull request, the local branch is usually done too: switch to `main` and delete it with `git branch -d feature-x`.

## Cause 5: branch created from a commit or tag, not a remote branch

`git checkout -b fix v1.2.0` or `git switch -c fix <sha>` never sets an upstream. `git switch -c fix origin/fix` (or `git switch fix` when `origin/fix` exists) does, because creating a branch from a remote-tracking branch sets tracking by default. Use Fix 1 or Fix 2 for branches already created.
