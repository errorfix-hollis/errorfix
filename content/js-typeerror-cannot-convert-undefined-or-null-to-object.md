---
error: "TypeError: Cannot convert undefined or null to object"
error_full: |
  Uncaught TypeError: Cannot convert undefined or null to object
      at Function.keys (<anonymous>)
      at renderList (App.js:14:17)
cat: javascript
description: "You passed `undefined` or `null` to a built-in that needs an object, most often `Object.keys()`, `Object.values()`, `Object.entries()` or `Object.assign()`. The data you expected hasn't loaded or is missing."
tldr: "Find the `Object.keys/values/entries/assign` call in the stack trace and guard its argument: `Object.keys(data ?? {})`, or return early with `if (!data) return null;`. Then fix why the value is `undefined` (async data not loaded yet, wrong property name, API returned null)."
keywords: javascript typeerror cannot convert undefined or null to object object.keys object.entries object.values object.assign react undefined api null fetch
related: [js-cannot-read-properties-of-undefined, js-typeerror-cannot-destructure-property-of-undefined, js-typeerror-is-not-iterable]
---
## What it means

`Object.keys`, `Object.values`, `Object.entries`, `Object.assign` (target), `Object.getOwnPropertyNames` and similar functions first convert their argument to an object. Every value can be converted except `undefined` and `null`, so they throw:

```js
Object.keys(undefined);   // TypeError: Cannot convert undefined or null to object
Object.entries(null);     // same
Object.assign(null, {});  // same
```

Firefox words it as `TypeError: can't convert undefined to object`. The stack trace's first line (`at Function.keys`, `at Function.entries`) tells you which function failed.

## Cause 1: async data not loaded yet (React, Vue)

```jsx
const [user, setUser] = useState();          // undefined
useEffect(() => { fetch("/api/me").then(r => r.json()).then(setUser); }, []);

return Object.entries(user.settings).map(...); // crashes on first render
```

Fix: give state a sensible initial value, or guard:

```jsx
const [user, setUser] = useState(null);
if (!user) return <p>Loading…</p>;
return Object.entries(user.settings ?? {}).map(([k, v]) => <Row key={k} name={k} value={v} />);
```

## Cause 2: the property doesn't exist

A typo or a different API shape gives `undefined`:

```js
const res = await fetch("/api/stats").then(r => r.json());
console.log(res);                       // check the real shape
Object.keys(res.data.counts);           // maybe it's res.counts
```

Paste the response into the [JSON formatter](/tools/json-formatter/) to see the structure. Use optional chaining plus a default when the field is truly optional:

```js
const counts = res?.data?.counts ?? {};
Object.keys(counts);
```

## Cause 3: API or JSON returned `null`

`JSON.parse("null")` is `null`, and many APIs return `null` for "no data". `typeof null === "object"`, so a `typeof x === "object"` check doesn't protect you:

```js
if (x && typeof x === "object") {
  Object.keys(x);
}
```

## Cause 4: Object.assign / spread target

```js
Object.assign(options, defaults);       // throws if options is null/undefined
```

Use a fresh object as target, or spread (spreading `null`/`undefined` is allowed):

```js
const merged = Object.assign({}, defaults, options);
const merged2 = { ...defaults, ...options };
```

## Cause 5: inside a library

If the stack points into `node_modules` (a chart library, form library, i18n), you're usually passing it `undefined` for a required option such as `data`, `initialValues` or `resources`. Check the call site in your code that's closest to the top of the trace and make sure that argument is an object.

## Debugging tip

Log right before the failing line:

```js
console.log("value:", value, typeof value);
```

If it's `undefined` only on the first run, it's a loading/timing issue (Cause 1). If it's always `undefined`, it's a wrong path (Cause 2).
