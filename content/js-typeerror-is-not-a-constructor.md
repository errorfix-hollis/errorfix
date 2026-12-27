---
error: "TypeError: X is not a constructor"
error_full: |
  Uncaught TypeError: Foo is not a constructor
  TypeError: _axios.default is not a constructor
  TypeError: OpenAI is not a constructor
cat: javascript
description: "You used `new` on something that isn't a class or constructor function: usually a wrong import (default vs named, CommonJS vs ESM), an arrow function, or a value that is undefined at that moment. Here's how to find which and fix it."
tldr: "Log what you're calling `new` on: `console.log(typeof Foo, Foo)`. If it's an object with the class inside, fix the import: `import { Foo } from 'pkg'` vs `import Foo from 'pkg'`, or `const { Foo } = require('pkg')` vs `require('pkg').default`. Don't use `new` with arrow functions or plain object methods. If it's `undefined`, look for a circular import or a typo."
keywords: javascript typeerror is not a constructor new class default import named import require default esm commonjs arrow function circular import typescript esmoduleinterop
related: [js-is-not-a-function, js-requested-module-does-not-provide-an-export-named, js-ts1259-can-only-be-default-imported-using-the-esmoduleinterop-flag]
---
## What it means

`new X()` only works if `X` is a class or a regular `function` (anything with an internal `[[Construct]]` method). The error means `X` at that moment is something else: an object, `undefined`, an arrow function, a string, a module namespace. The fix starts with seeing what `X` really is:

```js
console.log(typeof Foo, Foo);
```

## Cause 1: default vs named import mismatch

The most common cause. If the library exports `export class Client {}` (named) and you write a default import, you get `undefined` or the module object:

```js
// Library: export class Client { ... }
import Client from 'lib';        // wrong: no default export
import { Client } from 'lib';    // right

// Library: export default class Client { ... }
import { Client } from 'lib';    // wrong
import Client from 'lib';        // right
```

In CommonJS, the same mistake looks like:

```js
const Client = require('lib');          // you got { Client: [class] } or { default: [class] }
const { Client } = require('lib');      // named export
const Client = require('lib').default;  // ESM default export loaded from CJS
```

If `console.log` shows `{ default: [class X] }`, add `.default`. Messages like `_lib.default is not a constructor` come from Babel/TypeScript output and mean the default import resolved to nothing; switch to a named import, or enable `esModuleInterop` in `tsconfig.json` for CommonJS packages.

Major-version upgrades often change this. For example, the OpenAI Node SDK v4 uses `import OpenAI from 'openai'; new OpenAI()`, while v3 used `new Configuration()` / `new OpenAIApi()`. Check the README for the version in your `package.json`.

## Cause 2: arrow functions and methods can't be constructors

```js
const Point = (x, y) => { this.x = x; this.y = y; };
new Point(1, 2);   // TypeError: Point is not a constructor

// Use a class (or a regular function)
class Point {
  constructor(x, y) { this.x = x; this.y = y; }
}
```

Object shorthand methods (`{ make() {} }`), async functions and generator functions can't be used with `new` either.

## Cause 3: the value is undefined because of a circular import

If `a.js` imports `b.js` and `b.js` imports `a.js`, one of them sees the other's exports before they're initialised. With CommonJS you get `undefined`; with ESM you usually get `Cannot access 'X' before initialization`. Move the shared class into its own module, or construct it lazily inside a function instead of at module top level.

## Cause 4: you overwrote the name

```js
let Date = '2024-01-01';
new Date();   // TypeError: Date is not a constructor
```

Also check for variables named after globals such as `Map`, `Image`, `URL`, `Event`, or a parameter that shadows the imported class.

## Cause 5: wrong object path or a factory function

Some libraries export a factory, not a class: `const app = express()`, not `new express.App()`. Others nest classes: `new google.maps.Map(...)` only works after the Maps script has loaded. Check the API docs for whether `new` is expected.

## Cause 6: bundler or browser globals

A library loaded via a `<script>` tag exposes a global (e.g. `window.Chart`). If you also `import` it, or the script hasn't loaded yet when your code runs, the name can be the wrong thing. Use one loading method and run code after load (`defer`, or `DOMContentLoaded`).
