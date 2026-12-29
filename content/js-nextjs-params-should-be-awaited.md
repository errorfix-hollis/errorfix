---
error: "params should be awaited before using its properties"
error_full: |
  Error: Route "/blog/[slug]" used `params.slug`. `params` should be awaited before using its properties. Learn more: https://nextjs.org/docs/messages/sync-dynamic-apis
cat: javascript
description: "Since Next.js 15, `params` and `searchParams` in pages, layouts and route handlers (and `cookies()`, `headers()`, `draftMode()`) are asynchronous. Reading their properties synchronously triggers this error."
tldr: "Await them: `export default async function Page({ params }: { params: Promise<{ slug: string }> }) { const { slug } = await params; }`. In Client Components use `const { slug } = React.use(params)`. Also `await cookies()` and `await headers()`. The codemod `npx @next/codemod@canary next-async-request-api .` updates most files automatically."
keywords: nextjs next.js 15 params should be awaited before using its properties sync-dynamic-apis searchparams cookies headers should be awaited async request api codemod react use app router
related: [js-usesearchparams-should-be-wrapped-in-a-suspense-boundary, js-youre-importing-a-component-that-needs-usestate, js-hydration-failed-initial-ui-does-not-match]
---
## What it means

In the App Router, Next.js 15 changed the "request-time" APIs to return Promises so the framework can start rendering before request data is needed. Affected:

- `params` in `page`, `layout`, `route`, `default` and metadata functions (`generateMetadata`)
- `searchParams` in `page`
- `cookies()`, `headers()` and `draftMode()` from `next/headers`

For migration, Next.js 15 still lets you read them synchronously but logs this error (in development) for each access. Next.js 16 removed synchronous access completely, so fix these before you upgrade.

## Fix 1: Server Component pages and layouts

Before:

```tsx
export default function Page({ params }: { params: { slug: string } }) {
  return <h1>{params.slug}</h1>;
}
```

After:

```tsx
type Props = {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
};

export default async function Page({ params, searchParams }: Props) {
  const { slug } = await params;
  const { page = "1" } = await searchParams;
  return <h1>{slug} (page {page})</h1>;
}
```

Layouts are the same: `const { lang } = await params;`.

## Fix 2: generateMetadata

```tsx
export async function generateMetadata({ params }: Props) {
  const { slug } = await params;
  return { title: `Post: ${slug}` };
}
```

## Fix 3: Route Handlers

```ts
export async function GET(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  return Response.json({ id });
}
```

## Fix 4: Client Components

Client Components can't be `async`. Unwrap the Promise with React's `use`:

```tsx
"use client";
import { use } from "react";

export default function Page({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = use(params);
  return <p>{slug}</p>;
}
```

Alternatively, use the `useParams()` and `useSearchParams()` hooks from `next/navigation`, which return values synchronously in Client Components (`useSearchParams` needs a Suspense boundary for static rendering).

## Fix 5: cookies() and headers()

```ts
import { cookies, headers } from "next/headers";

const cookieStore = await cookies();
const token = cookieStore.get("token")?.value;
const ua = (await headers()).get("user-agent");
```

## Use the codemod

Next.js provides a codemod that rewrites most cases, including type annotations:

```bash
npx @next/codemod@canary next-async-request-api .
```

Review the diff afterwards. Where it can't infer the right change, it leaves a comment to fix by hand. Also check for TypeScript errors from `PageProps`-style types you defined yourself: `params` must be typed as a `Promise`.

## Common pitfall: destructuring in the signature

```tsx
export default async function Page({ params: { slug } }) { ... }   // still sync access
```

Destructure after awaiting instead, as in Fix 1.
