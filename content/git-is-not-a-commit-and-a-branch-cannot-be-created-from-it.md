---
error: "fatal: 'origin/feature' is not a commit and a branch 'feature' cannot be created from it"
error_full: |
  fatal: 'origin/feature' is not a commit and a branch 'feature' cannot be created from it
cat: git
description: "Git doesn't have the remote-tracking branch you're trying to start from, usually because you haven't fetched it yet, the clone is single-branch/shallow, or the name is misspelled."
tldr: "Fetch first: `git fetch origin`, then `git switch feature` (or `git checkout -b feature origin/feature`). If it still fails, your clone only tracks one branch: `git remote set-branches --add origin feature && git fetch origin feature`. Check the exact name with `git ls-remote --heads origin`."
keywords: git fatal is not a commit and a branch cannot be created from it origin feature checkout -b switch -c fetch single-branch shallow clone remote set-branches ls-remote ci actions checkout depth
related: [git-pathspec-did-not-match, git-fatal-invalid-reference, git-fatal-couldnt-find-remote-ref]
---
## What it means

`git checkout -b feature origin/feature` needs `origin/feature` to exist **locally** as a remote-tracking ref. Git doesn't ask the server; if the ref isn't in your repository, the start point "is not a commit" and the new branch can't be created.

The same mistake with `git switch -c feature origin/feature` is reported as [`fatal: invalid reference: origin/feature`](/git/git-fatal-invalid-reference/), and with `git branch feature origin/feature` as `fatal: not a valid object name: 'origin/feature'`. The fixes are the same.

See what you have locally and what the server has:

```bash
git branch -r                     # remote-tracking branches you've fetched
git ls-remote --heads origin      # branches on the server
```

## Cause 1: the branch hasn't been fetched yet

Someone pushed the branch after your last fetch:

```bash
git fetch origin
git switch feature                # creates a local branch tracking origin/feature
```

`git switch feature` (and `git checkout feature`) auto-create the tracking branch when exactly one remote has a branch of that name.

## Cause 2: single-branch or shallow clone

`git clone --single-branch` and `git clone --depth 1` (which implies single-branch) only configure one branch (the default one, unless you passed `--branch`) in the fetch refspec, so `git fetch origin` never creates `origin/feature`:

```bash
git config --get-all remote.origin.fetch
# +refs/heads/main:refs/remotes/origin/main    <- only main
```

Add the branch (or all branches):

```bash
git remote set-branches --add origin feature
# or all branches:
git remote set-branches origin '*'

git fetch origin
git switch feature
```

One-off alternative without changing config:

```bash
git fetch origin feature:refs/remotes/origin/feature
git switch -c feature origin/feature
```

In GitHub Actions, `actions/checkout` fetches a single commit by default, so other branches are missing until you fetch them; use `fetch-depth: 0` to get all branches and history, or fetch the branch explicitly as above.

## Cause 3: wrong name or wrong remote

Branch names are case-sensitive and can contain slashes:

```bash
git ls-remote --heads origin | grep -i feat
# refs/heads/feature/login
git switch -c feature/login origin/feature/login
```

If the branch lives on another remote (a fork, `upstream`), use that remote's name:

```bash
git remote -v
git fetch upstream
git switch -c feature upstream/feature
```

## Cause 4: the branch was deleted on the server

If `ls-remote` doesn't show it, the branch was merged and deleted, or never pushed. Ask for the commit hash, or check the pull request page, and create the branch from that commit:

```bash
git fetch origin pull/123/head:feature     # GitHub PR ref
git switch feature
```

Your local stale `origin/*` refs for deleted branches can be cleaned with `git fetch --prune`.
