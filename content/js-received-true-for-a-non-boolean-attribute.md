---
error: "Warning: Received `true` for a non-boolean attribute"
error_full: |
  Warning: Received `true` for a non-boolean attribute `active`.

  If you want to write it to the DOM, pass a string instead: active="true" or active={value.toString()}.
cat: javascript
description: "A custom prop with a boolean value reached a real DOM element, and React won't write a boolean to an unknown HTML attribute. Stop forwarding the prop to the DOM (styled-components transient $props, destructuring) or convert it to a string."
tldr: "With styled-components, prefix styling-only props with `$` (`<Button $active={isActive}>` and use `props.$active` in the styles). In your own components, pull the prop out before spreading: `const { active, ...rest } = props; return <button {...rest} />`. If you really want the attribute in the HTML, use a string or a `data-` attribute: `data-active={String(active)}`."
keywords: react warning received true for a non-boolean attribute received false for a non-boolean attribute styled-components transient props $ shouldforwardprop emotion spread props dom attribute data- attribute
related: [js-react-does-not-recognize-the-prop-on-a-dom-element, js-each-child-in-a-list-should-have-a-unique-key-prop, js-objects-are-not-valid-as-a-react-child]
---
## What it means

React passes unknown props on host elements (`<div>`, `<button>`, `<a>`) through to the DOM as attributes. HTML attributes are strings, and React only accepts booleans for attributes it knows are boolean (`disabled`, `checked`, `hidden`...). For anything else it warns and drops the value. `Received false for a non-boolean attribute` is the same warning for `false`.

The warning is usually a sign that a component meant for styling or logic leaked its props onto the DOM.

## Cause 1: styled-components (most common)

styled-components forwards props to the underlying HTML element when it's a valid attribute name or not filtered:

```jsx
const Tab = styled.button`
  color: ${(p) => (p.active ? "blue" : "gray")};
`;
<Tab active={isActive}>Home</Tab>   // warning: active reaches <button>
```

Fix: use a **transient prop** (prefix `$`), which styled-components never passes to the DOM (v5.1+):

```jsx
const Tab = styled.button`
  color: ${(p) => (p.$active ? "blue" : "gray")};
`;
<Tab $active={isActive}>Home</Tab>
```

Or filter explicitly:

```jsx
const Tab = styled.button.withConfig({
  shouldForwardProp: (prop) => prop !== "active",
})`...`;
```

Emotion and MUI's `styled()` use the same `shouldForwardProp` option:

```jsx
const Tab = styled("button", { shouldForwardProp: (prop) => prop !== "active" })(
  ({ active }) => ({ color: active ? "blue" : "gray" })
);
```

## Cause 2: spreading all props onto a DOM element

```jsx
function Card(props) {
  return <div className="card" {...props} />;   // forwards `elevated`, `active`, ...
}
<Card elevated />
```

Destructure the custom props first:

```jsx
function Card({ elevated, active, ...rest }) {
  return <div className={elevated ? "card card--elevated" : "card"} {...rest} />;
}
```

## Cause 3: you want the attribute in the HTML

Use a string, as the warning suggests, or better a `data-*` attribute, which is valid HTML and easy to target in CSS:

```jsx
<li data-active={String(isActive)}>Home</li>
```

```css
li[data-active="true"] { font-weight: bold; }
```

For ARIA attributes use strings too: `aria-expanded={open ? "true" : "false"}` (React also accepts booleans for `aria-*`).

## Cause 4: conditional values that evaluate to a boolean

```jsx
<a href={url} target={external && "_blank"}>
```

When `external` is `false` this passes `false` to `target`. Use `undefined` to omit the attribute:

```jsx
<a href={url} target={external ? "_blank" : undefined}>
```

## Related

Unknown camelCase props trigger the sibling warning [React does not recognize the prop on a DOM element](/javascript/js-react-does-not-recognize-the-prop-on-a-dom-element/); the fixes are the same.
