---
error: "TS7031: Binding element 'children' implicitly has an 'any' type."
error_full: |
  src/components/Card.tsx:1:24 - error TS7031: Binding element 'children' implicitly has an 'any' type.

  1 export default function Card({ children, title }) {
                           ~~~~~~~~
cat: javascript
description: "You destructured a parameter (`{ children, title }` or `[key, value]`) without giving it a type, and `noImplicitAny` (part of `strict`) won't let each destructured name default to `any`."
tldr: "Type the whole destructured parameter, not the names inside it: `function Card({ children, title }: { children: React.ReactNode; title: string })`, or declare `type CardProps = {...}` and write `({ children, title }: CardProps)`. For array destructuring use `([key, value]: [string, number])`."
keywords: typescript ts7031 binding element implicitly has an any type destructuring react props children noimplicitany strict props interface reactnode
related: [js-ts7006-parameter-implicitly-has-an-any-type, js-ts2322-type-is-not-assignable-to-type, js-ts2741-property-is-missing-in-type-but-required-in-type]
---
## What it means

A *binding element* is a name created by destructuring. TS7031 is the destructuring version of [TS7006](/javascript/js-ts7006-parameter-implicitly-has-an-any-type/): TypeScript has no type for the parameter, so each name pulled out of it would be `any`, and `noImplicitAny` reports one error per name.

It's most common when converting React components from `.jsx` to `.tsx`.

## Fix 1: type the props object

The type annotation goes after the whole pattern:

```tsx
type CardProps = {
  title: string;
  children: React.ReactNode;
};

export default function Card({ title, children }: CardProps) {
  return <section><h2>{title}</h2>{children}</section>;
}
```

A common mistake is writing types inside the pattern:

```tsx
// Wrong: this renames title to a variable called "string"
function Card({ title: string }) {}
```

Inside a destructuring pattern, `a: b` means "rename `a` to `b`", not a type.

Optional props and defaults:

```tsx
type ButtonProps = { label: string; size?: "sm" | "lg" };

function Button({ label, size = "sm" }: ButtonProps) { ... }
```

## Fix 2: let a typed context infer it

If the function is assigned to something that already has a type, TypeScript infers the parameter:

```tsx
const Card: React.FC<CardProps> = ({ title, children }) => { ... };

// Callbacks of typed functions are inferred too
const users: User[] = [];
users.map(({ id, name }) => name);   // id, name inferred from User
```

The error comes back when the outer value is itself `any`, for example `data.map(({ id }) => id)` where `data` is `any`. Type `data` instead.

## Fix 3: array destructuring

```ts
// TS7031 on key and value
function show([key, value]) {}

// Fixed
function show([key, value]: [string, number]) {}

// Object.entries gives typed tuples, so this is inferred
Object.entries(counts).forEach(([key, value]) => {});
```

## Fix 4: framework callbacks

Type the parameter with the framework's types:

```ts
// Express
app.get("/", ({ query }: Request, res: Response) => {});

// Next.js App Router page
export default async function Page({ params }: { params: Promise<{ slug: string }> }) {}
```

(Next.js 15 passes `params` as a Promise; on older versions it's a plain object.)

## Last resort

If a value really can be anything, say so explicitly: `({ payload }: { payload: unknown })` and narrow it before use. Turning off `noImplicitAny` hides this error everywhere and removes most of the benefit of `strict`.
