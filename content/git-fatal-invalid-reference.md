---
error: "fatal: invalid reference"
error_full: |
  fatal: invalid reference: feature/login
  fatal: invalid reference: origin/develop
cat: git
description: "Git was asked to use a branch, tag or commit as a starting point, but no such ref exists locally. Usually the remote branch hasn't been fetched yet, the name has a typo, or the clone only tracks one branch."
tldr: "Run `git fetch origin` and look for the name with `git branch -a`. Then create the branch from the remote one: `git switch -c feature/login origin/feature/login`. For worktrees use `git worktree add -b new-branch ../dir origin/main`. In single-branch clones run `git remote set-branches origin '*'` first."
keywords: git fatal invalid reference checkout -b switch -c worktree add branch origin fetch remote branch not found single-branch clone set-branches shallow typo
related: [git-pathspec-did-not-match, git-fatal-couldnt-find-remote-ref, git-fatal-not-a-valid-object-name]
---
## What it means

Commands that take a **branch or start point** — `git switch <branch>`, `git switch -c <new> <start>`, `git worktree add <path> <branch>` — resolve that name to a commit. If no branch, tag or commit with that name exists in your local repository, Git stops with `fatal: invalid reference: <name>`.

Older commands word the same problem differently: `git checkout -b <new> <start>` says [`'<start>' is not a commit and a branch '<new>' cannot be created from it`](/git/git-is-not-a-commit-and-a-branch-cannot-be-created-from-it/), and `git branch <new> <start>` says `not a valid object name`. The causes and fixes below are the same.

"Local" includes remote-tracking branches like `origin/develop`, but only after they've been fetched.

## Cause 1: the remote branch isn't fetched yet

Someone pushed a branch after you cloned or last fetched:

```bash
git fetch origin
git branch -r | grep login
git switch -c feature/login origin/feature/login
```

On Git 2.23+ you can also let `git switch` create the tracking branch automatically when exactly one remote has that name:

```bash
git switch feature/login
```

## Cause 2: typo or wrong case

Branch names are case-sensitive (`Feature/Login` ≠ `feature/login`), and slashes matter. List everything Git knows:

```bash
git branch -a
git tag -l
git ls-remote --heads origin    # what the server actually has
```

If `git ls-remote` doesn't list it, the branch doesn't exist on the remote (deleted, merged, or never pushed).

## Cause 3: git worktree add

```bash
git worktree add ../hotfix hotfix-123
# fatal: invalid reference: hotfix-123
```

The last argument must be an **existing** branch or commit. To create a new branch for the worktree, use `-b` and give a start point:

```bash
git worktree add -b hotfix-123 ../hotfix origin/main
```

To check out an existing remote branch in a worktree, fetch first, then:

```bash
git worktree add ../login feature/login
```

A branch can be checked out in only one worktree at a time; that gives a different error, explained in [branch is already checked out at worktree](/git/git-fatal-branch-is-already-checked-out-at-worktree/).

## Cause 4: single-branch or shallow clone

`git clone --single-branch` and `git clone --depth 1` (which implies single-branch) configure the remote to fetch only one branch, so `git fetch` never brings the others. Check:

```bash
git config --get-all remote.origin.fetch
# +refs/heads/main:refs/remotes/origin/main
```

Widen it and fetch:

```bash
git remote set-branches origin '*'
git fetch origin
```

CI systems often make such clones. In GitHub Actions, `actions/checkout` with `fetch-depth: 0` fetches all branches and tags.

## Cause 5: the remote has a different name

Your remote might be `upstream` rather than `origin`:

```bash
git remote -v
git switch -c feature/login upstream/feature/login
```

## Cause 6: a commit hash or tag that isn't local

A SHA from a PR or another clone exists only after fetching it. Tags need fetching too:

```bash
git fetch origin --tags
git fetch origin <full-sha>     # works on servers that allow fetching by SHA, e.g. GitHub
git switch -c test <sha>
```
