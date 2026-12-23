---
error: "file is not a database"
error_full: |
  sqlite3.DatabaseError: file is not a database
  Error: file is not a database
  SQLITE_NOTADB: file is not a database
cat: database
description: "SQLite opened the file but its header is not a valid SQLite database: it is a text file, a Git LFS pointer, an encrypted (SQLCipher) database or a damaged file. Check the first 16 bytes and fix the real cause."
tldr: "Run `head -c 16 app.db | od -c`: a real database starts with `SQLite format 3\\0`. If it's a Git LFS pointer run `git lfs pull`; if it's a `.sql` dump import it with `sqlite3 new.db < dump.sql`; if it's SQLCipher-encrypted open it with the key; otherwise restore from backup."
keywords: sqlite file is not a database sqlite_notadb sqlite3 databaseerror error code 26 sqlcipher git lfs pointer header sqlite format 3 encrypted corrupt
related: [db-sqlite-database-disk-image-is-malformed, db-sqlite-no-such-table, db-sqlite-database-is-locked]
---
## What it means

Every SQLite database starts with the 16-byte header `SQLite format 3` followed by a NUL byte. When SQLite opens a non-empty file whose header doesn't match, the first query fails with `SQLITE_NOTADB` (result code 26): `file is not a database`.

Note that opening a path that doesn't exist does *not* cause this: SQLite silently creates a new empty database (and you get `no such table` instead). An empty 0-byte file is also treated as a valid empty database.

Inspect the file:

```bash
ls -l app.db
file app.db
head -c 16 app.db | od -c
```

## Cause 1: it's not a database at all

Common cases:

- A `.sql` text dump named `.db`.
- An HTML error page saved by `curl`/`wget` instead of the real download.
- A JSON, CSV or zip file.

`head -c 200 app.db` makes it obvious. For a SQL dump, build a database from it:

```bash
sqlite3 new.db < dump.sql
```

For a failed download, re-download and follow redirects: `curl -L -o app.db <url>`.

## Cause 2: Git LFS pointer file

If the repo uses Git LFS and LFS isn't installed, the checked-out "database" is a small text file:

```
version https://git-lfs.github.com/spec/v1
oid sha256:...
size 1048576
```

Fetch the real content:

```bash
git lfs install
git lfs pull
```

In CI, enable LFS in the checkout step (for GitHub Actions: `actions/checkout` with `lfs: true`).

## Cause 3: the database is encrypted

SQLCipher and similar extensions encrypt the whole file including the header, so plain `sqlite3` sees random bytes. This is common with app databases (password managers, messaging apps, Android apps). Open it with a SQLCipher build and supply the key before any other statement:

```sql
PRAGMA key = 'your-passphrase';
SELECT count(*) FROM sqlite_master;
```

If the key is wrong, SQLCipher reports the same `file is not a database` error.

## Cause 4: wrong file or wrong path

The app may be pointing at a different file than you think (relative path resolved from another working directory, a WAL file `app.db-wal` or `app.db-shm` opened by mistake). Print the absolute path your code opens:

```python
import os
print(os.path.abspath("app.db"))
```

Open the main `.db` file, never the `-wal`/`-shm`/`-journal` files directly.

## Cause 5: the header was overwritten

If something wrote over the start of the file (a bad copy, a disk problem, another program writing to it), the database is damaged beyond what `PRAGMA integrity_check` can inspect, because SQLite can't even read it. Restore from backup. To avoid this in future, copy live databases with the backup API rather than `cp`:

```bash
sqlite3 app.db ".backup backup.db"
```

## Cause 6: SQLite 2 file

Very old files from SQLite 2.x start with `** This file contains an SQLite 2.1 database **` and cannot be opened by SQLite 3. Convert with the old `sqlite` 2 binary: `sqlite old.db .dump | sqlite3 new.db`.
