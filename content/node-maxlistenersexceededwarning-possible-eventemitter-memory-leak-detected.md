---
error: "MaxListenersExceededWarning: Possible EventEmitter memory leak detected"
error_full: |
  (node:12345) MaxListenersExceededWarning: Possible EventEmitter memory leak detected. 11 exit listeners added to [process]. MaxListeners is 10. Use emitter.setMaxListeners() to increase limit
  (Use `node --trace-warnings ...` to show where the warning was created)
cat: npm
description: "More than 10 listeners were attached to the same event on one EventEmitter. Node warns because that pattern usually means listeners are added repeatedly (in a loop, per request or per render) and never removed."
tldr: "Find where listeners are added: `node --trace-warnings app.js`. Register the listener once (outside the loop/handler), use `emitter.once()` for one-shot listeners, and remove listeners with `emitter.off(event, fn)` when done. Only if many listeners are legitimate, raise the limit: `emitter.setMaxListeners(20)`."
keywords: node maxlistenersexceededwarning possible eventemitter memory leak detected listeners added maxlisteners is 10 setmaxlisteners trace-warnings process exit abortsignal socket once off removelistener
related: [node-javascript-heap-out-of-memory, node-err-http-headers-sent-cannot-set-headers-after-they-are-sent, js-uncaught-in-promise]
---
## What it means

Every `EventEmitter` (streams, sockets, `process`, HTTP servers, many library objects) has a soft limit of 10 listeners per event name. When the 11th is added, Node prints this warning once. It is a warning, not an error: nothing crashes. But it usually points at a real leak: each added listener (and whatever its closure references) stays in memory forever.

The message tells you the event name and the emitter: `11 exit listeners added to [process]`, `11 error listeners added to [Socket]`, `11 abort listeners added to [AbortSignal]`, and so on.

## Step 1: find the code that adds them

```bash
node --trace-warnings app.js
# or for an npm script:
NODE_OPTIONS=--trace-warnings npm run dev
```

The warning now includes a stack trace pointing to the `.on()` / `addListener()` call.

## Cause 1: adding a listener inside a loop or request handler

```js
// leaks: one new listener per request
app.get("/", (req, res) => {
  process.on("SIGTERM", () => cleanup());
  res.send("ok");
});
```

Register once at startup:

```js
process.on("SIGTERM", () => cleanup());

app.get("/", (req, res) => res.send("ok"));
```

The same applies to `setInterval` callbacks, retry loops and React effects that subscribe on every render.

## Cause 2: listeners never removed

If a listener is only needed for a while, remove it:

```js
function onData(chunk) { /* ... */ }
stream.on("data", onData);
// later
stream.off("data", onData);       // must be the same function reference
```

For one-shot events, `once` removes itself after the first call:

```js
socket.once("connect", () => console.log("connected"));
```

Or await the event with `events.once`:

```js
import { once } from "node:events";
await once(server, "listening");
```

In React, return a cleanup function from `useEffect` that unsubscribes.

## Cause 3: reusing one AbortSignal for many requests

Passing the same `AbortSignal` to many `fetch()` calls or timers adds an `abort` listener each time. Create a signal per operation, or use `AbortSignal.timeout(ms)` per call:

```js
await fetch(url, { signal: AbortSignal.timeout(5000) });
```

## Cause 4: dev tools and test runners

Watchers, hot reload, `nodemon` and test runners sometimes register `exit`/`SIGINT` handlers per file or per reload; the warning then comes from tooling, not your code. Updating the tool often fixes it. In Jest/Mocha, also make sure each test closes the servers and DB connections it opens.

## Fix 4: raise the limit (only when it's legitimate)

If you really have many independent listeners (e.g. a pub/sub hub with one listener per subscriber), raise the limit on that emitter:

```js
emitter.setMaxListeners(50);     // 0 means unlimited
```

Or the default for all emitters:

```js
import { EventEmitter } from "node:events";
EventEmitter.defaultMaxListeners = 20;
```

Raising the limit just hides the warning. Do it only after confirming the listener count stays bounded.
