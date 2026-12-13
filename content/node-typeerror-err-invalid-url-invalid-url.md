---
error: "TypeError [ERR_INVALID_URL]: Invalid URL"
error_full: |
  TypeError: Invalid URL
      at new URL (node:internal/url)
    code: 'ERR_INVALID_URL',
    input: '/api/users'
  TypeError: Failed to parse URL from /api/users
cat: npm
description: "new URL() (or fetch in Node) was given a string that isn't an absolute URL: a relative path without a base, an undefined environment variable, a missing scheme, or a connection string with unescaped special characters."
tldr: "Check the `input` field of the error. Pass an absolute URL with a scheme (`https://example.com/api/users`) or give a base: `new URL('/api/users', 'http://localhost:3000')`. If `input` is `'undefined'`, the env var isn't set. URL-encode passwords in connection strings with `encodeURIComponent()`."
keywords: node typeerror err_invalid_url invalid url new URL input undefined fetch failed to parse url relative url base env variable database_url encodeURIComponent nextjs server
related: [node-typeerror-fetch-failed, node-err-invalid-arg-type-path-must-be-of-type-string, js-referenceerror-process-is-not-defined]
---
## What it means

The WHATWG `URL` parser rejected the string. In Node the error object has an `input` property showing exactly what was passed — read it first, it usually reveals the problem at a glance:

```js
try {
  new URL(value);
} catch (e) {
  console.log(e.code, JSON.stringify(e.input));
}
```

`fetch()` in Node uses the same parser, so a bad URL there shows up as `TypeError: Failed to parse URL from ...` with an `ERR_INVALID_URL` cause.

## Cause 1: relative URL without a base

In the browser, `fetch('/api/users')` is resolved against the page's address. In Node (server code, scripts, tests, Next.js server components, SSR) there is no page, so a relative URL is invalid:

```js
fetch('/api/users');                          // TypeError in Node
new URL('/api/users');                        // TypeError: Invalid URL
```

Give it an absolute URL or a base:

```js
const BASE = process.env.API_BASE_URL ?? 'http://localhost:3000';
fetch(new URL('/api/users', BASE));
```

In server-side framework code, prefer calling your data function directly rather than fetching your own API over HTTP.

## Cause 2: `input: 'undefined'` — missing environment variable

```js
new URL(process.env.DATABASE_URL);   // input: 'undefined'
```

The variable isn't set in this environment (missing `.env`, not loaded, wrong name, or not configured on the hosting platform). Fail with a clear message:

```js
const raw = process.env.DATABASE_URL;
if (!raw) throw new Error('DATABASE_URL is not set');
const url = new URL(raw);
```

If you rely on a `.env` file, make sure it's loaded (`node --env-file=.env app.js` on newer Node versions, or `import 'dotenv/config'`).

## Cause 3: missing scheme

`example.com/api` and `www.example.com` are not absolute URLs. Add the scheme:

```js
new URL('https://example.com/api');
```

Note that `localhost:3000` does *not* throw — it's parsed as scheme `localhost:` — but it won't work as an HTTP URL either. Always write `http://localhost:3000`.

## Cause 4: special characters in a connection string

Database and Redis URLs embed credentials: `postgres://user:password@host:5432/db`. If the password contains `@`, `/`, `#`, `?` or `:` the parser can split the URL in the wrong place (e.g. treat part of the password as the port), producing `Invalid URL` or connecting to the wrong host. Percent-encode the user and password:

```js
const pass = encodeURIComponent(process.env.DB_PASSWORD);
const url = `postgres://app:${pass}@db.internal:5432/shop`;
```

Use the [URL encoder](/tools/url-encode-decode/) to encode a value by hand for a `.env` file.

## Cause 5: stray whitespace or quotes

Values copied into `.env` files or CI secrets sometimes include quotes, a space, or a trailing newline. `JSON.stringify(e.input)` makes them visible. Trim the value, and remove literal quotes from secrets stored in CI settings.

## Validating user input

When the URL comes from users, don't let the exception escape. On recent Node versions `URL.canParse(str)` returns a boolean; on any version, wrap `new URL(str)` in `try/catch` and return a 400 to the client.
