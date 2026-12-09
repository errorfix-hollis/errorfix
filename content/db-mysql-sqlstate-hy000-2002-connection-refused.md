---
error: "SQLSTATE[HY000] [2002] Connection refused"
error_full: |
  SQLSTATE[HY000] [2002] Connection refused (Connection: mysql, SQL: select * from `users` where `email` = ? limit 1)
  PDOException: SQLSTATE[HY000] [2002] No such file or directory
cat: database
description: "PHP (PDO, Laravel, Symfony, WordPress) couldn't reach the MySQL server: nothing is listening on the host and port in your config, or the host is wrong for where PHP runs, such as 127.0.0.1 inside a Docker container."
tldr: "Check `DB_HOST` and `DB_PORT` in `.env`. In Docker/Laravel Sail use the service name (`DB_HOST=mysql`), not `127.0.0.1`. Make sure MySQL is running (`sudo systemctl status mysql` or `docker compose ps`). After editing `.env`, run `php artisan config:clear`. For `No such file or directory`, use `DB_HOST=127.0.0.1` instead of `localhost`."
keywords: sqlstate hy000 2002 connection refused laravel pdo mysql no such file or directory php artisan migrate db_host 127.0.0.1 localhost docker sail mariadb config clear
related: [db-mysql-error-2003-cant-connect-to-mysql-server, db-mysql-cant-connect-to-local-mysql-server-through-socket, db-mysql-access-denied-for-user-root-localhost]
---
## What it means

`2002` is the MySQL client error for "can't connect". PHP's PDO reports it as `SQLSTATE[HY000] [2002]` plus the operating system's reason:

- **`Connection refused`**: TCP connection to `DB_HOST:DB_PORT` was rejected. Nothing listens there.
- **`No such file or directory`**: PHP tried a Unix socket (because the host was `localhost`) and the socket file doesn't exist at the configured path.
- **`Connection timed out`**: the host is unreachable (firewall, wrong IP, security group).

Credentials are not checked yet. A wrong password gives `[1045] Access denied` instead.

## Cause 1: wrong host inside Docker / Laravel Sail

Inside a container, `127.0.0.1` is the container itself, not the MySQL container.

```env
# .env for Sail or docker compose
DB_HOST=mysql        # the service name from docker-compose.yml
DB_PORT=3306         # the container port, not the published host port
```

If PHP runs on the host and MySQL in Docker, it's the other way round: `DB_HOST=127.0.0.1` and the *published* port (`ports: "3307:3306"` → `DB_PORT=3307`).

Also, `php artisan migrate` run on the host uses the same `.env` as the app in the container. Run it inside: `./vendor/bin/sail artisan migrate` or `docker compose exec app php artisan migrate`.

## Cause 2: MySQL isn't running or is still starting

```bash
sudo systemctl status mysql        # or mariadb
sudo ss -ltnp | grep 3306
docker compose ps
docker compose logs mysql
```

Start it (`sudo systemctl start mysql`). In Docker Compose, the app container often starts before MySQL accepts connections; add a healthcheck and `depends_on: condition: service_healthy`, or retry on startup.

## Cause 3: cached configuration

Laravel caches config. After changing `.env`, old values stay in effect:

```bash
php artisan config:clear
php artisan cache:clear
```

Never use `config:cache` in local development if you edit `.env` often.

## Cause 4: `localhost` vs `127.0.0.1` (No such file or directory)

With `localhost`, PHP's MySQL driver connects via a Unix socket. If MySQL's socket is somewhere other than PHP's default (`pdo_mysql.default_socket` in `php.ini`), you get `No such file or directory`.

**Fix:** use `DB_HOST=127.0.0.1` to force TCP, or set the socket explicitly. Find MySQL's socket with:

```sql
SHOW VARIABLES LIKE 'socket';
```

and set `DB_SOCKET=/path/to/mysqld.sock` in Laravel's `.env`. On macOS with MAMP or Homebrew, the socket path often differs from PHP's default.

## Cause 5: MySQL listens on another interface or port

If MySQL is on a remote host and `bind-address = 127.0.0.1` is set in `mysqld.cnf`, remote connections are refused. Set `bind-address = 0.0.0.0` (or the server's private IP), restart MySQL, and open port 3306 in the firewall only for the app servers. Check the port with `SHOW VARIABLES LIKE 'port';`.

Test outside PHP to separate PHP problems from network ones:

```bash
mysql -h 127.0.0.1 -P 3306 -u laravel -p
```
