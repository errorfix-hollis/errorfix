---
error: "You're importing a component that needs useState. It only works in a Client Component but none of its parents are marked with \"use client\""
error_full: |
  ./app/components/Counter.tsx
  ReactServerComponentsError:

  You're importing a component that needs useState. It only works in a Client Component but none of its parents are marked with "use client", so they're Server Components by default.
  Learn more: https://nextjs.org/docs/getting-started/react-essentials
cat: javascript
description: "In the Next.js App Router every component is a Server Component unless marked otherwise, and Server Components can't use hooks like `useState`, `useEffect` or `useContext`, or browser event handlers."
tldr: "Add `\"use client\";` as the very first line of the file that uses the hook (above the imports). Keep pages and layouts as Server Components and move only the interactive part into a small client component. For third-party components that use hooks, re-export them from a file that starts with `\"use client\"`."
keywords: nextjs next.js app router you're importing a component that needs usestate useeffect use client server component client component directive react server components error
related: [js-hydration-failed-initial-ui-does-not-match, js-invalid-hook-call, js-referenceerror-window-is-not-defined]
---
## What it means

The Next.js `app/` directory uses React Server Components. Files are rendered on the server only, unless the file (or a file that imports it) begins with the `"use client"` directive. Server Components never run in the browser, so state, effects, context and event handlers have nothing to attach to. The build stops when it sees one of those hooks in a server module.

Newer Next.js versions word it slightly differently ("This React Hook only works in a Client Component. To fix, mark the file (or its parent) with the `"use client"` directive."), and the same error appears for `useEffect`, `useRouter`, `useContext`, `createContext` and others.

## Fix 1: mark the component as a client component

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

Rules for the directive:

- It must be the first statement in the file, before any imports (comments are fine).
- Use quotes exactly: `"use client"` or `'use client'`.
- It marks a boundary: everything this file imports also becomes client code. You don't need it in every child.

## Fix 2: keep the page server-side, extract the interactive part

Putting `"use client"` on a whole page works but sends all of it to the browser and stops you from fetching data directly in it. Better:

```tsx
// app/products/page.tsx  (Server Component, no directive)
import AddToCart from "./AddToCart";

export default async function Page() {
  const products = await getProducts();          // runs on the server
  return products.map(p => (
    <div key={p.id}>{p.name} <AddToCart id={p.id} /></div>
  ));
}
```

```tsx
// app/products/AddToCart.tsx
"use client";
import { useState } from "react";
export default function AddToCart({ id }: { id: string }) { /* hooks here */ }
```

Props passed from a server to a client component must be serializable (no functions, class instances).

## Fix 3: third-party components without the directive

Some libraries use hooks but don't ship `"use client"`. Wrap them once:

```tsx
// app/components/Carousel.tsx
"use client";
export { Carousel as default } from "some-carousel-lib";
```

Then import your wrapper from server components.

## Fix 4: context providers

`createContext` and providers need client code too. Put the provider in its own client file and use it in the root layout:

```tsx
// app/providers.tsx
"use client";
import { ThemeProvider } from "some-theme-lib";
export default function Providers({ children }: { children: React.ReactNode }) {
  return <ThemeProvider>{children}</ThemeProvider>;
}
```

```tsx
// app/layout.tsx (stays a Server Component)
import Providers from "./providers";
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return <html><body><Providers>{children}</Providers></body></html>;
}
```

Server components passed as `children` to a client component stay server components.

## Things that can't go in a client file

`export const metadata` and `generateMetadata` only work in Server Components. If a page needs both metadata and state, keep the page on the server and move the stateful UI into a child, as in Fix 2.

Also: `useRouter` from `next/router` is for the Pages Router. In `app/`, import it from `next/navigation` inside a client component.
