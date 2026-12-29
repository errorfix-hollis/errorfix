---
error: "useSearchParams() should be wrapped in a suspense boundary at page"
error_full: |
  ⨯ useSearchParams() should be wrapped in a suspense boundary at page "/search". Read more: https://nextjs.org/docs/messages/missing-suspense-with-csr-bailout
  Error occurred prerendering page "/search".
  Export encountered an error on /search/page: /search, exiting the build.
cat: javascript
description: "During `next build`, Next.js tried to prerender a static page that uses `useSearchParams()`. Search params are only known at request time, so the component must sit inside a `<Suspense>` boundary (or the page must be dynamic)."
tldr: "Move the code that calls `useSearchParams()` into its own client component and render it inside `<Suspense fallback={...}>` in the page. Alternatively read `searchParams` in the server page component and pass values down as props."
keywords: nextjs useSearchParams should be wrapped in a suspense boundary missing-suspense-with-csr-bailout next build prerendering error app router client component suspense searchParams
related: [js-nextrouter-was-not-mounted, js-hydration-failed-initial-ui-does-not-match, js-youre-importing-a-component-that-needs-usestate]
---
## What it means

In the App Router, pages without dynamic data are prerendered to static HTML at build time. `useSearchParams()` reads `?query=...`, which doesn't exist at build time. Next.js handles this by rendering that part of the tree on the client only, up to the nearest `<Suspense>` boundary. If there is no boundary, the whole page would fall back to client rendering, so `next build` fails with this error instead.

It typically shows up only in `next build`, not in `next dev`.

## Fix 1: wrap the component in `<Suspense>`

Put the hook in a small client component:

```tsx
// app/search/SearchResults.tsx
'use client';
import { useSearchParams } from 'next/navigation';

export default function SearchResults() {
  const searchParams = useSearchParams();
  const q = searchParams.get('q') ?? '';
  return <p>Results for: {q}</p>;
}
```

Render it inside `Suspense` from the page:

```tsx
// app/search/page.tsx
import { Suspense } from 'react';
import SearchResults from './SearchResults';

export default function SearchPage() {
  return (
    <main>
      <h1>Search</h1>
      <Suspense fallback={<p>Loading...</p>}>
        <SearchResults />
      </Suspense>
    </main>
  );
}
```

The static shell (heading, layout) is still prerendered; only the part inside the boundary renders in the browser.

Wrapping the whole page body works too, but keep the boundary as close to the hook as you can so less of the page waits for the client.

## Fix 2: the hook is used in a shared component (navbar, layout)

If a component used on every page (a search box in the header, analytics tracking in the root layout) calls `useSearchParams()`, every static page fails. Wrap that component where it is used:

```tsx
// app/layout.tsx
<Suspense fallback={null}>
  <Analytics />
</Suspense>
```

The build output names the page that failed, but the hook may be in a child component; search the codebase for `useSearchParams`.

## Fix 3: read `searchParams` on the server instead

Page components receive `searchParams` as a prop. Reading it makes the page dynamically rendered (per request), and you can pass values to client components as props:

```tsx
// app/search/page.tsx (Next.js 15+: searchParams is a Promise)
export default async function SearchPage({
  searchParams,
}: {
  searchParams: Promise<{ q?: string }>;
}) {
  const { q = '' } = await searchParams;
  return <SearchResults q={q} />;
}
```

In Next.js 14, `searchParams` is a plain object, so skip the `await`.

## Fix 4: make the route dynamic

If the page should never be static, opt out of prerendering. Put this in a **Server Component** `page.tsx` or `layout.tsx`; in a file with `'use client'` it has no effect and the build still fails:

```tsx
export const dynamic = 'force-dynamic';
```

In Next.js 15 and later you can call `connection()` in the page instead. With `cacheComponents` enabled, `dynamic` isn't allowed at all.

```tsx
import { connection } from 'next/server';

export default async function SearchPage() {
  await connection();
  return <SearchResults />;
}
```

With dynamic rendering, `useSearchParams()` is available during the server render, so the error goes away. You lose static caching for that route, so prefer Fix 1 when the rest of the page is static.

## Related: `usePathname` and other client hooks

`usePathname()` and `useParams()` don't need a boundary for this reason, but they still require `'use client'`. If you are migrating from `next/router`, see [NextRouter was not mounted](/javascript/js-nextrouter-was-not-mounted/).
