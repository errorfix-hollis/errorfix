---
error: "error: you need to resolve your current index first"
error_full: |
  error: you need to resolve your current index first
  app.js: needs merge
cat: git
description: "Git can't switch branches because a merge, rebase, cherry-pick or stash pop left conflicts unresolved. Finish it by fixing and adding the files, or cancel it with the matching --abort command."
tldr: "Run `git status`. To cancel, use the matching command: `git merge --abort`, `git rebase --abort` or `git cherry-pick --abort`. To finish, edit the files marked `needs merge`, run `git add <file>` and then `git commit` (or `git rebase --continue`). After a failed `git stash pop`, there is nothing to abort, so resolve the files or restore them."
keywords: git error you need to resolve your current index first needs merge checkout switch branch unmerged paths merge abort stash pop conflict
related: [git-merge-conflict, git-you-have-not-concluded-your-merge-merge-head-exists, git-pulling-is-not-possible-because-you-have-unmerged-files]
---
## What it means

The index (staging area) still contains conflicted files. Git can't store that state in a branch, so it won't let you check out another one. The lines ending in `needs merge` are the files to deal with.

Find out what's in progress:

```bash
git status
```

- `You have unmerged paths` with a hint about `git merge --abort`: a merge
- `rebase in progress`: a rebase
- `You are currently cherry-picking`: a cherry-pick
- Only `Unmerged paths`, without an abort hint: usually a `git stash pop`

`git switch` words the first three differently, for example `fatal: cannot switch branch while merging`. The fixes are the same.

## Fix 1: cancel the operation

This returns you to the state before it started:

```bash
git merge --abort
git rebase --abort
git cherry-pick --abort
```

Run only the one that matches. You lose any conflict resolution you've done so far, but not your commits. Then switch branches as usual.

## Fix 2: resolve the conflicts and finish

List the files:

```bash
git diff --name-only --diff-filter=U
```

Open each one, choose the right code and remove the `<<<<<<<`, `=======` and `>>>>>>>` lines. To take one side completely:

```bash
git checkout --ours app.js      # or --theirs
```

During a rebase the two are swapped: `--ours` is the branch you're rebasing onto and `--theirs` is your own commit.

Mark the files as resolved and finish:

```bash
git add app.js
git commit                 # after a merge
git rebase --continue      # during a rebase
git cherry-pick --continue # during a cherry-pick
```

## Fix 3: it came from git stash pop

A conflicting `git stash pop` leaves unmerged files, but there's no merge to abort:

```
fatal: There is no merge to abort (MERGE_HEAD missing).
```

Either resolve the files and run `git add`, or go back to the committed version of each conflicted file:

```bash
git checkout HEAD -- app.js
```

This discards the changes in `app.js`, but Git keeps the stash when a pop conflicts. Check with `git stash list`. Once you've resolved the conflict and no longer need the stash, remove it:

```bash
git stash drop
```

`git stash drop` removes the newest entry, so check the list first if you have several.

## Fix 4: "There is no merge to abort", but files are still unmerged

This also happens after `git merge --quit`, which forgets the merge but leaves the conflicts behind. Reset the conflicted files:

```bash
git reset --merge
```

It also discards staged changes, so commit or copy anything you need first.

## What not to do

- `git stash` doesn't help: it fails with the same `needs merge` message while conflicts exist.
- Running `git add .` without opening the files does silence the error, but it stages the conflict markers and you'll commit them. Search for leftovers with `git diff --check` before adding.

## If you need another branch right now

Leave the conflict as it is and check out the other branch in a separate folder:

```bash
git worktree add ../hotfix main
```

The branch must not be checked out in another worktree already. Remove the folder later with `git worktree remove ../hotfix`.
