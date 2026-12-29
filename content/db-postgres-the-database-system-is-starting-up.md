---
error: "FATAL: the database system is starting up"
error_full: |
  psql: error: connection to server at "localhost" (127.0.0.1), port 5432 failed: FATAL:  the database system is starting up
cat: database
description: "PostgreSQL is running but not yet accepting connections: it is still replaying WAL after a restart or crash, or it is a standby that doesn't allow read queries. Usually you just have to wait, or make clients wait for readiness."
tldr: "Wait and retry; check progress in the server log (`docker logs <container>` or `journalctl -u postgresql`). Make clients wait with `pg_isready -h localhost -p 5432` or a Docker Compose healthcheck plus `depends_on: condition: service_healthy`. If it never finishes, read the log for the real error (missing WAL, full disk, crash loop). On a standby, set `hot_standby = on` to allow read-only connections."
keywords: postgres fatal the database system is starting up 57P03 pg_isready docker compose healthcheck depends_on service_healthy crash recovery wal redo hot_standby replica standby
related: [db-postgres-database-system-is-in-recovery-mode, db-postgres-connection-refused, db-postgres-canceling-statement-due-to-conflict-with-recovery]
---
## What it means

The postmaster process is up and listening, so you don't get "connection refused", but the database is not consistent yet. Until startup finishes, every new connection is rejected with SQLSTATE `57P03` (`cannot_connect_now`) and this message.

Startup takes noticeable time when PostgreSQL has to replay WAL: after a crash, an OOM kill, `pg_ctl stop -m immediate`, a power loss, or restoring a base backup. On a large or busy database, that can take minutes.

Check the state from the shell:

```bash
pg_isready -h localhost -p 5432
# localhost:5432 - rejecting connections   (exit code 1) -> still starting
# localhost:5432 - accepting connections   (exit code 0) -> ready
```

## Cause 1: the client connected too early (Docker, CI, app startup)

The most common case: the app container starts at the same moment as the database container, and the official `postgres` image also restarts the server once after running init scripts on first boot. Make the app wait for readiness:

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d postgres"]
      interval: 2s
      timeout: 5s
      retries: 30
  app:
    build: .
    depends_on:
      db:
        condition: service_healthy
```

In scripts:

```bash
until pg_isready -h db -p 5432; do sleep 1; done
```

Also give your application a connection retry with backoff instead of failing on the first attempt.

## Cause 2: crash recovery is still running

Look at the log to see what's happening:

```bash
docker logs -f <postgres-container>
sudo journalctl -u postgresql -f
# or the file in log_directory, e.g. /var/log/postgresql/
```

Lines like `database system was interrupted; last known up at ...`, `redo starts at ...` mean it is replaying WAL. Let it finish; don't kill it repeatedly, which only restarts recovery. When you see `database system is ready to accept connections`, clients can connect.

## Cause 3: it never finishes (crash loop)

If the message lasts forever, the server is probably restarting over and over. Look for the real error in the log, for example:

- `No space left on device`: free disk space on the data/WAL volume.
- `could not locate a valid checkpoint record` or missing WAL files: storage corruption or a deleted `pg_wal` file. Restore from backup; `pg_resetwal` is a last resort that can lose data.
- The process is killed by the kernel OOM killer during recovery: give the container/VM more memory.
- In Kubernetes, a liveness probe that kills the pod before recovery finishes. Use a `startupProbe` with a generous `failureThreshold`.

## Cause 4: you connected to a standby without hot standby

A streaming replica with `hot_standby = off` stays in recovery and rejects all connections. PostgreSQL 13 and older use this message. PostgreSQL 14 and newer say `the database system is not accepting connections` with `DETAIL: Hot standby mode is disabled.` To allow read-only queries on the replica:

```ini
# postgresql.conf on the standby
hot_standby = on
```

Restart the standby. `hot_standby` is `on` by default since PostgreSQL 10, so check whether someone turned it off. If you meant to write, connect to the primary instead.
