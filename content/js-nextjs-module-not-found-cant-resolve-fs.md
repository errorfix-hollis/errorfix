---
error: "Module not found: Can't resolve 'fs'"
error_full: |
  Module not found: Can't resolve 'fs'

  https://nextjs.org/docs/messages/module-not-found

  Import trace for requested module:
  ./lib/posts.js
  ./components/PostList.js
cat: javascript
description: "A file that ends up in the browser bundle imports Node's fs module (directly or through a library). Browsers have no file system, so the bundler can't resolve it."
tldr: "Move the `fs` code to server-only code: a Server Component, a Route Handler, `getStaticProps`/`getServerSideProps`, or a file marked with `import 'server-only'`. Read the Import trace to find which client file pulls it in. Only as a last resort for a library that never really calls fs in the browser, stub it for the client build: `turbopack.resolveAlias` (Next.js 16 default) or webpack's `config.resolve.fallback = { fs: false }`."
keywords: nextjs module not found can't resolve fs next.js webpack client component use client getstaticprops server-only resolve fallback fs false import trace
related: [js-module-not-found-error-cant-resolve, js-youre-importing-a-component-that-needs-usestate, js-webpack-breaking-change-webpack-5-used-to-include-polyfills]
---
## What it means

Next.js builds two bundles: one for the server (Node.js, where `fs` exists) and one for the browser (where it doesn't). The error means some module reachable from the **client** bundle does `import fs from 'fs'` or `require('fs')`. The "Import trace for requested module" lists the chain from the file using `fs` up to the client entry that imports it. Read it bottom-up to find the client file that shouldn't be importing it.

## Cause 1: a Client Component imports fs code (App Router)

Any file with `'use client'` at the top, and everything it imports, goes to the browser.

```jsx
'use client'
import { getPosts } from '@/lib/posts'   // lib/posts.js uses fs -> error
```

**Fix:** read the files in a Server Component and pass the data down as props:

```jsx
// app/blog/page.js  (Server Component, no 'use client')
import { getPosts } from '@/lib/posts'
import PostList from './PostList'          // client component

export default async function Page() {
  const posts = await getPosts()
  return <PostList posts={posts} />
}
```

To get a clear build error if this happens again, guard server-only modules:

```bash
npm install server-only
```

```js
// lib/posts.js
import 'server-only'
import fs from 'fs/promises'
```

If a client component needs the data at runtime, expose it through a Route Handler (`app/api/posts/route.js`) and `fetch()` it.

## Cause 2: Pages Router, fs used outside data-fetching functions

In `pages/`, Next.js removes imports that are used **only** inside `getStaticProps`, `getStaticPaths` or `getServerSideProps` from the client bundle. If `fs` (or a helper using it) is also used in the component body or in another exported function, it stays in the bundle.

```js
import fs from 'fs'
import path from 'path'

export async function getStaticProps() {
  const raw = fs.readFileSync(path.join(process.cwd(), 'data.json'), 'utf8')
  return { props: { data: JSON.parse(raw) } }
}

export default function Page({ data }) {
  // don't touch fs here
  return <pre>{JSON.stringify(data, null, 2)}</pre>
}
```

Also don't import helpers that use `fs` from files under `components/` that are rendered on the client.

## Cause 3: a library that is meant for Node

Packages like database drivers, `dotenv`, `fs-extra` or some SDKs import `fs`. Importing them in a client file triggers the error. Use them only in server code (API routes, Server Components, Server Actions).

## Fix 4 (last resort): tell the bundler to stub fs

If a third-party browser-capable package merely *references* `fs` in a code path the browser never runs, you can replace it with an empty module for the client build. With Turbopack, the default since Next.js 16, use an alias to an empty file:

```js
// empty.js (project root)
module.exports = {}

// next.config.js
module.exports = {
  turbopack: {
    resolveAlias: { fs: { browser: './empty.js' } },
  },
}
```

With webpack (Next.js 15 and older by default, or `next build --webpack`):

```js
// next.config.js
module.exports = {
  webpack: (config, { isServer }) => {
    if (!isServer) {
      config.resolve.fallback = { ...config.resolve.fallback, fs: false }
    }
    return config
  },
}
```

This only silences the build. If the code actually calls `fs` in the browser, it will fail at runtime instead. Next.js 16 stops with an error if it finds a `webpack` config but no `turbopack` config, so use the variant that matches your build.
