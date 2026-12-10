---
error: "TS2589: Type instantiation is excessively deep and possibly infinite."
error_full: |
  src/form.ts:18:3 - error TS2589: Type instantiation is excessively deep and possibly infinite.

  18   const { register } = useForm<FormValues>();
       ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
cat: javascript
description: "TypeScript gave up while expanding a recursive or very large generic type. It's usually caused by deeply recursive utility types, very large inferred types, or two incompatible copies of a library's types."
tldr: "Check for duplicate library versions first (`npm ls zod` / `npm ls @types/react`) and dedupe them. Otherwise annotate the type explicitly instead of letting TS infer it, add a depth limit to your recursive type, or as a last resort `// @ts-expect-error` on that line."
keywords: typescript ts2589 type instantiation is excessively deep and possibly infinite recursive type generic zod prisma react-hook-form drizzle trpc depth limit duplicate types
related: [js-ts2322-type-is-not-assignable-to-type, js-ts2769-no-overload-matches-this-call, js-ts2345-argument-of-type-is-not-assignable-to-parameter]
---
## What it means

When TypeScript resolves a generic type it can recurse into it. It has fixed internal limits on how deep instantiation can go; past them it stops and reports TS2589 instead of hanging. The code may be perfectly fine at runtime; this is only a type-checker limit.

Common sources: recursive helper types (`DeepPartial`, `Paths<T>`, `DeepKeys`), schema libraries that infer types (Zod, Yup, tRPC, Drizzle, Prisma), form libraries that compute field paths (react-hook-form), and huge union types.

## Cause 1: two copies of the same library's types

This is the most common cause in real projects. If a library's types are installed twice in different versions, structural comparisons between "the same" type from both copies can explode.

```bash
npm ls zod
npm ls @types/react
```

If you see more than one version, align them:

```bash
npm dedupe
# or pin one version via package.json "overrides" (npm) / "resolutions" (yarn)
```

Then restart the TypeScript server in your editor (VS Code: "TypeScript: Restart TS Server").

## Cause 2: unbounded recursive type

```ts
type Paths<T> = T extends object
  ? { [K in keyof T]: K | `${K & string}.${Paths<T[K]> & string}` }[keyof T]
  : never;
```

Applied to a deep or self-referencing type this never terminates. Add a depth counter:

```ts
type Prev = [never, 0, 1, 2, 3, 4, 5];
type Paths<T, D extends number = 5> = [D] extends [never]
  ? never
  : T extends object
    ? { [K in keyof T]: K | `${K & string}.${Paths<T[K], Prev[D]> & string}` }[keyof T]
    : never;
```

## Cause 3: inference is too expensive

Letting TypeScript infer a massive type (a long chain of schema `.extend()` / `.merge()` calls, a large router) can hit the limit. Give it an explicit type so it doesn't have to compute it:

```ts
interface FormValues {
  name: string;
  address: { street: string; city: string };
}
const form = useForm<FormValues>();
```

For Zod, define the interface yourself and check the schema against it:

```ts
const userSchema: z.ZodType<User> = z.object({ /* ... */ });
```

Splitting a huge schema/router into smaller named parts also helps, because named types are cached.

## Cause 4: library or TypeScript version mismatch

Some libraries have had TS2589 bugs fixed in later releases, and some need a minimum TypeScript version. Check the library's changelog and issues for TS2589, and make sure your editor uses the workspace TypeScript (`"typescript.tsdk": "node_modules/typescript/lib"` in VS Code settings) instead of a bundled one.

## Last resort: suppress it

If the runtime code is correct and you can't simplify the type:

```ts
// @ts-expect-error TS2589 - deep type from library
const { register } = useForm<FormValues>();
```

Prefer `@ts-expect-error` over `@ts-ignore`: it will tell you when the error goes away after an upgrade. Casting a value to `any` at the boundary also stops the expansion, at the cost of type safety for that value.
