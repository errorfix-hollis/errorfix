---
error: "Adjacent JSX elements must be wrapped in an enclosing tag. Did you want a JSX fragment <>...</>?"
error_full: |
  SyntaxError: /src/App.jsx: Adjacent JSX elements must be wrapped in an enclosing tag. Did you want a JSX fragment <>...</>? (8:6)
  error TS2657: JSX expressions must have one parent element.
cat: javascript
description: "A JSX expression (a return value, a ternary branch, a variable) contains two or more sibling elements at the top level. JSX compiles to a single function call, so it needs exactly one root."
tldr: "Wrap the siblings in a fragment: `return (<><Header /><Main /></>);`, or in a real element like `<div>` if you need one for styling. When rendering lists, use `<Fragment key={id}>...</Fragment>` instead of the short `<>` syntax."
keywords: react adjacent jsx elements must be wrapped in an enclosing tag did you want a jsx fragment ts2657 jsx expressions must have one parent element fragment return multiple elements babel
related: [js-each-child-in-a-list-should-have-a-unique-key-prop, js-objects-are-not-valid-as-a-react-child, js-ts17004-cannot-use-jsx-unless-the-jsx-flag-is-provided]
---
## What it means

Each JSX element becomes one `React.createElement(...)` (or `jsx(...)`) call. A function can only return one value, so this is invalid:

```jsx
function Page() {
  return (
    <Header />
    <Main />          // second root: Babel stops here
  );
}
```

Babel reports it as `Adjacent JSX elements must be wrapped in an enclosing tag`; TypeScript reports `TS2657: JSX expressions must have one parent element`. The line/column points at the second element.

## Fix 1: wrap in a fragment

Fragments group children without adding a DOM node:

```jsx
function Page() {
  return (
    <>
      <Header />
      <Main />
    </>
  );
}
```

`<>...</>` is shorthand for `<React.Fragment>...</React.Fragment>`. Use a real element (`<div>`, `<section>`) only if you need it for layout or styling.

## Fix 2: fragments in lists need a key

The short syntax can't take attributes. When you map over data and return several siblings per item, use the long form with a `key`:

```jsx
import { Fragment } from "react";

{terms.map(t => (
  <Fragment key={t.id}>
    <dt>{t.word}</dt>
    <dd>{t.meaning}</dd>
  </Fragment>
))}
```

## Cause: ternaries and && with multiple elements

Each branch of a conditional is its own expression and also needs a single root:

```jsx
// Wrong
{isLoggedIn ? <Avatar /> <Menu /> : <LoginButton />}

// Right
{isLoggedIn ? (
  <>
    <Avatar />
    <Menu />
  </>
) : (
  <LoginButton />
)}
```

Same for `{show && (<A /><B />)}`: wrap the two in `<>...</>`.

## Cause: a missing closing tag

Sometimes there *is* a wrapper, but an unclosed tag earlier makes the parser think the wrapper ended:

```jsx
return (
  <div>
    <img src={logo}>        {/* not closed: needs <img ... /> */}
    <p>Hello</p>
  </div>
);
```

Self-close void elements (`<img />`, `<input />`, `<br />`) and check that every opening tag has its closing tag. Auto-formatting with Prettier usually reveals the mismatch.

## Cause: a stray comment or element after the root

A JSX comment or element placed after the closing root tag counts as a sibling:

```jsx
return (
  <div>...</div>
  {/* footer */}      // sibling: move it inside the div
);
```

## Cause: returning an array (alternative)

Components can also return an array of elements, each with a key. This is valid but less readable than a fragment:

```jsx
return [<li key="a">A</li>, <li key="b">B</li>];
```

## Vue, Svelte, Astro

Vue 3 templates and Svelte components allow multiple root nodes, so this error is specific to JSX/TSX. If you see it in a `.vue` file, it's coming from JSX in a render function.
