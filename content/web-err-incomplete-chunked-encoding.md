---
error: "net::ERR_INCOMPLETE_CHUNKED_ENCODING"
error_full: |
  GET https://example.com/api/report net::ERR_INCOMPLETE_CHUNKED_ENCODING 200 (OK)
cat: web
description: "The server started a chunked HTTP response (status 200 already sent) but the connection closed before the final zero-length chunk. Something on the server or a proxy cut the response off mid-stream."
tldr: "Check the server and proxy error logs at the time of the request: look for a crash, a timeout (PHP max_execution_time, nginx proxy_read_timeout), or nginx failing to write proxy temp files (permission denied / disk full under /var/lib/nginx). Fix that cause; if only one PC is affected, test with antivirus web scanning disabled."
keywords: chrome net err_incomplete_chunked_encoding 200 ok transfer-encoding chunked response cut off nginx proxy_buffering proxy_temp permission denied disk full proxy_read_timeout php max_execution_time streaming sse antivirus
related: [web-err-empty-response, web-nginx-upstream-timed-out-110-connection-timed-out, web-err-content-decoding-failed]
---
## What it means

With `Transfer-Encoding: chunked`, the server sends the body in pieces and signals the end with a zero-length chunk. Chrome reports `ERR_INCOMPLETE_CHUNKED_ENCODING` when the connection ends before that last chunk arrives. Because the headers (and often part of the body) were already sent, DevTools may show **200 OK** next to the error, and the page or JSON is truncated.

The fault is almost never in the browser. Something between your app and the browser stopped sending.

Reproduce outside the browser:

```bash
curl -v -o /dev/null https://example.com/api/report
# curl: (18) transfer closed with outstanding read data remaining
```

## Cause 1: the app crashed or threw mid-response

If an exception happens after the response has started streaming (e.g. while rendering a template, iterating a database cursor or generating a large CSV), the server can't change the status anymore and just closes the connection. Check the application log for errors at that timestamp. In PHP look for `Allowed memory size exhausted` or fatal errors; in Node, unhandled errors in a stream pipeline.

For Node streams, use `pipeline` so errors are handled and the response is ended properly:

```js
const { pipeline } = require('node:stream/promises');
try {
  await pipeline(source, res);
} catch (err) {
  console.error('stream failed', err);
}
```

## Cause 2: a timeout killed the request

Long responses can be cut off by:

- PHP `max_execution_time` (or `set_time_limit`)
- nginx `proxy_read_timeout` / `fastcgi_read_timeout` (default 60s) between two chunks
- a load balancer idle timeout (e.g. cloud LBs default to around 60s)

Raise the specific timeout or, better, make the response faster (pagination, background jobs). For server-sent events or long polling, send periodic data or comments so the connection doesn't go idle.

```nginx
location /api/ {
    proxy_pass http://app;
    proxy_read_timeout 300s;
}
```

## Cause 3: nginx cannot buffer the upstream response

With `proxy_buffering on` (default), nginx writes large upstream responses to temporary files. If it can't, it truncates the response. The nginx error log shows something like:

```
open() "/var/lib/nginx/proxy/1/00/0000000001" failed (13: Permission denied) while reading upstream
```

or a write error because the disk is full. Fix ownership of the temp directory for the nginx worker user, free disk space, then reload:

```bash
sudo tail -n 50 /var/log/nginx/error.log
df -h /var/lib/nginx
sudo chown -R www-data:www-data /var/lib/nginx    # user from the 'user' directive in nginx.conf
sudo systemctl reload nginx
```

(The temp path varies: `/var/lib/nginx`, `/var/cache/nginx` or under the nginx prefix.)

## Cause 4: wrong Content-Length combined with streaming

If the app sets a `Content-Length` that doesn't match the body, or a middleware changes the body after headers are sent, proxies and browsers may see an early end. Let the framework compute the length, or don't set it for streamed responses.

## Cause 5: antivirus or a proxy on the client

If only one computer or one network sees the error, HTTPS/web scanning in antivirus software or a corporate proxy may be cutting the stream. Test from another network or temporarily disable the web-scanning feature.
