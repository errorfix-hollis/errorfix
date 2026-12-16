---
error: "fatal: index file corrupt"
error_full: |
  error: bad signature 0x00000000
  fatal: index file corrupt
cat: git
description: "Git's staging area file `.git/index` is damaged or truncated, often after a crash, power loss, full disk, or a sync tool (OneDrive, Dropbox) touching the `.git` folder. Your commits are not affected; the index can be rebuilt from HEAD."
tldr: "Back up and remove the index, then rebuild it: `mv .git/index .git/index.bak && git reset` (Windows: `del .git\\index` then `git reset`). `git reset` (mixed) recreates the index from HEAD without touching your working files; re-stage anything you had staged with `git add`."
keywords: git fatal index file corrupt error bad signature 0x00000000 index file smaller than expected rebuild index git reset .git/index corrupted onedrive dropbox
related: [git-object-file-is-empty, git-index-lock-file-exists, git-fatal-bad-object]
---
## What it means

`.git/index` is the binary file that holds the staging area: the list of tracked paths with their blob hashes and file timestamps. Every `git status`, `add` and `commit` reads it. It starts with the signature `DIRC`; `bad signature 0x00000000` means Git found zeros instead, i.e. the file was truncated or overwritten. Related messages: `index file smaller than expected`, `index uses ... extension, which we do not understand`.

The good news: the index holds no history. Your commits live in `.git/objects`, and the index can be regenerated from the current commit.

## Fix: rebuild the index

```bash
cd path/to/repo
mv .git/index .git/index.bak     # keep a copy, just in case
git reset                        # rebuild index from HEAD (mixed reset)
git status
```

On Windows (cmd):

```bat
del .git\index
git reset
```

`git reset` with no arguments is a *mixed* reset to `HEAD`: it rewrites the index but **does not touch files in your working tree**. Your uncommitted edits stay on disk and show up as unstaged changes. The only thing lost is what was *staged*; run `git add` again for it.

Do not use `git reset --hard` here unless you want to discard your working-tree changes too.

## If it still fails: check the objects too

A crash that corrupted the index may have damaged other files. Run:

```bash
git fsck --full
```

If it reports empty or corrupt objects (`object file ... is empty`, `loose object ... is corrupt`), see the object-file guide linked below. If you have a remote, the simplest recovery for a badly damaged repo is a fresh clone, then copy your uncommitted working files over.

## Inside a worktree or submodule

In a linked worktree or submodule, `.git` is a *file* pointing elsewhere, so `.git/index` doesn't exist at that path. Find the real git directory:

```bash
git rev-parse --git-dir
# e.g. /repo/.git/worktrees/feature  -> remove index there
```

You can also point Git at a fresh index without guessing paths:

```bash
rm "$(git rev-parse --git-dir)/index"
git reset
```

## Why it happened and how to avoid it again

- **Sync folders.** OneDrive, Dropbox, iCloud and Google Drive sync `.git` files individually and can write partial or conflicting copies. Keep repositories outside synced folders.
- **Full disk.** Check `df -h` (Linux/macOS). Git can't write a complete index without space.
- **Killed processes or power loss** during `git add`/`checkout`. Usually a one-off.
- **Two Git clients at once**, e.g. an IDE and a terminal on a network share. Network filesystems (SMB/NFS) are more prone to this.

If you get `Unable to create '.git/index.lock': File exists` after a crash, that's a separate leftover lock file — see the related page.
