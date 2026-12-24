---
error: "TS2739: Type is missing the following properties from type"
error_full: |
  error TS2739: Type '{ name: string; }' is missing the following properties from type 'User': id, email
  error TS2740: Type '{}' is missing the following properties from type 'Order': id, total, items, status, and 4 more.
cat: javascript
description: "TypeScript found an object that lacks two or more required properties of the target type. Add the missing properties, make them optional in the type, or build a correctly typed object (e.g. with `Partial<T>`) instead of asserting."
tldr: "Add the listed properties to the object, or mark them optional in the type (`email?: string`). For objects built up in steps use `Partial<User>` and convert once complete; for React props pass the missing props or give them defaults. Avoid `as User` unless you really know the data is complete."
keywords: typescript ts2739 type is missing the following properties from type ts2740 and more partial optional properties react props interface object literal usestate
related: [js-ts2741-property-is-missing-in-type-but-required-in-type, js-ts2322-type-is-not-assignable-to-type, js-ts2345-argument-of-type-is-not-assignable-to-parameter]
---
## What it means

The target type has required properties that the value you're assigning doesn't have. TypeScript picks the error code by how many are missing:

- **TS2741**: exactly one missing (`Property 'id' is missing in type ... but required in type ...`)
- **TS2739**: two to four missing, all listed
- **TS2740**: five or more, listed with `and N more`

```ts
interface User {
  id: number;
  name: string;
  email: string;
}

const u: User = { name: "Ada" };
// TS2739: Type '{ name: string; }' is missing the following properties from type 'User': id, email
```

## Fix 1: add the missing properties

```ts
const u: User = { id: 1, name: "Ada", email: "ada@example.com" };
```

## Fix 2: the properties really are optional

If a `User` can exist without them, say so in the type:

```ts
interface User {
  id: number;
  name: string;
  email?: string;
}
```

## Fix 3: building an object step by step

Type the partial object as `Partial<T>` and narrow it when it's complete:

```ts
const draft: Partial<User> = {};
draft.name = "Ada";
draft.id = 1;
draft.email = "ada@example.com";

function isUser(x: Partial<User>): x is User {
  return x.id !== undefined && x.name !== undefined && x.email !== undefined;
}

if (isUser(draft)) save(draft);
```

For "everything except the server-generated fields" use `Omit`:

```ts
type NewUser = Omit<User, "id">;
const input: NewUser = { name: "Ada", email: "ada@example.com" };
```

## Fix 4: React component props

```tsx
type CardProps = { title: string; body: string; onClose: () => void };

<Card title="Hi" />
// Type '{ title: string; }' is missing the following properties from type 'CardProps': body, onClose
```

Pass the props, or make them optional with defaults:

```tsx
type CardProps = { title: string; body?: string; onClose?: () => void };

function Card({ title, body = "", onClose = () => {} }: CardProps) { /* ... */ }
```

## Fix 5: useState with an empty initial value

```ts
const [user, setUser] = useState<User>({});   // TS2739/TS2740
```

Allow "not loaded yet" explicitly:

```ts
const [user, setUser] = useState<User | null>(null);
```

Then check `if (!user) return null;` before using it.

## Fix 6: wrong type entirely

Sometimes the value is a different shape, e.g. an API response wrapper (`{ data: User }`) or an array where an object is expected. The property list in the message tells you what TypeScript expected; compare it with what you're actually passing and unwrap (`res.data`) or map it.

## About `as User`

```ts
const u = {} as User;   // compiles, but u.email is undefined at runtime
```

A type assertion silences the error without making the object complete. Use it only when the data really has the shape (e.g. validated JSON), ideally after runtime validation with a library like zod.
