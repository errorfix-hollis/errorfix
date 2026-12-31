---
error: "sqlite3.OperationalError: attempt to write a readonly database"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 9, in <module>
      cur.execute("INSERT INTO users (name) VALUES (?)", ("ana",))
  sqlite3.OperationalError: attempt to write a readonly database
cat: database
description: "SQLite opened the database but can't write to it. Usually the process user lacks write permission on the .db file or, just as often, on the directory that contains it (SQLite creates journal/WAL files there)."
tldr: "Give the user that runs the app write access to both the file and its folder: `sudo chown www-data:www-data /var/app/data /var/app/data/app.db && sudo chmod 775 /var/app/data && sudo chmod 664 /var/app/data/app.db`. Also check you didn't open it read-only (`?mode=ro`), and that the filesystem/volume isn't mounted read-only."
keywords: sqlite attempt to write a readonly database sqlite_readonly operationalerror permission directory journal wal www-data apache nginx docker volume django flask php pdo sqlstate hy000 8 mode=ro
related: [db-sqlite-database-is-locked, db-sqlite-no-such-table, linux-read-only-file-system]
---
## What it means

SQLite is a file, so all access control is plain filesystem permissions. Writing needs:

1. write permission on the database file, **and**
2. write permission on its **directory**, because SQLite creates a rollback journal (`app.db-journal`) or WAL files (`app.db-wal`, `app.db-shm`) next to it.

If either is missing, opening succeeds (read is fine) but the first `INSERT`/`UPDATE`/`CREATE` fails with `SQLITE_READONLY`. Other drivers word it differently, e.g. PHP PDO: `SQLSTATE[HY000]: General error: 8 attempt to write a readonly database`.

First, find out who the process runs as and what the permissions are:

```bash
ps -o user= -p <PID>               # or: whoami inside the app container
ls -l /var/app/data/app.db
ls -ld /var/app/data
```

Use the [chmod calculator](/tools/chmod-calculator/) if you need to translate between `rw-rw-r--` and octal.

## Cause 1: web server user can't write (Apache, nginx + PHP-FPM, gunicorn)

You created the file as yourself; the app runs as `www-data` (Debian/Ubuntu), `apache` or `nginx`. Give that user the directory and the file:

```bash
sudo chown -R www-data:www-data /var/app/data
sudo chmod 775 /var/app/data
sudo chmod 664 /var/app/data/app.db
```

Keep the database in its own directory (not the web root), so you don't have to make your whole project writable.

## Cause 2: the directory isn't writable

```bash
ls -ld .
# drwxr-xr-x 2 root root 4096 ... .
```

Even if `app.db` itself is `666`, the journal can't be created. Fix the directory as in Cause 1.

## Cause 3: leftover journal/WAL files owned by another user

If you ran the app once with `sudo` or as a different user, `app.db-wal`, `app.db-shm` or `app.db-journal` may now belong to root:

```bash
ls -l /var/app/data/
sudo chown www-data:www-data /var/app/data/app.db*
```

Don't delete these files to get rid of the error. A `-wal` file can hold **committed** data that isn't in `app.db` yet, and a leftover `-journal` is needed to repair an interrupted write, so deleting them loses data or corrupts the database. Stop the app and change the ownership instead. (An unreadable `-journal` can also show up as `unable to open database file`.)

## Cause 4: Docker volume ownership

Bind-mounted host folders keep host UIDs. If the container runs as a non-root user (common in official images), it can't write to a root-owned folder:

```bash
docker exec -it app id                 # e.g. uid=1000
sudo chown -R 1000:1000 ./data         # on the host
```

Or run the container with a matching user: `docker run --user "$(id -u):$(id -g)" ...`. Also check the mount isn't `:ro`.

## Cause 5: opened read-only on purpose

```python
sqlite3.connect("file:app.db?mode=ro", uri=True)   # read-only
sqlite3.connect("app.db")                           # read-write
```

In SQLAlchemy, check the URL for `?mode=ro`; in other drivers look for a `readonly`/`OPEN_READONLY` flag.

## Cause 6: read-only location

The file lives somewhere that can't be written: a read-only filesystem, a mounted ISO, a serverless function bundle (only `/tmp` is writable on many platforms), or an app installed under `C:\Program Files` on Windows. Copy the database to a writable location (e.g. the user's data directory) on first start.

## Django / Flask specifics

Django's default `db.sqlite3` sits in the project directory, so that directory must be writable by the server user. After `python manage.py migrate` as your own user, fix ownership as in Cause 1 before starting the server under another user.
