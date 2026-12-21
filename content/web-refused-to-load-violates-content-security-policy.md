---
error: "Refused to load the script because it violates the following Content Security Policy directive"
error_full: |
  Refused to load the script 'https://cdn.example.com/lib.js' because it violates the following Content Security Policy directive: "script-src 'self'". Note that 'script-src-elem' was not explicitly set, so 'script-src' is used as a fallback.
  Refused to execute inline script because it violates the following Content Security Policy directive: "script-src 'self'". Either the 'unsafe-inline' keyword, a hash ('sha256-...'), or a nonce ('nonce-...') is required to enable inline execution.
cat: web
description: "The page sends a Content-Security-Policy (header or `<meta>` tag) that does not allow this script, style, image, font, frame or connection source, so the browser blocked it."
tldr: "Find where the policy comes from (DevTools > Network > the document > Response Headers > `Content-Security-Policy`, or a `<meta http-equiv>` tag). Add the blocked origin to the directive named in the message, e.g. `script-src 'self' https://cdn.example.com`; for `fetch`/XHR/WebSocket add it to `connect-src`. Replace inline scripts/handlers with external files, or allow them with a nonce or hash instead of `'unsafe-inline'`."
keywords: refused to load the script violates the following content security policy directive script-src connect-src style-src img-src default-src unsafe-inline unsafe-eval nonce hash csp header meta helmet nginx add_header chrome extension
related: [web-cors-no-access-control-allow-origin, web-mixed-content-blocked, web-refused-to-execute-script-mime-type-text-html]
---
## What it means

A Content Security Policy (CSP) is an allowlist the server sends to the browser. Each directive covers one kind of resource:

| Directive | Controls |
|---|---|
| `script-src` | `<script>` files, inline scripts, `eval` |
| `style-src` | stylesheets and inline `style` |
| `img-src`, `font-src`, `media-src` | images, fonts, audio/video |
| `connect-src` | `fetch`, XHR, WebSocket, EventSource |
| `frame-src` | iframes you embed |
| `default-src` | fallback for any directive that isn't set |

The console message names the directive that blocked the resource. That's the one to change. This is a browser security feature, not a CORS error: the server you're loading *from* is irrelevant; the page's own policy decides.

## Step 1: find where the policy is set

In DevTools, open **Network**, click the HTML document request and look in **Response Headers** for `Content-Security-Policy`. Also search the HTML for `<meta http-equiv="Content-Security-Policy">`. Typical sources:

- web server config (`add_header Content-Security-Policy ...` in nginx, `Header set ...` in Apache),
- app middleware (Helmet in Express, Django CSP, Spring Security),
- framework/hosting config (`next.config.js` headers, `_headers` on Netlify/Cloudflare Pages, `vercel.json`).

If the header and a meta tag are both present, the browser enforces both, so a resource must pass each.

## Fix 1: allow the external origin

Add the exact origin to the directive from the message:

```
Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.example.com; connect-src 'self' https://api.example.com wss://ws.example.com; img-src 'self' data: https:
```

nginx:

```nginx
add_header Content-Security-Policy "default-src 'self'; script-src 'self' https://cdn.example.com; connect-src 'self' https://api.example.com" always;
```

Express with Helmet:

```js
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'", "https://cdn.example.com"],
    connectSrc: ["'self'", "https://api.example.com"],
  },
}));
```

Keywords like `'self'`, `'none'` and `'unsafe-inline'` must keep their single quotes; hosts must not have them.

## Fix 2: inline scripts and event handlers

`Refused to execute inline script` covers `<script>...</script>` blocks and attributes like `onclick="..."`. Best fix: move the code into a `.js` file and attach handlers with `addEventListener`. If inline code must stay, use a per-response random nonce:

```html
<script nonce="r4nd0mV4lue">initApp();</script>
```

```
Content-Security-Policy: script-src 'self' 'nonce-r4nd0mV4lue'
```

Generate a new nonce for each response, server-side. For static inline code you can allow its hash instead; Chrome's error message prints the exact `'sha256-...'` value to add. Avoid `'unsafe-inline'`: it disables most of CSP's XSS protection.

## Fix 3: `eval` and `new Function`

`Refused to evaluate a string as JavaScript because 'unsafe-eval' is not an allowed source` comes from code using `eval`, `new Function` or string arguments to `setTimeout`. Some template compilers and dev builds (for example webpack's `eval` source maps) do this. Use a production build or a source-map setting that doesn't use eval, rather than adding `'unsafe-eval'`.

## Cause 4: browser extensions

Errors mentioning `chrome-extension://` or `moz-extension://` scripts are extensions injecting code into a page with a strict CSP. They aren't your site's problem; test in a private window without extensions.

## Rolling out safely

Test a new policy without breaking the site using the `Content-Security-Policy-Report-Only` header: the browser logs violations but doesn't block anything.
