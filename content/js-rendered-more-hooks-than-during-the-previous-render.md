---
error: "Rendered more hooks than during the previous render."
error_full: |
  Uncaught Error: Rendered more hooks than during the previous render.
  Uncaught Error: Rendered fewer hooks than expected. This may be caused by an accidental early return statement.
cat: javascript
description: "React identifies hooks by their call order, so every render of a component must call the same hooks in the same order. A hook is being called conditionally: after an early return, inside an if or loop, or because a component is called as a plain function."
tldr: "Move every hook (useState, useEffect, useMemo, custom hooks) to the top of the component, before any `if (...) return`, and never call hooks inside conditions or loops; put the condition inside the hook instead. Enable the `react-hooks/rules-of-hooks` ESLint rule to catch it."
keywords: react rendered more hooks than during the previous render rendered fewer hooks than expected early return conditional hook rules of hooks usestate useeffect
related: [js-invalid-hook-call, js-too-many-re-renders, js-react-hook-useeffect-has-a-missing-dependency]
---
## What it means

React doesn't know hooks by name. It stores state in a list and matches the 1st `useState` call to slot 1, the 2nd to slot 2, and so on. If one render calls 3 hooks and the next calls 4, React can't match them up and throws:

- **Rendered more hooks** - this render called more hooks than the last one.
- **Rendered fewer hooks than expected** - this render called fewer (usually an early `return` that skipped some).

These are the [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks): only call hooks at the top level of a component or custom hook, never conditionally.

## Cause 1: a hook after an early return

```jsx
function Profile({ user }) {
  const [tab, setTab] = useState('posts');
  if (!user) return <Spinner />;           // first render returns here...
  const [likes, setLikes] = useState(0);   // ...so this hook only runs later
  // ...
}
```

The first render (no user) calls 1 hook, the next (user loaded) calls 2.

## Fix 1

Call all hooks first, then return early:

```jsx
function Profile({ user }) {
  const [tab, setTab] = useState('posts');
  const [likes, setLikes] = useState(0);
  if (!user) return <Spinner />;
  // ...
}
```

## Cause 2: a hook inside a condition or loop

```jsx
if (isOpen) {
  useEffect(() => { document.title = 'Open'; }, []);
}

items.forEach(item => { const [v] = useState(item); });
```

## Fix 2

Put the condition inside the hook:

```jsx
useEffect(() => {
  if (isOpen) document.title = 'Open';
}, [isOpen]);
```

For per-item state, move the item into its own component, so each instance has its own hooks:

```jsx
{items.map(item => <Row key={item.id} item={item} />)}

function Row({ item }) {
  const [value, setValue] = useState(item.name);
  // ...
}
```

## Cause 3: calling a component as a function

```jsx
{showDetails && Details()}     // Details uses hooks
```

Called like this, `Details`' hooks run as part of the *parent*, and only when `showDetails` is true, so the parent's hook count changes.

## Fix 3

Render it as an element, so React gives it its own hook list:

```jsx
{showDetails && <Details />}
```

## Cause 4: a short-circuit around a hook

Expressions like `const data = enabled && useQuery(...)` or `cond ? useA() : useB()` call hooks conditionally too.

## Fix 4

Always call the hook, and pass the condition as an option or argument. Many data libraries support this directly, e.g. TanStack Query:

```jsx
const { data } = useQuery({ queryKey: ['user', id], queryFn: fetchUser, enabled: !!id });
```

## Catch it automatically

Install the official ESLint plugin, which flags conditional hook calls as you type:

```bash
npm install --save-dev eslint-plugin-react-hooks
```

Create React App, Next.js and the Vite React templates include it already. Make sure `react-hooks/rules-of-hooks` is set to `error`.
