---
error: "Warning: Cannot modify header information - headers already sent by"
error_full: |
  Warning: Cannot modify header information - headers already sent by (output started at /var/www/html/config.php:12) in /var/www/html/login.php on line 25
  Warning: session_start(): Session cannot be started after headers have already been sent
cat: web
description: "PHP already sent part of the page, so header(), setcookie() or session_start() can't add headers anymore. Go to the file and line after \"output started at\" and remove or move the output there."
tldr: "Open the file and line shown after `output started at`: that's the cause, not the line with `header()`. Remove the output there (often a blank line outside the PHP tags, an `echo` or a BOM), or move your `header()`, `setcookie()` and `session_start()` calls above all output."
keywords: php warning cannot modify header information headers already sent by output started at session_start session cannot be started setcookie redirect location bom output_buffering ob_start
related: [web-500-internal-server-error, web-err-too-many-redirects, web-419-page-expired]
---
## What it means

HTTP headers go out before the page content. When PHP sends the first character of content, the headers go with it and can't be changed. A later redirect, cookie or session start fails with this warning.

The message contains two locations:

```
headers already sent by (output started at /var/www/html/config.php:12)
in /var/www/html/login.php on line 25
```

- `config.php:12` is where the output began. **Fix this one.**
- `login.php` line 25 is only where `header()` was called.

## Cause 1: HTML or echo before header()

```php
<h1>Login</h1>
<?php
if ($ok) {
    header('Location: /dashboard.php');   // too late
}
```

Handle the logic first and print the page afterwards:

```php
<?php
session_start();
if ($ok) {
    header('Location: /dashboard.php');
    exit;
}
?>
<h1>Login</h1>
```

Always write `exit` after a redirect, or the rest of the script keeps running.

## Cause 2: a blank line outside the PHP tags

A blank line or space before `<?php` is output. So are extra blank lines after a closing `?>`, which is easy to miss in an included file. If the message points to the last lines of a config or functions file, this is why.

In files that contain only PHP, leave out the closing `?>` completely. That makes the problem impossible at the end of the file.

## Cause 3: a BOM at the start of the file

If the message says line 1 and you can't see anything there, the file may begin with an invisible UTF-8 byte order mark. Find such files (bash or zsh, Linux and macOS):

```bash
grep -rl $'^\xEF\xBB\xBF' --include='*.php' .
```

Remove the three bytes:

```bash
tail -c +4 config.php > config.fixed.php
```

Check the new file and replace the original. Then save it as UTF-8 without BOM in your editor, so it doesn't come back.

## Cause 4: another warning was printed first

```
Warning: Undefined variable $user in /var/www/html/login.php on line 3
Warning: Cannot modify header information - headers already sent by (output started at /var/www/html/login.php:3)
```

The first warning is itself output. Fix that one and the second disappears. On a live site, errors should go to a log rather than the page. In `php.ini`:

```ini
display_errors = Off
log_errors = On
```

## Cause 5: it works locally but not on the server

This is often down to `output_buffering`. With buffering on, PHP holds back the first part of the output, so small mistakes go unnoticed. PHP's sample `php.ini` files set it to `4096`; without a `php.ini` it's off. Compare both machines on a page that calls `phpinfo()`.

Don't rely on the setting. Fix the output, since the warning can return as soon as a page prints more than the buffer holds.

## Finding hidden output

To see where output started, put this just before the failing call:

```php
if (headers_sent($file, $line)) {
    die("Output started in $file on line $line");
}
```

## Quick workaround

If you can't restructure old code right away, start a buffer in the very first line of the entry script:

```php
<?php
ob_start();
```

PHP then keeps the output until the script ends, and headers can still be set. It doesn't help if there's a BOM or a blank line before `<?php` in that same file.
