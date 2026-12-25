---
error: "error: could not apply ... (git rebase / cherry-pick conflict)"
error_full: |
  Auto-merging src/app.js
  CONFLICT (content): Merge conflict in src/app.js
  error: could not apply 1a2b3c4... Add login form
  hint: Resolve all conflicts manually, mark them as resolved with
  hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
  hint: You can instead skip this commit: run "git rebase --skip".
  hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
cat: git
description: "A commit being replayed by git rebase, cherry-pick or revert conflicts with the code it is applied onto, so Git paused. Here is how to resolve and continue, skip the commit, or abort safely."
tldr: "Run `git status` to see conflicted files, edit them to remove the `<<<<<<<`/`=======`/`>>>>>>>` markers, then `git add <file>` and `git rebase --continue` (or `git cherry-pick --continue`). To drop that commit use `git rebase --skip`; to undo the whole operation use `git rebase --abort`."
keywords: git error could not apply rebase conflict cherry-pick revert resolve all conflicts manually git rebase continue skip abort conflict markers mergetool rerere
related: [git-merge-conflict, git-you-are-not-currently-on-a-branch, git-cannot-pull-with-rebase-unstaged-changes]
---
## What it means

`git rebase`, `git cherry-pick`, `git revert` and `git pull --rebase` work by re-applying commits one at a time. The commit named in the message (`1a2b3c4... Add login form`) changes lines that are also different on the branch it is being applied onto, and Git cannot decide which version to keep. It stops in the middle of the operation and waits for you.

While paused you are on a detached HEAD, and `git status` says `interactive rebase in progress` or `You are currently cherry-picking`. Nothing is lost: the original commits still exist and `--abort` brings everything back.

## Fix 1: resolve and continue

```bash
git status                      # lists "both modified" files
```

Open each conflicted file. Git marks the clash:

```
<<<<<<< HEAD
const timeout = 5000;
=======
const timeout = 10000;
>>>>>>> 1a2b3c4 (Add login form)
```

During a **rebase**, `HEAD` is the branch you are rebasing *onto* (upstream), and the lower part is *your* commit being replayed. This is the reverse of a normal merge, which confuses many people.

Edit the file to the final content, remove all markers, then:

```bash
git add src/app.js
git rebase --continue           # or: git cherry-pick --continue / git revert --continue
```

Git may stop again on a later commit; repeat until it finishes. To use a visual tool: `git mergetool`.

Check for leftover markers before continuing:

```bash
git diff --check
```

## Fix 2: take one side for a whole file

```bash
git checkout --ours   src/app.js   # during rebase: the upstream version
git checkout --theirs src/app.js   # during rebase: your commit's version
git add src/app.js
```

Again, in a rebase `--ours` and `--theirs` are swapped compared to a merge.

## Fix 3: skip the commit

If the commit is no longer needed (for example its change is already upstream):

```bash
git rebase --skip
```

The commit is left out of the rewritten branch. For cherry-pick: `git cherry-pick --skip`.

## Fix 4: abort and go back

```bash
git rebase --abort              # or: git cherry-pick --abort
```

Your branch returns to exactly where it was before. If you already finished a rebase and regret it, find the old tip in the reflog:

```bash
git reflog
git reset --hard HEAD@{5}       # the entry before "rebase (start)"
```

`reset --hard` discards uncommitted changes, so commit or stash first.

## "could not apply" with no conflicts listed

Sometimes no file is "both modified":

- **Empty commit after resolution**: Git says the commit is now empty. Run `git rebase --skip`, or `git commit --allow-empty` to keep it.
- **An `exec` line failed** in an interactive rebase: fix the problem, then `git rebase --continue`.
- **Untracked files would be overwritten**: move or delete them, then continue.

## Avoid repeating the same resolution

When you rebase the same branch often, let Git remember resolutions:

```bash
git config --global rerere.enabled true
```

Rebasing smaller, frequent changes onto `main` (`git pull --rebase` daily) also keeps conflicts small.
