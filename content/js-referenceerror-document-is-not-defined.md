---
error: "ReferenceError: document is not defined"
error_full: |
  ReferenceError: document is not defined
      at Object.<anonymous> (/app/index.js:1:15)
cat: javascript
description: "Code that uses the browser DOM (`document`) ran in an environment without one: Node.js, server-side rendering in Next.js/Nuxt/SvelteKit, a Web Worker, or a test runner configured for the node environment."
tldr: "Run DOM code only in the browser: move it into `useEffect`/`onMounted`/`onMount`, guard with `if (typeof document !== 'undefined')`, or load the component client-only (Next.js `dynamic(() => import('./X'), { ssr: false })` from a Client Component). For a plain Node script, don't use `document` (use jsdom or cheerio to parse HTML). In Jest set `testEnvironment: 'jsdom'`."
keywords: referenceerror document is not defined node.js nextjs ssr server side rendering useeffect typeof document jest jsdom testenvironment vitest web worker nuxt sveltekit
related: [js-referenceerror-window-is-not-defined, js-referenceerror-is-not-defined, js-hydration-failed-initial-ui-does-not-match]
---
## What it means

`document` is a global that only browsers provide (on the main thread). Node.js has no DOM, so any reference to `document` there throws. This happens when:

- you run a front-end file directly with `node file.js`,
- a framework renders your component on the server first (SSR / static generation),
- a library touches `document` as soon as it is imported,
- tests run in Jest/Vitest's `node` environment,
- code runs inside a Web Worker or Service Worker.

## Cause 1: running browser code with Node

If you wrote a script for a web page, open it in the browser via an HTML file:

```html
<script src="index.js" defer></script>
```

If you need to process HTML in Node, use a DOM implementation instead of the global:

```js
import { JSDOM } from "jsdom";
const { document } = new JSDOM("<p>Hello</p>").window;
console.log(document.querySelector("p").textContent);
```

## Cause 2: SSR in Next.js, Nuxt, SvelteKit, Remix

Component bodies run on the server during rendering. Move DOM access to code that only runs in the browser.

React (including Next.js Client Components):

```jsx
"use client";
import { useEffect } from "react";

export default function Title({ text }) {
  useEffect(() => {
    document.title = text;   // runs only in the browser, after mount
  }, [text]);
  return null;
}
```

Note that `"use client"` alone is not enough: Client Components are still pre-rendered on the server. Only effects and event handlers are browser-only.

Vue/Nuxt: put the code in `onMounted(() => { ... })` or wrap the component in `<ClientOnly>`. Svelte/SvelteKit: use `onMount`, or check `browser` from `$app/environment`.

## Cause 3: a library uses `document` on import

Some chart, editor and map libraries touch the DOM at import time, so even importing them on the server fails. In Next.js load them client-only:

```jsx
"use client";
import dynamic from "next/dynamic";

const Editor = dynamic(() => import("./Editor"), { ssr: false });
```

In the App Router, `ssr: false` is only allowed inside a Client Component. Alternatively import the library lazily inside `useEffect`:

```js
useEffect(() => {
  import("some-lib").then(({ init }) => init(document.getElementById("x")));
}, []);
```

## Fix 4: guard shared code

For utilities used on both server and client:

```js
if (typeof document !== "undefined") {
  document.body.classList.add("ready");
}
```

Use `typeof`: a bare `if (document)` throws the same ReferenceError.

## Cause 5: test environment

Jest (since v27) and Vitest default to the `node` environment. For DOM tests:

```js
// jest.config.js  (requires: npm i -D jest-environment-jsdom)
module.exports = { testEnvironment: "jsdom" };
```

```js
// vitest.config.js  (requires: npm i -D jsdom)
export default { test: { environment: "jsdom" } };
```

Or per file with a `/** @jest-environment jsdom */` docblock at the top.

## Cause 6: Web Workers

Workers have no `document`. Do the computation in the worker, `postMessage` the result back, and update the DOM on the main thread.
