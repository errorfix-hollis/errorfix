---
error: "error: cannot rebase: You have unstaged changes."
error_full: |
  error: cannot rebase: You have unstaged changes.
  error: Please commit or stash them.
cat: git
description: "git rebase won't start while your working tree has uncommitted changes, because rewriting commits would overwrite them. Commit, stash, or let git autostash them for you."
tldr: "Stash, rebase, restore: `git stash && git rebase main && git stash pop`. Or in one step: `git rebase --autostash main`. Make it the default with `git config --global rebase.autoStash true` (and `git pull --rebase` respects it too). If the changes are junk, discard them with `git restore .` first."
keywords: git error cannot rebase you have unstaged changes please commit or stash them your index contains uncommitted changes git stash autostash rebase.autostash git pull rebase interactive rebase
related: [git-cannot-pull-with-rebase-unstaged-changes, git-your-local-changes-would-be-overwritten, git-error-could-not-apply]
---
## What it means

A rebase checks out other commits and replays yours on top. To do that safely git requires a clean working tree. Modified tracked files that aren't committed make it refuse up front. Untracked files don't block the rebase by themselves (unless a replayed commit would overwrite them).

The staged version of the same check reads:

```
error: cannot rebase: Your index contains uncommitted changes.
error: Please commit or stash them.
```

See what's dirty:

```bash
git status --short
```

## Fix 1: stash, rebase, pop

```bash
git stash
git rebase main
git stash pop
```

If `git stash pop` reports conflicts, resolve them in the files, `git add` them, and drop the stash once you're done (`git stash drop`): a conflicted pop keeps the stash entry.

## Fix 2: let git autostash

`--autostash` does the stash and pop around the rebase automatically:

```bash
git rebase --autostash main
git rebase -i --autostash HEAD~3
```

Make it permanent so you never see this error again:

```bash
git config --global rebase.autoStash true
```

This also applies to `git pull --rebase` (and to pulls when `pull.rebase` is true). If re-applying the stash conflicts after the rebase, git keeps the changes in the stash list and tells you; recover them with `git stash pop` and resolve.

## Fix 3: commit the changes first

If the work belongs in the branch, commit it and rebase everything together:

```bash
git add -A
git commit -m "WIP"
git rebase main
```

You can squash or reword the WIP commit later with `git rebase -i`.

## Fix 4: discard changes you don't want

If the modifications are accidental (formatting, generated files), throw them away:

```bash
git restore .                # discard unstaged changes to tracked files
git restore --staged .       # unstage first, if needed
```

On Git older than 2.23, use `git checkout -- .` and `git reset`. This is irreversible for uncommitted work.

## Cause: changes keep reappearing

If the tree becomes dirty again right after cleaning it, something is rewriting files:

- **line endings**: `core.autocrlf` or `.gitattributes` normalisation marks files modified. Commit a normalised version (`git add --renormalize .`) once.
- **file mode changes** on filesystems without Unix permissions (e.g. mounted Windows drives): `git config core.fileMode false`.
- **an editor, watcher or build tool** writing files while you work: stop it during the rebase.

`git diff` shows what changed; if it lists only mode changes or whitespace, it's one of the above.
