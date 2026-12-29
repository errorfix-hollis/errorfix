---
error: "PHP Fatal error: Allowed memory size of 134217728 bytes exhausted"
error_full: |
  PHP Fatal error:  Allowed memory size of 134217728 bytes exhausted (tried to allocate 2097152 bytes) in /var/www/html/index.php on line 42
cat: web
description: "A PHP script needed more memory than memory_limit allows (134217728 bytes is 128 MB). Raise memory_limit if the job really needs it, or process the data in smaller pieces."
tldr: "For a command, run `php -d memory_limit=512M script.php`. For a website, set `memory_limit = 256M` in the `php.ini` shown by `phpinfo()` and restart PHP-FPM or Apache. If the limit is already high, look for an endless loop or code that loads a whole file or table at once."
keywords: php fatal error allowed memory size of 134217728 bytes exhausted tried to allocate memory_limit php.ini wordpress wp_memory_limit composer ini_set 268435456 536870912
related: [web-500-internal-server-error, node-javascript-heap-out-of-memory, linux-out-of-memory-killed-process]
---
## What it means

Each PHP script has a memory limit so that one bad request can't use up the whole server. The number in the message is that limit in bytes:

| Bytes | Limit |
|---|---|
| 67108864 | 64M |
| 134217728 | 128M (PHP's default) |
| 268435456 | 256M |
| 536870912 | 512M |

The file and line show where memory ran out, which isn't always the code that used most of it.

## Fix 1: raise the limit for one command

```bash
php -d memory_limit=512M script.php
```

`-1` means no limit. That's acceptable for a one-off command on your own machine, but not for a website.

For Composer, use its own variable:

```bash
COMPOSER_MEMORY_LIMIT=-1 composer install
```

## Fix 2: raise it for the website

The command line and the web server often use different `php.ini` files, so changing the wrong one has no effect. For the command line:

```bash
php --ini
php -r 'echo ini_get("memory_limit"), PHP_EOL;'
```

For the website, open a temporary page containing `<?php phpinfo();` and look at `Loaded Configuration File` and `memory_limit`. Delete the page afterwards, because it reveals details about your server.

Edit that file:

```ini
memory_limit = 256M
```

Write `256M`, not `256MB`. PHP reads `256MB` as 256 bytes and prints a warning. Restart PHP-FPM or Apache afterwards.

If you still see the old value, something overrides it. Check the PHP-FPM pool configuration for a line like this:

```ini
php_admin_value[memory_limit] = 128M
```

A script can also raise its own limit, as long as the server allows it:

```php
ini_set('memory_limit', '256M');
```

## Fix 3: WordPress

In `wp-config.php`, above the line that loads `wp-settings.php`:

```php
define( 'WP_MEMORY_LIMIT', '256M' );
define( 'WP_MAX_MEMORY_LIMIT', '256M' );
```

The second one applies to the admin area. Some hosts don't allow scripts to raise the limit; then you need to change it in the hosting panel or ask support. If the error started after you installed a plugin, deactivate that plugin first.

## Fix 4: load less at once

If raising the limit only delays the error, the script is keeping too much in memory.

Read files line by line instead of using `file()` or `file_get_contents()`:

```php
function lines($path) {
    $h = fopen($path, 'r');
    while (($line = fgets($h)) !== false) {
        yield $line;
    }
    fclose($h);
}

foreach (lines('big.csv') as $line) {
    // handle one line
}
```

We tried both on a 50 MB file: `file()` failed with a 32 MB limit, while this loop read every line and peaked at 2 MB.

For databases, select only the columns you need and fetch in batches with `LIMIT`, rather than loading the whole table into an array.

## Fix 5: find an endless loop

If even 1 GB isn't enough, suspect a loop that keeps adding to an array, or a function that calls itself without stopping. Print the usage at a few points to see where it grows:

```php
error_log(round(memory_get_usage() / 1048576) . ' MB at line ' . __LINE__);
```

`memory_get_peak_usage()` gives the highest value so far.
