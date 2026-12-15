---
error: "SyntaxError: Unexpected identifier"
error_full: |
  Uncaught SyntaxError: Unexpected identifier 'name'
  SyntaxError: Unexpected identifier
  SyntaxError: unexpected token: identifier
cat: javascript
description: "The JavaScript parser found a name (variable, keyword-like word) where the grammar doesn't allow one. Usually a missing comma, operator or quote just before it, a typo in a keyword, or TypeScript syntax run as plain JavaScript."
tldr: "Look at the line and column in the error and check the token right **before** the named identifier: add the missing `,` between object properties or array items, the missing `+` in string concatenation, or fix the keyword typo (`function`, `const`). If the code has TypeScript (`type`, `interface`, `: string`), compile it with tsc/tsx instead of running it directly."
keywords: javascript syntaxerror unexpected identifier missing comma object literal string concatenation typo keyword typescript type interface node chrome firefox unexpected token identifier
related: [js-syntaxerror-missing-after-argument-list, js-syntaxerror-unexpected-end-of-input, node-cannot-use-import-statement-outside-a-module]
---
## What it means

The code failed to **parse**, so nothing in that file ran. The parser read a valid identifier but at a point where it expected something else, such as a comma, an operator or `)`. Chrome and Node usually include the name: `Unexpected identifier 'name'`. Firefox says `unexpected token: identifier`.

The problem is almost always just **before** the reported word.

## Cause 1: missing comma in an object or array

```js
const user = {
  id: 1
  name: "Ana",      // SyntaxError: Unexpected identifier 'name'
};

const list = ["a" "b"];   // Unexpected string (similar error)
```

Add the comma after `id: 1`. The same happens in function arguments: `fn(a b)`.

## Cause 2: missing operator in string concatenation

```js
const msg = "Hello " name + "!";   // Unexpected identifier 'name'
```

Fix with `+` or, better, a template literal:

```js
const msg = `Hello ${name}!`;
```

A quote that closes early does the same thing: `'It's here'` ends the string after `It`, and `s` becomes an unexpected identifier. Use `"It's here"` or escape it: `'It\'s here'`.

## Cause 3: a typo in a keyword

Keywords are case-sensitive and can't be misspelled:

```js
Const total = 5;          // Unexpected identifier 'total'
funtion add(a, b) {}      // Unexpected identifier 'add'
retrun x;                 // Unexpected identifier 'x'
```

The parser reads `Const` or `funtion` as an ordinary variable name, then chokes on the next word.

## Cause 4: TypeScript or other non-JS syntax

Running `.ts` code (or code copied from a TypeScript example) with plain Node or in a `<script>` tag:

```js
type Props = { title: string };    // Unexpected identifier 'Props'
interface User { id: number }      // Unexpected identifier 'User'
```

Either remove the type syntax or run it through TypeScript:

```bash
npx tsc file.ts && node file.js
npx tsx file.ts        # runs TypeScript directly
```

Recent Node versions can strip simple types natively, but `.js` files are always parsed as JavaScript.

## Cause 5: a property name with spaces or dashes

```js
const headers = { Content-Type: "json" };   // error
const person  = { first name: "Ana" };     // Unexpected identifier 'name'
```

Quote such keys: `{ "Content-Type": "json" }`.

## Cause 6: the file isn't the JavaScript you think

If the error points at line 1 of a bundle or script URL, the server may be returning something else: an HTML page, a template that wasn't rendered, or a file with a BOM or merge-conflict markers. Open the script URL directly in the browser to see what it serves. A response starting with `<` gives a different error, see [Unexpected token '<'](/javascript/js-uncaught-syntaxerror-unexpected-token-lt/).

## Finding it quickly

```bash
node --check app.js
```

`node --check` parses without running and prints the exact line with a caret. Editors with ESLint or the TypeScript language service underline the spot as you type.
