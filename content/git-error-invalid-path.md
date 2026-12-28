---
error: "error: invalid path"
error_full: |
  error: invalid path 'docs/notes: draft.md'
  fatal: unable to checkout working tree
  warning: Clone succeeded, but checkout failed.
  You can inspect what was checked out with 'git status'
  and retry with 'git restore --source=HEAD :/'
cat: git
description: "The repository contains a file name that isn't valid on your file system — typically on Windows: a colon, a reserved name like CON or AUX, or a name ending in a space or dot. Git refuses to write it, so checkout fails."
tldr: "Rename the file from a system that can create it (Linux, macOS, WSL, or the GitHub web UI): `git mv 'docs/notes: draft.md' docs/notes-draft.md && git commit && git push`, then clone again. To check out everything else meanwhile, exclude the path with sparse-checkout."
keywords: git error invalid path unable to checkout working tree clone succeeded but checkout failed windows colon filename reserved names con aux nul core.protectNTFS sparse-checkout rename
related: [git-lf-will-be-replaced-by-crlf, git-destination-path-already-exists-and-is-not-an-empty-directory, git-untracked-working-tree-files-would-be-overwritten-by-merge]
---
## What it means

Git stores file names as arbitrary strings, so a commit made on Linux or macOS can contain names Windows can't represent. When Git is about to create such a file in your working tree, it stops with `invalid path`. The clone/fetch itself succeeded — your `.git` folder has all the history — only the checkout failed.

Names that trigger it on Windows (NTFS):

- characters `: * ? " < > |` (and `\` within a name), e.g. `2026-01-01T10:00.log`
- reserved device names, with or without extension: `CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9` (e.g. `aux.js`, `nul.txt`)
- names ending in a space or a dot

Git also rejects paths it considers dangerous on any platform (for example a component named `.git`).

## Fix 1: rename the file in the repository (best)

Do it from a system that can check the file out — Linux, macOS, WSL on Windows, or a cloud dev environment:

```bash
git clone https://github.com/user/repo.git
cd repo
git mv "docs/notes: draft.md" docs/notes-draft.md
git commit -m "Rename file with Windows-invalid name"
git push
```

On GitHub or GitLab you can also rename the file in the web editor. Then `git pull` (or re-clone) on Windows. Update any references to the old name in code.

## Fix 2: check out everything except the bad path

If you don't control the repository, use sparse-checkout to skip it. In the already-cloned folder:

```bash
git sparse-checkout set --no-cone '/*' '!/docs/notes: draft.md'
git restore --source=HEAD :/
```

The first command only sets the patterns (after a failed clone the index is empty, so no files appear yet); the second writes the files. The `!` pattern excludes the file; everything else is checked out normally. Quote the patterns so your shell doesn't expand them.

`git status` now lists every file as deleted and untracked, because the index is still empty. Fill it with everything except the bad path (run this in Git Bash):

```bash
git ls-tree -r HEAD | grep -v 'docs/notes: draft.md' | git update-index --index-info
```

After that only the bad file shows as deleted. Don't commit that deletion unless you mean to remove the file.

## Fix 3: rename it locally without a Linux machine

You can build the index with the new name, without ever writing the bad file to disk. Do this in a fresh clone whose checkout failed (its index is empty), in Git Bash:

```bash
git ls-tree -r HEAD \
  | sed 's|docs/notes: draft.md|docs/notes-draft.md|' \
  | git update-index --index-info
git status                      # should show only the rename as staged
git commit -m "Rename file with Windows-invalid name"
git restore :/                  # write the remaining files to disk
```

`git reset` doesn't work here: loading the bad path into the index fails with the same `invalid path` error, which is why the file list comes from `git ls-tree`.

## About `core.protectNTFS`

You'll find advice to run `git config core.protectNTFS false`. This setting is a security protection against malicious repositories, and turning it off still doesn't let Windows create a file containing `:` or named `AUX` — so it rarely helps. Prefer the fixes above.

## Prevent it

If your team works across platforms, add a CI check or pre-commit hook that rejects such names, and avoid generating file names from timestamps with colons (use `2026-01-01T10-00-00` instead).
