---
error: "419 Page Expired"
error_full: |
  419
  PAGE EXPIRED
  POST http://localhost:8000/login 419 (unknown status)
  CSRF token mismatch.
cat: web
description: "Laravel rejected a POST/PUT/PATCH/DELETE request because the CSRF token was missing or didn't match the session. 419 is not a standard HTTP status; it's Laravel's response for a TokenMismatchException."
tldr: "Add `@csrf` inside every Blade `<form method=\"POST\">`. For AJAX, put `<meta name=\"csrf-token\" content=\"{{ csrf_token() }}\">` in the layout and send it as the `X-CSRF-TOKEN` header. If the token is there, the session isn't persisting: check `SESSION_DOMAIN`, `SESSION_SECURE_COOKIE` (must be false on plain http), that `storage/framework/sessions` is writable, then run `php artisan config:clear`."
keywords: laravel 419 page expired csrf token mismatch tokenmismatchexception @csrf csrf_token x-csrf-token axios ajax fetch session expired session_domain session_secure_cookie storage permissions sanctum validatecsrftokens except
related: [web-403-forbidden, web-400-bad-request, web-401-unauthorized]
---
## What it means

Laravel's CSRF middleware checks every state-changing request (POST, PUT, PATCH, DELETE) for a token that matches the one stored in the user's session. If the token is missing, wrong, or the session it belongs to no longer exists, Laravel throws `TokenMismatchException` and renders **419 Page Expired** (`CSRF token mismatch.` for JSON requests).

So there are two families of causes: the request doesn't carry the token, or the session doesn't survive between page load and submit. See the [HTTP status codes reference](/tools/http-status-codes/) for how 419 compares to standard codes.

## Cause 1: the form has no token

```blade
<form method="POST" action="/profile">
    @csrf
    <input name="name">
    <button>Save</button>
</form>
```

`@csrf` outputs a hidden `_token` input. For PUT/PATCH/DELETE add `@method('PUT')` as well.

## Cause 2: AJAX / fetch / axios without the header

Put the token in the layout `<head>`:

```blade
<meta name="csrf-token" content="{{ csrf_token() }}">
```

Send it with each request:

```js
fetch("/profile", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-CSRF-TOKEN": document.querySelector('meta[name="csrf-token"]').content,
  },
  body: JSON.stringify({ name: "Ann" }),
});
```

Laravel also sets an `XSRF-TOKEN` cookie, and axios automatically sends it back as the `X-XSRF-TOKEN` header for same-origin requests, so axios usually works without extra code. `fetch` and jQuery don't do this; set the header yourself as above.

## Cause 3: the session expired or was replaced

The token is tied to the session. It stops matching when:

- the page was open longer than `SESSION_LIFETIME` (minutes, in `.env`/`config/session.php`),
- the user logged out/in in another tab (session regenerated),
- you cleared sessions or changed `APP_KEY`.

Refreshing the page gets a new token. For long-lived forms, increase `SESSION_LIFETIME` or refresh the token periodically.

## Cause 4: the session cookie isn't being saved

If *every* submit fails, even right after loading the page, the browser probably isn't keeping the session cookie. Check in DevTools → Application → Cookies whether `laravel_session` (or your `SESSION_COOKIE` name) is set, and check `.env`:

```dotenv
SESSION_DRIVER=file
SESSION_DOMAIN=null          # or your exact domain; a wrong value drops the cookie
SESSION_SECURE_COOKIE=false  # true only if the site is served over https
```

Then:

```bash
php artisan config:clear
php artisan cache:clear
```

With `SESSION_DRIVER=file`, the web server user must be able to write `storage/framework/sessions`:

```bash
sudo chown -R www-data:www-data storage bootstrap/cache
sudo chmod -R ug+rwX storage bootstrap/cache
```

With `SESSION_DRIVER=database`, the `sessions` table must exist (`php artisan session:table` on older versions, then `php artisan migrate`).

Behind a load balancer with several servers, use a shared session store (database or Redis); file sessions on one server aren't visible to the others.

## Cause 5: an endpoint that shouldn't use CSRF (webhooks)

External services (Stripe, GitHub webhooks) can't send your CSRF token. Exclude those routes. In Laravel 11+, in `bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->validateCsrfTokens(except: [
        'stripe/*',
    ]);
})
```

In Laravel 10 and earlier, add the paths to `$except` in `app/Http/Middleware/VerifyCsrfToken.php`. Don't exclude normal browser forms; that removes CSRF protection.

## SPA with Sanctum

For a separate frontend using Sanctum cookie auth, first call `GET /sanctum/csrf-cookie`, send requests with credentials (`withCredentials: true` in axios), and make sure the frontend domain is listed in `SANCTUM_STATEFUL_DOMAINS`.
