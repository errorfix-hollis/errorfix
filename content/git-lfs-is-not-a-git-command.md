---
error: "git: 'lfs' is not a git command. See 'git --help'."
error_full: |
  git: 'lfs' is not a git command. See 'git --help'.

  This repository is configured for Git LFS but 'git-lfs' was not found on your path.
  If you no longer wish to use Git LFS, remove this hook by deleting the 'pre-push'
  file in the hooks directory (set by 'core.hookspath'; usually '.git/hooks').
  error: failed to push some refs to 'github.com:me/repo.git'
cat: git
description: "Git is trying to run the Git LFS extension (`git-lfs`), usually from a hook in `.git/hooks`, but the `git-lfs` binary is not installed or not on the PATH of the program running git."
tldr: "Install Git LFS (`sudo apt install git-lfs`, `brew install git-lfs`, or the Git for Windows LFS option), run `git lfs install` once, then `git lfs pull` to fetch real file contents. If the repo no longer uses LFS, delete the LFS hooks (`pre-push`, `post-checkout`, `post-commit`, `post-merge`) from `.git/hooks`."
keywords: git lfs is not a git command git-lfs was not found on your path this repository is configured for git lfs pre-push hook post-checkout install git-lfs git lfs install git lfs pull
related: [git-gh001-large-files-detected, git-failed-to-push-some-refs, git-rpc-failed-http-413]
---
## What it means

`git lfs ...` is not built into Git. Git looks for an executable called `git-lfs` on your `PATH` and runs it. When it isn't there you get `'lfs' is not a git command`.

The second message comes from hooks that `git lfs install` writes into `.git/hooks/` (`pre-push`, `post-checkout`, `post-commit`, `post-merge`). Each hook calls `git lfs`, so if the binary disappears (new machine, different PATH, GUI client), every push, checkout or commit fails.

Check:

```bash
git lfs version
which git-lfs          # Windows: where git-lfs
cat .gitattributes     # lines with filter=lfs mean the repo uses LFS
```

## Cause 1: Git LFS is not installed

Install it, then enable it for your user once:

```bash
# Debian / Ubuntu
sudo apt install git-lfs
# Fedora
sudo dnf install git-lfs
# macOS
brew install git-lfs

git lfs install
```

On Windows, Git for Windows includes Git LFS as an install option; re-run the installer if it was unchecked.

## Cause 2: you cloned before installing LFS

The clone works, but LFS-tracked files are small text pointers like:

```
version https://git-lfs.github.com/spec/v1
oid sha256:4d7a2146...
size 1048576
```

After installing, fetch the real content:

```bash
git lfs install
git lfs pull
```

## Cause 3: installed, but not on the PATH your tool uses

It works in a terminal but fails in a GUI client, IDE, or CI job. Common cases:

- macOS apps started from the Dock don't get your shell's PATH, so `/opt/homebrew/bin/git-lfs` isn't found. Use a client with bundled LFS, or point the client to the system Git.
- CI images without LFS. Install `git-lfs` in the job, or use your CI's checkout option for LFS (e.g. `lfs: true` in `actions/checkout`).
- A Docker build that runs `git clone`: add `git-lfs` to the image packages.

Compare `which git-lfs` in the terminal with the PATH your tool reports.

## Cause 4: the repo no longer uses LFS (stale hooks)

If `.gitattributes` has no `filter=lfs` lines and you don't need LFS, remove the hooks it left:

```bash
cd .git/hooks
rm -f pre-push post-checkout post-commit post-merge
```

Check each file first (`cat pre-push`); only delete hooks that just call `git lfs`. If you set `core.hooksPath`, the hooks live in that directory instead.

To bypass the hook once for a push, `git push --no-verify` skips `pre-push`, but LFS objects won't be uploaded, so only do this when no LFS files changed.

## Related: big files rejected by GitHub

If you got here because GitHub rejected a large file, see [GH001: Large files detected](/git/git-gh001-large-files-detected/) for moving existing files into LFS with `git lfs migrate import`.
