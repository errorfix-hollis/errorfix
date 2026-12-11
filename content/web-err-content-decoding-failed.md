---
error: "ERR_CONTENT_DECODING_FAILED"
error_full: |
  This site can't be reached
  The webpage at https://example.com/ might be temporarily down or it may have moved permanently to a new web address.
  ERR_CONTENT_DECODING_FAILED
cat: web
description: "The response said it was compressed (Content-Encoding gzip, br or deflate) but the browser could not decompress the body. Usually the body was compressed twice, or not at all, while the header still claims gzip."
tldr: "Compare header and body: `curl -s -D - -o body.bin -H 'Accept-Encoding: gzip' URL` then `file body.bin`. Make sure exactly one layer compresses the response: disable either PHP `zlib.output_compression`/`ob_gzhandler`, app-level compression middleware, or the proxy's gzip, and never set `Content-Encoding` by hand on uncompressed data."
keywords: chrome err_content_decoding_failed content-encoding gzip br brotli deflate double compression php zlib.output_compression ob_gzhandler nginx gzip proxy compression middleware express compression precompressed gz
related: [web-err-empty-response, web-err-http2-protocol-error, web-err-incomplete-chunked-encoding]
---
## What it means

When a browser sends `Accept-Encoding: gzip, deflate, br`, the server may compress the response and say so with a header like `Content-Encoding: gzip`. The browser then decompresses the body. If the bytes are not valid gzip/brotli/deflate, Chrome gives up with `ERR_CONTENT_DECODING_FAILED` (Firefox shows *Content Encoding Error*).

So the problem is on the server side (or a proxy in between), not in the browser.

## Diagnose with curl

curl doesn't decompress unless you ask it to, so you can see the raw body:

```bash
curl -s -D - -o body.bin -H 'Accept-Encoding: gzip' https://example.com/
file body.bin
```

- Header `Content-Encoding: gzip` but `file` says *HTML document* or *ASCII text* → header without compression.
- `gunzip -c body.bin | file -` still says *gzip compressed data* → compressed twice.
- `curl --compressed -v https://example.com/ -o /dev/null` reports an error decoding → same fault curl can see.

Repeat with `-H 'Accept-Encoding: br'` if the site uses brotli.

## Cause 1: double compression (PHP)

Classic PHP case: `zlib.output_compression = On` in `php.ini` *and* the code calls `ob_start('ob_gzhandler')`, or PHP compresses and a plugin compresses again. Use one:

```ini
; php.ini
zlib.output_compression = Off
```

and remove `ob_start("ob_gzhandler")`, or keep PHP's and turn off the plugin/server compression. In WordPress, caching or "speed" plugins with a GZIP option are frequent culprits.

## Cause 2: app and proxy both compress

Node `compression()` middleware, Django `GZipMiddleware` or Spring `server.compression.enabled` plus nginx/Apache/CDN compression usually works, because nginx's gzip skips responses that already have `Content-Encoding`. Problems appear when something strips or rewrites headers in between (e.g. a proxy that removes `Content-Encoding` but forwards the compressed bytes, or a custom proxy that decompresses but keeps the header). Simplest fix: compress in one place only, typically the outermost proxy.

## Cause 3: header set manually on plain data

Code like this breaks every browser:

```js
res.setHeader('Content-Encoding', 'gzip');
res.end(html);            // html is not gzipped
```

Only set `Content-Encoding` when you actually send compressed bytes, e.g. a precompressed `app.js.gz`. Equally, if you serve `.gz` files directly, make sure the server isn't serving them *without* the header for the `.js` URL and *with* it for the `.gz` one in a mismatched way. In nginx, `gzip_static on;` handles this correctly.

## Cause 4: wrong Content-Length or truncated body

A compressed body that is cut off (wrong `Content-Length` after a filter changed the body, a crashed upstream) can't be decoded either. Check the server error log for crashes, and don't hard-code `Content-Length` when a later layer compresses the output. A cut-off chunked response shows up as [ERR_INCOMPLETE_CHUNKED_ENCODING](/web/web-err-incomplete-chunked-encoding/) instead.

## Cause 5: local proxy or antivirus

If only one machine is affected, a security product that scans HTTP traffic, or a corporate proxy, may be mangling the body. Test from another network or with the HTTPS scanning feature disabled.
