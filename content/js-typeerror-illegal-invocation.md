---
error: "TypeError: Illegal invocation"
error_full: |
  Uncaught TypeError: Illegal invocation
      at app.js:12:5
  Uncaught (in promise) TypeError: Failed to execute 'fetch' on 'Window': Illegal invocation
cat: javascript
description: "A built-in browser method (fetch, querySelector, localStorage methods and similar) was called with the wrong `this`, usually because it was detached from its object. Also thrown by jQuery $.ajax when passing FormData without processData false."
tldr: "Don't call detached built-in methods: call them on their object (`document.querySelector(...)`) or bind them: `const qs = document.querySelector.bind(document)`. For `fetch` stored on an object, use `fetch: (...a) => window.fetch(...a)` or `.bind(window)`. With jQuery and FormData set `processData: false, contentType: false`."
keywords: javascript typeerror illegal invocation fetch on window bind this detached method querySelector jquery ajax formdata processData contentType chrome
related: [js-is-not-a-function, js-cannot-read-properties-of-undefined, js-typeerror-failed-to-fetch]
---
## What it means

Many browser APIs are implemented natively and check that `this` is the right kind of object. `document.querySelector` must be called with a `Document` as `this`, `fetch` with `window`, `localStorage.getItem` with a `Storage`. When you copy the method into a variable or another object and call it from there, `this` changes and Chrome throws `Illegal invocation` (Firefox says something like `'querySelector' called on an object that does not implement interface Document`).

```javascript
const qs = document.querySelector;
qs("#app");            // TypeError: Illegal invocation
```

## Cause 1: storing a method in a variable

Fix by binding or by wrapping in a function:

```javascript
const qs = document.querySelector.bind(document);
qs("#app");

// or
const qs2 = (sel) => document.querySelector(sel);
```

The same applies to destructuring:

```javascript
const { getItem } = localStorage;
getItem("token");                      // Illegal invocation
localStorage.getItem("token");         // fine
```

## Cause 2: `fetch` passed into an object or library

A frequent case is giving `window.fetch` to an API client, where it is then called as `this.fetch(...)` or `options.fetch(...)`:

```javascript
const client = createClient({ fetch: window.fetch });   // called as client.fetch() -> wrong this
```

Fix:

```javascript
const client = createClient({ fetch: window.fetch.bind(window) });
// or
const client2 = createClient({ fetch: (...args) => fetch(...args) });
```

Same for class fields: `this.fetcher = fetch` and then `this.fetcher(url)` fails; use `this.fetcher = fetch.bind(window)`.

## Cause 3: jQuery `$.ajax` with FormData

jQuery tries to turn the `data` object into a query string. With a `FormData` object that walks into native methods and throws `Illegal invocation`. Tell jQuery to send it as-is:

```javascript
const fd = new FormData(document.querySelector("#upload"));
$.ajax({
  url: "/upload",
  type: "POST",
  data: fd,
  processData: false,   // don't serialize
  contentType: false,   // let the browser set multipart boundary
});
```

The same error appears if `data` contains a DOM element (e.g. `{ file: $("#file")[0] }` instead of the value). Pass values, not elements.

## Cause 4: passing methods as callbacks

Callbacks are called without their object:

```javascript
["a", "b"].forEach(console.log);   // fine in modern browsers, but:
setTimeout(obj.nativeMethod, 100); // loses `this`
```

Wrap them: `setTimeout(() => obj.nativeMethod(), 100)`.

## Cause 5: calling with `.call` / `.apply` on the wrong object

`HTMLElement.prototype.click.call({})` fails because `{}` isn't an element. Make sure the first argument to `.call()` is a real instance.

## How to find it

The stack trace points to the call site. Look at that line for a method used without its owner object (`fn(...)` instead of `obj.fn(...)`), then bind or wrap it.
