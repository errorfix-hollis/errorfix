---
error: "Uncaught SyntaxError: Unexpected token '<'"
error_full: |
  Uncaught SyntaxError: Unexpected token '<' (at main.js:1:1)
  Uncaught SyntaxError: Unexpected token '<' (at bundle.js:1:1)
cat: javascript
description: "The browser asked for a JavaScript file but received HTML (usually your index.html or a 404 page), and the first `<` of `<!DOCTYPE html>` is not valid JavaScript. Less often, JSX was sent to the browser without being compiled."
tldr: "Open DevTools > Network, click the failing .js file and look at the response: if it is HTML, the script URL is wrong. Fix the path (use absolute `/static/js/...` paths, set `base` in Vite or `homepage`/`PUBLIC_URL` in Create React App) and make sure the server does not answer missing assets with index.html."
keywords: uncaught syntaxerror unexpected token < main.js bundle.js 1:1 script html instead of javascript react build homepage vite base path spa fallback nginx jsx babel
related: [js-unexpected-token-in-json, web-nginx-404-not-found-on-refresh-spa-routes, js-failed-to-resolve-module-specifier]
---
## What it means

The error points at line 1, column 1 of a script. The browser downloaded that URL and tried to run it, but the first character was `<`. JavaScript files don't start with `<`; HTML does. So the server returned an HTML page for a `.js` URL.

Confirm it in DevTools: **Network** tab, reload, click the script, open **Response**. If you see `<!DOCTYPE html>` there, the rest of this page applies. (If you get this error from `fetch().then(r => r.json())`, see [Unexpected token '<' ... is not valid JSON](/javascript/js-unexpected-token-in-json/) instead.)

## Cause 1: SPA fallback serves index.html for a missing script

Single-page apps are usually deployed with "serve index.html for any unknown path". If the script path is wrong, the server returns index.html with status 200 instead of a 404, and the browser tries to execute it.

Common reasons the path is wrong:

**Relative script paths on nested routes.** `<script src="main.js">` on `/users/42` requests `/users/main.js`. Use absolute paths:

```html
<script src="/main.js"></script>
```

**App deployed under a sub-path** (e.g. GitHub Pages `https://user.github.io/repo/`). Tell the bundler:

```js
// vite.config.js
export default { base: '/repo/' }
```

```json
// package.json (Create React App)
"homepage": "https://user.github.io/repo"
```

For webpack, set `output.publicPath`.

**Stale index.html after a deploy.** The cached HTML references `main.abc123.js`, but the new deploy only has `main.def456.js`. Serve `index.html` with `Cache-Control: no-cache` and keep hashed assets long-cached.

## Cause 2: server rewrites too much

In nginx, only fall back to index.html when the file does not exist, and let asset requests 404:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}

location /assets/ {
    try_files $uri =404;
}
```

In Express, register `express.static` **before** the catch-all route:

```js
app.use(express.static(path.join(__dirname, 'dist')));
app.get('*', (req, res) => res.sendFile(path.join(__dirname, 'dist', 'index.html')));
```

## Cause 3: the script URL redirects to a login page

If the asset path is behind authentication, the server may redirect to an HTML login page. Check the Network tab for a 302 on the script. Exclude static assets from auth middleware.

## Cause 4: JSX sent to the browser uncompiled

If the Response really is your JavaScript and the `<` is a JSX tag like `<App />`, the file was not compiled. Browsers don't understand JSX. Build with Vite/webpack/Babel, or for quick demos use Babel standalone with `<script type="text/babel">`.

The same thing in Node (`node App.jsx`) gives `SyntaxError: Unexpected token '<'`: run JSX through a bundler or a runner that supports it instead of plain `node`.

## Quick checklist

1. Network tab: which URL, what status, what content type?
2. Open that URL directly in a new tab.
3. Fix the path / base setting, rebuild, redeploy, hard-refresh (`Ctrl+Shift+R`).
