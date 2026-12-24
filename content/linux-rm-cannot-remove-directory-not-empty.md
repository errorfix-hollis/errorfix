---
error: "rm: cannot remove 'dir': Directory not empty"
error_full: |
  $ rm -rf build/
  rm: cannot remove 'build/cache': Directory not empty
  $ rmdir logs
  rmdir: failed to remove 'logs': Directory not empty
cat: linux
description: "`rmdir` only deletes empty folders, and `rm -rf` reports this when new files appear while it runs or when NFS keeps hidden `.nfsXXXX` files for files still open. Find what is writing or holding files, stop it, then delete again."
tldr: "For `rmdir`, use `rm -r dir` instead. If `rm -rf` itself says it, a process is creating or holding files: find it with `lsof +D dir` (or `fuser -vm dir`), stop it, then rerun `rm -rf dir`. On NFS, `.nfs*` files vanish once the process that has them open closes them."
keywords: linux rm cannot remove directory not empty rm -rf rmdir failed to remove nfs .nfs files lsof fuser busy mount point overlay docker volume
related: [linux-device-or-resource-busy, linux-text-file-busy, linux-chmod-changing-permissions-operation-not-permitted]
---
## What it means

The kernel's `rmdir()` call only removes **empty** directories. `rm -r` first deletes everything inside, then calls `rmdir()` on the folder. If the folder is not empty at that moment, you get `Directory not empty` (`ENOTEMPTY`).

## Cause 1: you used rmdir (or rm -d) on a folder with contents

```bash
rmdir logs           # fails if logs/ has files, including hidden ones
ls -la logs          # dotfiles like .gitkeep count too
```

**Fix:** delete recursively:

```bash
rm -r logs           # add -f to skip prompts for write-protected files
```

## Cause 2: something keeps writing into the folder

A running build, dev server, log writer, or IDE indexer creates new files after `rm -rf` has emptied a subfolder but before it removes it. Typical with `node_modules/.cache`, `build/`, `target/`, `__pycache__`.

**Fix:** find and stop the process, then delete:

```bash
lsof +D build/ 2>/dev/null      # processes with files open under build/
fuser -v build/                 # processes using it as cwd/open files
```

Stop the watcher (`Ctrl+C` the dev server, `docker compose down`, `systemctl stop app`) and run `rm -rf build/` again.

## Cause 3: NFS ".nfsXXXX" files

On an NFS mount, deleting a file that another process still has open renames it to a hidden `.nfs000000...` file instead of deleting it. The directory is then not empty:

```bash
ls -la dir/
# .nfs0000000001a2b3c400000042
lsof dir/.nfs*        # shows which process has it open (run on the same client)
```

**Fix:** stop that process (or close the file in it). The `.nfs*` file disappears on its own, then `rm -rf dir` works. Deleting the `.nfs*` file directly just creates a new one.

## Cause 4: a mount point or bind mount is inside

If a filesystem is mounted on a subfolder, the mount point can't be removed while mounted (`Device or resource busy`), so its parent stays non-empty. Careful: GNU `rm -r` descends into the mounted filesystem and deletes its contents too, unless you pass `--one-file-system`. Check for mounts before deleting:

```bash
findmnt -R /path/to/dir
sudo umount /path/to/dir/sub
```

Docker: a bind-mounted or volume path used by a running container. Stop the container first.

## Cause 5: files you can't see or delete

- Permission: `rm` couldn't delete something inside (it prints `Permission denied` for those first), so the parent stays non-empty. Fix with `sudo rm -rf dir` if appropriate, or fix ownership.
- Immutable flag: `lsattr -R dir` shows `i`; remove it with `sudo chattr -i file`.
- Windows/WSL paths under `/mnt/c`: a Windows program (Explorer, antivirus, editor) has the files open. Close it and retry.

## Safety check before rm -rf

Print the path first, especially in scripts with variables:

```bash
echo "deleting: ${DIR:?DIR is empty}"
rm -rf -- "${DIR:?}"
```

`${DIR:?}` stops the script if `DIR` is empty, so you never run `rm -rf /`.
