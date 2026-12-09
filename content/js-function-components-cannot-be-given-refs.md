---
error: "Warning: Function components cannot be given refs."
error_full: |
  Warning: Function components cannot be given refs. Attempts to access this ref will fail. Did you mean to use React.forwardRef()?

  Check the render method of `Form`.
      at TextInput (TextInput.jsx:3:20)
      at Form (Form.jsx:8:3)
cat: javascript
description: "A parent passed `ref` to a custom function component that doesn't forward it, so the ref stays null. In React 18 and earlier, wrap the component in forwardRef; in React 19, accept ref as a prop."
tldr: "React 18 and earlier: `const TextInput = React.forwardRef((props, ref) => <input ref={ref} {...props} />)`. React 19: function components get `ref` as a normal prop, so write `function TextInput({ ref, ...props }) { return <input ref={ref} {...props} /> }`. To expose methods instead of a DOM node, use `useImperativeHandle`."
keywords: react function components cannot be given refs attempts to access this ref will fail did you mean to use react.forwardref forwardref ref as prop react 19 useimperativehandle ref null
related: [js-react-does-not-recognize-the-prop-on-a-dom-element, js-cannot-read-properties-of-null, js-invalid-hook-call]
---
## What it means

`ref` is special in React. On a DOM element (`<input ref={r}>`) React sets `r.current` to the DOM node. On a class component it gets the instance. A function component has no instance, so before React 19, React doesn't pass `ref` through as a prop. It drops it and warns, and `ref.current` stays `null`.

```jsx
function TextInput(props) {
  return <input {...props} />;
}

function Form() {
  const inputRef = useRef(null);
  useEffect(() => inputRef.current.focus(), []); // TypeError: inputRef.current is null
  return <TextInput ref={inputRef} />;           // warning
}
```

"Check the render method of `Form`" names the parent passing the ref; the component in the first stack line (`TextInput`) is the one that must forward it.

## Fix 1 (React 18 and earlier): forwardRef

```jsx
import { forwardRef } from "react";

const TextInput = forwardRef(function TextInput(props, ref) {
  return <input ref={ref} {...props} />;
});
```

TypeScript:

```tsx
const TextInput = forwardRef<HTMLInputElement, React.InputHTMLAttributes<HTMLInputElement>>(
  (props, ref) => <input ref={ref} {...props} />
);
```

## Fix 2 (React 19): ref is a prop

React 19 passes `ref` to function components like any other prop, so `forwardRef` isn't needed:

```jsx
function TextInput({ ref, ...props }) {
  return <input ref={ref} {...props} />;
}
```

`forwardRef` still works in React 19. Check your version with `npm ls react`.

## Fix 3: expose methods, not the DOM node

If the parent should call `focus()` or `reset()` without touching the DOM node directly:

```jsx
const TextInput = forwardRef(function TextInput(props, ref) {
  const inner = useRef(null);
  useImperativeHandle(ref, () => ({
    focus: () => inner.current.focus(),
    clear: () => { inner.current.value = ""; },
  }), []);
  return <input ref={inner} {...props} />;
});
```

## Fix 4: wrappers in between (HOCs, memo, styled components, UI libraries)

The ref must be forwarded through every layer. Common cases:

- **`React.memo`:** wrap the forwarded component: `memo(forwardRef(...))`.
- **Higher-order components:** the HOC must forward the ref to the wrapped component, or it gets lost.
- **Component libraries (Radix `asChild`, MUI `component=`, Headless UI, Next.js `Link` with a custom child):** the custom child you pass must forward refs, because the library attaches a ref to it. Wrap your component in `forwardRef` (or accept `ref` as a prop in React 19).

## Fix 5: you don't need a ref on the component

If you only want to call something on mount or pass a value, a prop or a callback is simpler than a ref:

```jsx
<TextInput autoFocus />
<TextInput onReady={(node) => node.focus()} />
```
