---
error: "Refused to execute script because its MIME type ('text/html') is not executable"
error_full: |
  Refused to execute script from 'https://example.com/static/js/main.js' because its MIME type ('text/html') is not executable, and strict MIME type checking is enabled.
  Failed to load module script: Expected a JavaScript module script but the server responded with a MIME type of "text/html". Strict MIME type checking is enforced for module scripts per HTML spec.
cat: web
description: "The browser requested a JavaScript file but got back an HTML page, almost always a 404 page or the SPA's index.html served by a catch-all fallback. Fix the script URL (base path) or the server routing; the MIME type is just the symptom."
tldr: "Open the script URL directly (or `curl -I <url>`): if it returns HTML, the file isn't where the page thinks. Fix the build's base path (Vite `base: '/subdir/'`, CRA `homepage`, Angular `--base-href`), use absolute asset paths, deploy the asset files, and make sure your SPA fallback doesn't catch `/assets/` or `.js` requests."
keywords: refused to execute script mime type text/html is not executable strict mime type checking failed to load module script expected a javascript module script vite base path spa fallback nginx 404 nosniff
related: [js-uncaught-syntaxerror-unexpected-token-lt, web-nginx-404-not-found-on-refresh-spa-routes, js-failed-to-resolve-module-specifier]
---
## What it means

Browsers check the `Content-Type` of scripts. With `X-Content-Type-Options: nosniff` (classic scripts) and always for `<script type="module">`, a response labeled `text/html` is not run as JavaScript. Stylesheets get a matching error: `Refused to apply style ... because its MIME type ('text/html') is not a supported stylesheet MIME type`.

A real JavaScript file served as `text/html` is rare. Usually the server returned an **HTML page** for that URL: a 404 page, a login redirect, or your app's `index.html`. Without strict checking the same problem shows up as `Uncaught SyntaxError: Unexpected token '<'`.

Check what the URL actually returns:

```bash
curl -sI https://example.com/static/js/main.js | grep -i -E '^(HTTP|content-type)'
curl -s https://example.com/static/js/main.js | head -5
```

Or open DevTools -> Network, click the script and look at Status and Response.

## Cause 1: wrong base path (app deployed in a subfolder)

If the site lives at `https://user.github.io/my-app/` but the HTML references `/assets/index.js`, the browser requests `https://user.github.io/assets/index.js`, which doesn't exist.

Vite (`vite.config.js`):

```js
export default defineConfig({
  base: '/my-app/',
});
```

Create React App (`package.json`):

```json
"homepage": "https://user.github.io/my-app"
```

Angular:

```bash
ng build --base-href /my-app/
```

Rebuild and redeploy after changing it.

## Cause 2: relative script paths on nested routes

`<script src="main.js">` on the page `/users/42` resolves to `/users/main.js`. The SPA fallback answers with `index.html`, hence `text/html`. Use root-relative paths (`/main.js`) or the base path setting above, and check `<base href>` in your HTML.

## Cause 3: the SPA fallback catches asset requests

A catch-all route that returns `index.html` for *every* unknown URL hides missing assets. In nginx, `try_files` serves real files first and only falls back for misses:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

If assets are still answered with HTML, the files aren't in the `root` directory. Check that the build output (`dist/` or `build/`) was fully deployed. In Express, register `express.static` **before** the `*` fallback route.

## Cause 4: stale HTML after a deploy

Hashed filenames (`index-3f2a1c.js`) change on every build. A cached old `index.html` or a service worker still references files that the new deploy deleted, so they 404 to HTML. Hard-reload, unregister the service worker (DevTools -> Application), and avoid long cache lifetimes on `index.html`.

## Cause 5: the server really sends the wrong type

If the response body *is* your JavaScript but the header says `text/html` or `text/plain`, the server's MIME mapping is missing. In nginx make sure `include mime.types;` is in the `http` block; `.mjs` files need `application/javascript` (or `text/javascript`) as well. You can look up status codes with the [HTTP status codes](/tools/http-status-codes/) tool.
