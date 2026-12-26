---
error: "merge: origin/feature - not something we can merge"
error_full: |
  merge: origin/feature - not something we can merge

  Did you mean this?
  	origin/features
cat: git
description: "git merge couldn't resolve the name you gave to any commit: the branch is misspelled, exists only on the remote and hasn't been fetched, or uses the wrong remote prefix. Fetch and use the exact ref name."
tldr: "Run `git fetch origin` and then list what exists with `git branch -a`. Merge using the exact name shown: `git merge origin/feature` for a remote branch, `git merge feature` for a local one. Branch names are case-sensitive. To merge a commit, pass its full SHA."
keywords: git merge not something we can merge branch not found git fetch remote branch origin git branch -a case sensitive typo pull request merge sha single branch clone remote.origin.fetch
related: [git-pathspec-did-not-match, git-fatal-couldnt-find-remote-ref, git-fatal-not-a-valid-object-name]
---
## What it means

`git merge <name>` has to turn `<name>` into a commit: a local branch, a remote-tracking branch (`origin/x`), a tag or a SHA. If none matches, git prints this. Nothing was changed in your repository. Git sometimes suggests a similar name under `Did you mean this?`.

See what refs actually exist:

```bash
git branch -a          # local and remote-tracking branches
git tag --list
```

## Cause 1: the remote branch hasn't been fetched

A branch someone else just pushed isn't known to your clone until you fetch:

```bash
git fetch origin
git merge origin/feature
```

`git merge origin/feature` merges the remote-tracking branch, which is only as fresh as your last fetch. Alternatively, fetch and merge in one step:

```bash
git pull origin feature
```

## Cause 2: typo or wrong case

Branch names are case-sensitive: `Feature/Login` and `feature/login` are different branches. Copy the name from `git branch -a`. Filter if the list is long:

```bash
git branch -a | grep -i login
```

## Cause 3: wrong or missing remote prefix

- A branch that only exists on the remote must be merged as `origin/feature` (or `upstream/feature` for a fork's upstream), not `feature`, unless you've created a local branch.
- Don't use `remotes/origin/feature` style names from older tools unless git lists them; `origin/feature` is the usual form.
- If the remote isn't called `origin`, check with `git remote -v`.

To create a local tracking branch and then merge it:

```bash
git switch feature        # creates local 'feature' tracking origin/feature, if it exists on one remote
git switch main
git merge feature
```

## Cause 4: single-branch or shallow clone

Clones made with `--single-branch` (CI systems often do this, and `--depth` implies it) only fetch one branch. `git fetch origin` then still doesn't bring in other branches. Check the refspec:

```bash
git config --get-all remote.origin.fetch
```

If it lists only one branch, fetch the one you need explicitly:

```bash
git fetch origin feature:refs/remotes/origin/feature
git merge origin/feature
```

or restore the default refspec:

```bash
git config remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"
git fetch origin
```

## Cause 5: merging a commit or a pull request

A commit SHA must exist locally; abbreviated SHAs must be unambiguous. If the commit lives on a branch you haven't fetched, fetch first. GitHub pull requests can be fetched by number:

```bash
git fetch origin pull/123/head:pr-123
git merge pr-123
```

## Cause 6: special characters or quoting

Names with spaces or shell characters need quoting, and some scripts accidentally pass an empty variable, turning the command into `git merge -` or a name with a stray newline. Echo the variable before using it in CI scripts.
