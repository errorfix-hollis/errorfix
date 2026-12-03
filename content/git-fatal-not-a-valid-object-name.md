---
error: "fatal: not a valid object name: 'main'"
error_full: |
  fatal: not a valid object name: 'main'
  fatal: Not a valid object name main
cat: git
description: "Git can't resolve the branch, tag or commit you named to an object. Most often the repository has no commits yet, the branch is called master instead of main (or the reverse), or the ref only exists on the remote."
tldr: "Check what exists: `git branch -a` and `git log --oneline -1`. In a new repo, make a first commit before creating branches (`git add . && git commit -m \"Initial commit\"`). Use the real branch name, or for a remote-only branch run `git fetch origin` and use `origin/main`."
keywords: git fatal not a valid object name main master branch new repository no commits git branch git checkout -b origin fetch remote ref worktree
related: [git-src-refspec-main-does-not-match-any, git-pathspec-did-not-match, git-fatal-couldnt-find-remote-ref]
---
## What it means

Commands like `git branch new-feature main` or `git ls-tree main` need to turn the name you gave into a commit or tree. "Not a valid object name" means Git looked in local branches, tags and other refs and found nothing with that name.

Other commands word the same problem differently: `git checkout -b x main` says `fatal: 'main' is not a commit and a branch 'x' cannot be created from it`, and `git worktree add` says `fatal: invalid reference`. The fixes below apply to all of them.

See what does exist:

```bash
git branch -a          # local and remote-tracking branches
git tag
git log --oneline -1   # does the current branch have any commit at all?
```

## Cause 1: the repository has no commits yet

```bash
git init
git branch dev
# fatal: Not a valid object name: 'master'.
```

A fresh repository's branch points at nothing until the first commit, so there's nothing to branch from. Commit first:

```bash
git add .
git commit -m "Initial commit"
git branch dev
```

If you only want to start on a different branch name, rename the unborn branch instead:

```bash
git checkout -b dev        # works on an unborn branch
# or
git branch -m dev
```

## Cause 2: main vs master

Older Git versions and many existing repos use `master`; GitHub and newer setups use `main`. Using the wrong one triggers the error:

```bash
git branch -a
git symbolic-ref --short HEAD        # current branch name
```

Use the actual name, or rename it:

```bash
git branch -m master main
```

Set the default for new repositories (Git 2.28+):

```bash
git config --global init.defaultBranch main
```

## Cause 3: the branch exists only on the remote

After cloning, you get one local branch; others exist only as `origin/<name>`. If a branch was created on the server after you cloned, you don't even have that yet:

```bash
git fetch origin
git branch new-feature origin/develop
# or create a local tracking branch
git switch develop
```

In CI with shallow or single-branch clones (`--depth 1`, GitHub Actions `actions/checkout` default), other branches aren't fetched. Fetch the one you need explicitly:

```bash
git fetch origin main:refs/remotes/origin/main
git diff origin/main...HEAD
```

## Cause 4: typo, case or a missing tag

Ref names are case-sensitive on Linux (`Main` is not `main`). Tags must be fetched to be usable: `git fetch --tags`. For a commit hash, make sure it's long enough to be unique and that the commit exists locally (`git cat-file -t <hash>` should print `commit`).
