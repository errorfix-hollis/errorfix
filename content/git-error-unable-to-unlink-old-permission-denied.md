---
error: "error: unable to unlink old 'file': Permission denied"
error_full: |
  error: unable to unlink old 'public/index.html': Permission denied
  error: unable to unlink old 'node_modules/.bin/vite': Invalid argument
  fatal: cannot create directory at 'src/assets': Permission denied
cat: git
description: "Git tried to delete or replace a file while checking out, pulling or switching branches, and the OS refused: wrong ownership (often files created with sudo or by Docker), a read-only directory, or on Windows a file locked by another program. Here's how to fix each."
tldr: "Check who owns the files: `ls -la path/` and `find . -not -user \"$USER\" | head`. Fix ownership with `sudo chown -R \"$USER\": .` (also run git without sudo afterwards). Make directories writable: `chmod -R u+w .`. On Windows, close editors, dev servers and antivirus scans that lock the file, then `git checkout -- .` or rerun the command."
keywords: git error unable to unlink old permission denied invalid argument checkout pull switch branch chown sudo docker volume root owned windows file locked read-only directory
related: [git-insufficient-permission-for-adding-an-object-to-repository-database, git-dubious-ownership, git-index-lock-file-exists]
---
## What it means

To update a file during `checkout`, `pull`, `merge`, `reset` or `switch`, Git deletes ("unlinks") the old file and writes the new one. On Linux and macOS, deleting a file requires *write permission on the directory* that contains it, not on the file itself. If the delete fails, Git prints this error for each file and the working tree can be left half-updated.

`git status` afterwards shows what's inconsistent. Once the permission problem is fixed, `git checkout -- .` (or rerunning the original command) finishes the job. Careful: `git checkout -- .` also discards your own uncommitted changes to tracked files; commit or stash them first.

## Cause 1: files or folders owned by root (sudo, Docker)

The usual case: someone ran `sudo git pull`, `sudo npm install`, or a Docker container with a bind mount wrote files as root. Find them:

```bash
find . -not -user "$USER" -not -path './.git/*' | head
ls -la public/
```

Take ownership back and stop using sudo for that repo:

```bash
sudo chown -R "$USER": .
```

(`"$USER":` means "this user and their login group"; it works on Linux and macOS.) If `.git` itself has root-owned objects you'll also see [insufficient permission for adding an object](/git/git-insufficient-permission-for-adding-an-object-to-repository-database/); the same `chown` fixes it.

For Docker, run the container as your user so new files aren't root-owned: `docker run --user "$(id -u):$(id -g)" -v "$PWD:/app" ...`.

## Cause 2: directory without write permission

```bash
ls -ld public/
# dr-xr-xr-x  ...  public      <- no 'w' for the owner
chmod -R u+w .
```

The [chmod calculator](/tools/chmod-calculator/) helps if you need specific modes. Shared repos used by several users need a common group and group-write permissions: `git config core.sharedRepository group`, plus `chgrp -R` and `chmod -R g+w` on the tree.

## Cause 3: file locked on Windows

Windows won't delete a file that another process holds open. Messages are often `Permission denied` or `Invalid argument`, and Git may ask `Unlink of file '...' failed. Should I try again? (y/n)`. Typical lockers:

- a running dev server, `node`/`python` process, or test watcher
- your IDE or an open file in an editor or viewer
- antivirus, Windows Search indexing, OneDrive/Dropbox sync
- a terminal whose current directory is inside the folder being removed

Close them (Task Manager or Resource Monitor → CPU → "Associated Handles" lets you search for the file name), then answer `y` or rerun the command. Keeping repos out of synced folders like OneDrive avoids repeat problems.

## Cause 4: read-only or immutable files

On Windows, the read-only attribute: `attrib -r /s /d *` in the repo. On Linux, check for the immutable flag with `lsattr file` (an `i` in the output); remove it with `sudo chattr -i file`. On macOS, `ls -lO` shows `uchg`; clear it with `chflags nouchg file`.

## Cause 5: filesystem mounted read-only or a network drive

If even `touch test` fails in the repo, the filesystem is read-only (see [Read-only file system](/linux/linux-read-only-file-system/)) or a network/WSL-mounted drive doesn't allow the operation. Clone into a local directory instead.
