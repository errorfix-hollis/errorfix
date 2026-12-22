---
error: "database disk image is malformed"
error_full: |
  sqlite3.DatabaseError: database disk image is malformed
  Error: database disk image is malformed (11)
  SQLITE_CORRUPT: database disk image is malformed
cat: database
description: "SQLite found corrupted pages in the database file (SQLITE_CORRUPT). Check the damage with PRAGMA integrity_check, recover the data with .recover or .dump, and stop the usual causes: copying a live file, deleting -wal files, and network filesystems."
tldr: "Stop all writers and back up `app.db` plus `app.db-wal` / `app.db-shm`. Run `sqlite3 app.db \"PRAGMA integrity_check;\"`. If only indexes are broken, `REINDEX;` may fix it. Otherwise recover into a new file: `sqlite3 app.db \".recover\" | sqlite3 fixed.db` (or `.dump` on old versions), verify it, then replace the original."
keywords: sqlite database disk image is malformed sqlite_corrupt error 11 integrity_check recover dump reindex wal shm corruption python sqlite3 android
related: [db-sqlite-database-is-locked, db-sqlite-attempt-to-write-a-readonly-database, linux-no-space-left-on-device]
---
## What it means

SQLite read a page of the database file and its structure didn't make sense: a broken B-tree page, a bad pointer, a mismatched index, or a file that was cut short. Result code 11 (`SQLITE_CORRUPT`). SQLite itself is very robust; corruption almost always comes from something outside it changing or copying the file incorrectly.

**Before anything else**, stop the application and copy the database *and* its companion files:

```bash
cp app.db app.db.bak
cp app.db-wal app.db-wal.bak 2>/dev/null
cp app.db-shm app.db-shm.bak 2>/dev/null
```

In WAL mode, recent committed transactions live in the `-wal` file. Deleting or not copying it loses data and can itself cause corruption.

## Step 1: measure the damage

```bash
sqlite3 app.db "PRAGMA integrity_check;"
```

`ok` means the file is fine now (the error may have been from a different copy, or a transient I/O issue). Otherwise it lists problems, for example:

```
row 12 missing from index idx_users_email
wrong # of entries in index idx_users_email
```

`PRAGMA quick_check;` is faster on big files but checks less.

## Fix 1: only indexes are damaged

If every problem mentions an index, the table data is intact and indexes can be rebuilt:

```bash
sqlite3 app.db "REINDEX;"
sqlite3 app.db "PRAGMA integrity_check;"
```

## Fix 2: recover into a new database

The `.recover` command of the sqlite3 command-line shell reads as much as possible from damaged pages and writes SQL that rebuilds the database:

```bash
sqlite3 app.db ".recover" | sqlite3 fixed.db
sqlite3 fixed.db "PRAGMA integrity_check;"
```

Rows it can't place in their table end up in a `lost_and_found` table. Use a recent sqlite3 CLI; if yours has no `.recover`, use `.dump` (it stops at the first unreadable page, so it may recover less):

```bash
sqlite3 app.db ".dump" | sqlite3 fixed.db
```

Compare row counts between old and new for important tables, then swap the files while the app is stopped:

```bash
mv app.db app.db.corrupt
rm -f app.db-wal app.db-shm      # leftovers of the corrupt file (you have .bak copies)
mv fixed.db app.db
```

## Fix 3: restore from a backup

If recovery loses too much, restore the last good backup. Make future backups safely while the app runs:

```bash
sqlite3 app.db ".backup backup.db"
sqlite3 app.db "VACUUM INTO 'backup.db';"
```

Never use `cp` on a database that is being written; you may copy a half-written state.

## Prevent it

Common causes, from the SQLite documentation and practice:

- **Copying or syncing a live file**: `cp`, rsync, Dropbox/OneDrive, or Docker image layers taken while the app writes.
- **Deleting `-wal` or `-journal` files** after a crash. These are needed to roll back or finish transactions.
- **Network filesystems** (NFS, SMB, some Docker Desktop bind mounts) where file locking doesn't work reliably, with several processes writing. Keep the database on local disk.
- **Disabling safety settings** like `PRAGMA synchronous=OFF` or `journal_mode=OFF`, combined with a crash or power loss.
- **Opening the file with two different SQLite copies** in one process, or writing to it with non-SQLite tools.
- **Failing storage** or a full disk; check `dmesg` and `df -h`.

If corruption keeps coming back on the same machine, test the disk and memory before blaming the app.
