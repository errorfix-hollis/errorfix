---
error: "Error: Dynamic server usage: Route couldn't be rendered statically because it used cookies"
error_full: |
  Error: Dynamic server usage: Route /dashboard couldn't be rendered statically because it used `cookies`. See more info here: https://nextjs.org/docs/messages/dynamic-server-error
      digest: 'DYNAMIC_SERVER_USAGE'
cat: javascript
description: "During next build, Next.js tried to prerender an App Router route as static, but the code called a request-time API such as cookies(), headers(), searchParams or an uncached fetch. Usually the cause is a try/catch that swallowed Next's internal signal, or a route that should be explicitly dynamic."
tldr: "Don't wrap `cookies()`/`headers()` calls in try/catch that swallows errors. If the route depends on the request, mark it dynamic: `export const dynamic = 'force-dynamic'` in the page/layout/route file. If it shouldn't be dynamic, move the cookie/header access out of that route or into a client component."
keywords: nextjs next.js dynamic server usage route couldnt be rendered statically because it used cookies headers searchparams nexturl no-store fetch dynamic_server_usage force-dynamic app router next build static generation
related: [js-nextjs-params-should-be-awaited, js-usesearchparams-should-be-wrapped-in-a-suspense-boundary, js-youre-importing-a-component-that-needs-usestate]
---
## What it means

In the App Router, Next.js prerenders routes at build time when it can. Functions like `cookies()`, `headers()`, reading `searchParams`, `request.nextUrl.searchParams` in a route handler, or `fetch(url, { cache: 'no-store' })` only make sense per request. When Next sees one during prerendering, it throws an internal "dynamic usage" error, catches it itself, and switches the route to dynamic rendering.

You see `Dynamic server usage` in your build output or logs when that internal error escapes or is handled in the wrong place. The message names the API: `` because it used `cookies` ``, `` `headers` ``, `` `nextUrl.searchParams` ``, `no-store fetch ...`.

## Cause 1: try/catch around cookies() or headers()

The most common cause. Your code catches Next's signal, so Next never learns the route is dynamic:

```ts
// Wrong: the catch swallows Next's dynamic-usage error
async function getUser() {
  try {
    const token = (await cookies()).get('token')?.value;
    return await verify(token);
  } catch (e) {
    console.error(e);      // logs "Dynamic server usage..."
    return null;
  }
}
```

Call the request API outside the try, and only wrap your own code:

```ts
async function getUser() {
  const token = (await cookies()).get('token')?.value;   // outside try
  try {
    return await verify(token);
  } catch {
    return null;
  }
}
```

If you must catch broadly, rethrow Next's internal errors. Next.js provides `unstable_rethrow` from `next/navigation` for this in recent versions:

```ts
import { unstable_rethrow } from 'next/navigation';
try { ... } catch (e) { unstable_rethrow(e); /* your handling */ }
```

## Cause 2: the route really is per-request

If the page shows user-specific data, declare it dynamic so Next doesn't attempt static generation:

```ts
// app/dashboard/page.tsx (or layout.tsx / route.ts)
export const dynamic = 'force-dynamic';
```

Putting this in a layout affects all routes below it.

## Cause 3: a shared layout reads cookies

A root `layout.tsx` or header component that calls `cookies()` (for theme, auth state, locale) makes every route dynamic. If you expected marketing pages to stay static, move that logic into a client component that reads the cookie in the browser, or into middleware, or into a nested layout that only wraps the authenticated section.

## Cause 4: uncached fetch in a page you want static

`fetch(url, { cache: 'no-store' })` or `{ next: { revalidate: 0 } }` forces request-time rendering. If the data can be a few minutes old, use time-based revalidation instead:

```ts
const res = await fetch('https://api.example.com/posts', {
  next: { revalidate: 300 },   // seconds
});
```

## Cause 5: route handlers reading the request

In `app/api/.../route.ts`, accessing `request.nextUrl.searchParams` or `request.headers` makes the handler dynamic. That's expected; if you also set `export const dynamic = 'force-static'` (or `output: 'export'` in `next.config`), the two conflict. Remove `force-static`, or for static export move that logic to the client.

## Checking the result

After `next build`, the route table marks each route: static routes with `○`, dynamic (server-rendered on demand) with `ƒ`. Use that to confirm which routes ended up dynamic after your change.
