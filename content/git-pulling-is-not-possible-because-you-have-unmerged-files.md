---
error: "error: Pulling is not possible because you have unmerged files."
error_full: |
  error: Pulling is not possible because you have unmerged files.
  hint: Fix them up in the work tree, and then use 'git add/rm <file>'
  hint: as appropriate to mark resolution and make a commit.
  fatal: Exiting because of an unresolved conflict.
cat: git
description: "A previous merge, rebase, cherry-pick or stash pop stopped with conflicts that you haven't resolved, so Git refuses to pull. Finish or abort that operation first; exact commands for each case."
tldr: "Run `git status` to see the conflicted files. Either resolve them (edit, `git add <file>`, then `git commit` or `git rebase --continue`) or throw the half-done operation away with `git merge --abort` / `git rebase --abort`. Then pull again. To discard all local changes instead: `git reset --hard HEAD` (destructive)."
keywords: git error pulling is not possible because you have unmerged files fatal exiting because of an unresolved conflict merging committing not possible unmerged paths merge abort rebase continue stash pop conflict
related: [git-merge-conflict, git-you-have-not-concluded-your-merge-merge-head-exists, git-need-to-specify-how-to-reconcile-divergent-branches]
---
## What it means

The index (staging area) contains **unmerged entries**: files with conflict stages left over from an operation that stopped half way. Until each one is marked resolved, Git won't start another merge, which is what `git pull` does. You will see the same message with other commands:

```
error: Merging is not possible because you have unmerged files.
error: Committing is not possible because you have unmerged files.
error: Cherry-picking is not possible because you have unmerged files.
```

Find out where you are:

```bash
git status
```

Look at the first lines (`You have unmerged paths.`, `interactive rebase in progress`, `You are currently cherry-picking`) and the list under **Unmerged paths** (`both modified:`, `deleted by them:` and so on).

## Fix 1: resolve the conflicts and finish

Open each conflicted file and remove the markers, keeping the right code:

```
<<<<<<< HEAD
your version
=======
their version
>>>>>>> origin/main
```

Then mark it resolved and complete the operation:

```bash
git add path/to/file          # or: git rm path/to/file, to accept a deletion
git status                    # no "Unmerged paths" left
git commit                    # for a merge or cherry-pick
# or
git rebase --continue         # for a rebase
```

Then `git pull` works again.

To take one side for a whole file:

```bash
git checkout --ours   path/to/file    # keep your version
git checkout --theirs path/to/file    # take the incoming version
git add path/to/file
```

During a **rebase**, "ours" and "theirs" are swapped: `--ours` is the branch you rebase onto, `--theirs` is your commit being replayed.

`git mergetool` opens a configured merge tool for each file.

## Fix 2: abort the operation

If you don't want that merge at all, go back to the state before it started:

```bash
git merge --abort
git rebase --abort
git cherry-pick --abort
```

Use the one matching what `git status` reports. Afterwards, pull again (and maybe choose a strategy, for example `git pull --rebase`).

## Fix 3: the conflict came from `git stash pop`

A conflicting `git stash pop` leaves unmerged files but **keeps the stash** (it's only dropped on success). There is no `--abort` for it. Either resolve and stage the files as in Fix 1 (no commit needed; `git restore --staged .` unstages them afterwards if you want), then `git stash drop`, or throw the attempt away:

```bash
git reset --hard HEAD      # discards ALL uncommitted changes
git stash list             # your stash is still there
```

## Fix 4: discard everything local

When you only want the remote version and have nothing worth keeping:

```bash
git merge --abort 2>/dev/null; git rebase --abort 2>/dev/null
git fetch origin
git reset --hard origin/main     # use your branch name
```

This permanently deletes uncommitted changes and local commits not on `origin/main`. Make a backup branch first if unsure: `git branch backup-before-reset`.

## Avoid it next time

Run `git status` before pulling. It tells you about unfinished merges and rebases before they block you. Committing or stashing work first keeps pulls simple.
