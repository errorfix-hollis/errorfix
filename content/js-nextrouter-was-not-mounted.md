---
error: "Error: NextRouter was not mounted."
error_full: |
  Unhandled Runtime Error
  Error: NextRouter was not mounted. https://nextjs.org/docs/messages/next-router-not-mounted
cat: javascript
description: "You used useRouter from next/router (the Pages Router API) inside the App Router (the app/ directory), where that router doesn't exist. Import the navigation hooks from next/navigation instead."
tldr: "In `app/` components change `import { useRouter } from 'next/router'` to `import { useRouter } from 'next/navigation'`, add `\"use client\"` at the top of the file, and replace `router.query` / `router.pathname` with `useSearchParams()`, `useParams()` and `usePathname()`. In Jest tests, mock the router."
keywords: nextjs nextrouter was not mounted next/router next/navigation app router userouter usepathname usesearchparams useparams use client router.query router.pathname jest mock next-router-mock
related: [js-youre-importing-a-component-that-needs-usestate, js-hydration-failed-initial-ui-does-not-match, js-invalid-hook-call]
---
## What it means

Next.js has two routers. The Pages Router (`pages/` directory) provides `useRouter` from `next/router`. The App Router (`app/` directory, Next.js 13+) provides different hooks in `next/navigation`. When a component rendered under `app/` calls the `next/router` hook, there is no Pages Router context, so Next throws `NextRouter was not mounted`.

## Fix 1: import from next/navigation

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function SaveButton() {
  const router = useRouter();
  return <button onClick={() => router.push("/dashboard")}>Save</button>;
}
```

The `"use client"` directive is required: hooks only work in Client Components. Without it you get `useRouter only works in Client Components. Add the "use client" directive at the top of the file to use it.`

## Fix 2: replace the Pages Router properties

The App Router `useRouter()` only has navigation methods (`push`, `replace`, `back`, `forward`, `refresh`, `prefetch`). Read the URL with separate hooks:

| Pages Router (`next/router`) | App Router (`next/navigation`) |
|---|---|
| `router.pathname` | `usePathname()` |
| `router.query.q` (search params) | `useSearchParams().get("q")` |
| `router.query.id` (dynamic segment) | `useParams().id` |
| `router.events` | no direct equivalent; react to `usePathname()` / `useSearchParams()` changes in `useEffect` |
| `router.isReady` | not needed |

```tsx
"use client";
import { usePathname, useSearchParams, useParams } from "next/navigation";

export function Info() {
  const pathname = usePathname();
  const q = useSearchParams().get("q");
  const { id } = useParams<{ id: string }>();
  return <p>{pathname} {q} {id}</p>;
}
```

In production builds, a page that calls `useSearchParams()` may need a `<Suspense>` boundary around that component, or the build reports a missing Suspense boundary error.

## Fix 3: Server Components don't need hooks

In a Server Component (no `"use client"`), page params arrive as props, and you redirect with `redirect()`:

```tsx
import { redirect } from "next/navigation";

export default async function Page({ params, searchParams }) {
  const { id } = await params;            // params is a Promise in Next.js 15+
  if (!id) redirect("/");
  return <h1>Item {id}</h1>;
}
```

## Cause 4: shared components used in both routers

During a migration, a component under `components/` may be rendered from both `pages/` and `app/`. Use the `next/compat/router` version, which returns `null` instead of throwing when the Pages Router isn't mounted:

```tsx
import { useRouter } from "next/compat/router";
const router = useRouter();   // null under app/
```

## Cause 5: unit tests (Jest, Vitest, Storybook)

Components rendered outside Next.js have no router at all. Mock the module you import:

```js
jest.mock("next/navigation", () => ({
  useRouter: () => ({ push: jest.fn(), replace: jest.fn(), back: jest.fn() }),
  usePathname: () => "/",
  useSearchParams: () => new URLSearchParams(),
}));
```

For `next/router`-based components, the `next-router-mock` package provides a memory router for tests.
