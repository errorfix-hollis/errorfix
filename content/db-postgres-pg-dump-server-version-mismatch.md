---
error: "pg_dump: error: aborting because of server version mismatch"
error_full: |
  pg_dump: error: aborting because of server version mismatch
  pg_dump: detail: server version: 16.2; pg_dump version: 15.6
cat: database
description: "Your `pg_dump` binary is older than the PostgreSQL server you are dumping. pg_dump refuses to dump servers with a newer major version, because it can't know about their newer catalog features."
tldr: "Run a `pg_dump` whose major version is the same as or newer than the server's. Ubuntu/Debian: add the PGDG apt repo and `sudo apt install postgresql-client-16`, then call `/usr/lib/postgresql/16/bin/pg_dump`. macOS: `brew install postgresql@16`. Or use Docker: `docker run --rm postgres:16 pg_dump \"postgresql://user:pass@host/db\" > db.sql`."
keywords: postgres pg_dump error aborting because of server version mismatch server version pg_dump version postgresql-client upgrade pgdg apt brew postgresql@16 docker pg_restore unsupported version
related: [db-postgres-connection-refused, db-postgres-password-authentication-failed, db-postgres-database-does-not-exist]
---
## What it means

`pg_dump` can dump servers of its own major version and older ones, but not newer ones. The usual trigger: your laptop or CI image has the distro's default client (say 14), while the database (RDS, Supabase, Neon, a Docker container) runs 15, 16 or 17. Only the major version matters; minor differences such as 16.1 vs 16.4 are fine.

`pg_dump` 14 and older print the same two lines in the opposite order, without `detail:`.

Check both sides:

```bash
pg_dump --version
psql "postgresql://user@host/db" -c "SHOW server_version;"
which -a pg_dump          # there may be several installed
```

## Fix 1: install a newer client on Debian/Ubuntu

The distro repositories ship one major version. The PostgreSQL project's own apt repository (PGDG) has all supported versions. Set it up with the helper script from the `postgresql-common` package:

```bash
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
sudo apt install -y postgresql-client-16
```

Debian/Ubuntu installs each version side by side under `/usr/lib/postgresql/<version>/bin/`. The `pg_dump` on your PATH is a wrapper that picks a version; to be sure, call the right binary directly:

```bash
/usr/lib/postgresql/16/bin/pg_dump -h host -U user -d db -Fc -f db.dump
```

## Fix 2: macOS with Homebrew

```bash
brew install postgresql@16
echo 'export PATH="$(brew --prefix postgresql@16)/bin:$PATH"' >> ~/.zshrc
exec zsh
pg_dump --version
```

Versioned formulae are keg-only, so the PATH line is required. If you use Postgres.app, its bundled binaries match the app's version; use the binaries from the version you need.

## Fix 3: run pg_dump from Docker (no install)

The official image contains matching client tools:

```bash
docker run --rm postgres:16 \
  pg_dump "postgresql://user:password@db.example.com:5432/mydb" > mydb.sql
```

For a database on your own machine, use `--network host` (Linux) or `host.docker.internal` as host (Docker Desktop). For custom-format dumps, mount a directory: `-v "$PWD":/backup` and add `-Fc -f /backup/mydb.dump`.

If the database itself runs in a container, exec into it; it always has the matching version:

```bash
docker exec -t my-postgres pg_dump -U postgres mydb > mydb.sql
```

## Fix 4: CI pipelines

In GitHub Actions or other CI, the runner image's client may lag behind. Install the matching `postgresql-client-<N>` as in Fix 1, or run the dump step in a `postgres:<N>` container.

## Restoring: the same rule applies

`pg_restore` must also be at least as new as the version of `pg_dump` that wrote a custom/directory-format archive, otherwise it fails with `unsupported version (1.15) in file header` or similar. Plain SQL dumps (`.sql`) can be loaded with `psql` of any version, though SQL from a newer server may use syntax an older server doesn't accept.

Don't try to work around the check: dumping a newer server with an old `pg_dump` would produce an incomplete or broken dump.
