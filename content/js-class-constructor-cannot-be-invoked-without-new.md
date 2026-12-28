---
error: "TypeError: Class constructor X cannot be invoked without 'new'"
error_full: |
  TypeError: Class constructor A cannot be invoked without 'new'
  TypeError: Class constructor Base cannot be invoked without 'new'
cat: javascript
description: "A JavaScript class was called like a normal function. Either `new` is missing in your code, or your code is compiled to ES5 and extends a real ES6 class. Add `new`, or raise the compile target to ES2015 or later."
tldr: "Add `new`: `const a = new A()`, and in callbacks `items.map(v => new A(v))`. If you didn't call it yourself and the error comes from `class X extends Y`, your build turns classes into ES5 functions: set `\"target\": \"ES2015\"` or later in `tsconfig.json`, or update Babel to 7.9 or later, then rebuild."
keywords: javascript typeerror class constructor cannot be invoked without new typescript target es5 babel extends es6 class super reflect.construct tsconfig
related: [js-typeerror-is-not-a-constructor, js-is-not-a-function, js-cannot-read-properties-of-undefined]
---
## What it means

Old-style constructor functions could be called with or without `new`. ES6 classes can't: calling one without `new` always throws. The name in the message is the class that was called.

## Cause 1: `new` is missing

```js
class User {
  constructor(name) { this.name = name; }
}

const u = User('Ada');      // TypeError
const u = new User('Ada');  // correct
```

## Cause 2: the class is passed as a callback

`map` and similar functions call whatever you give them without `new`:

```js
['Ada', 'Linus'].map(User);                  // TypeError
['Ada', 'Linus'].map(name => new User(name)); // correct
```

The same happens when you hand a class to a library that expects a function or an instance. Check its documentation: it may want `new Plugin()` or `() => new Plugin()` instead of `Plugin`.

## Cause 3: ES5 output extends an ES6 class

This is the confusing one, because your source code looks right:

```ts
import { Base } from 'some-library';

class Child extends Base {}
new Child();   // Class constructor Base cannot be invoked without 'new'
```

When TypeScript compiles to ES5, `class Child` becomes a function that calls the parent roughly like `Base.call(this)`. If the library ships real ES6 classes, that call isn't allowed. The fix is to stop compiling classes away.

**TypeScript**, in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2015"
  }
}
```

Any later target works as well. Check that your bundler or test runner really uses this file and doesn't set its own target.

**Babel**: since version 7.9, its ES5 output uses `Reflect.construct`, which can extend real classes. If you see this error with Babel, update `@babel/core` and `@babel/preset-env`. You can also choose targets that support classes, so they aren't compiled at all:

```json
{
  "presets": [["@babel/preset-env", { "targets": { "node": "current" } }]]
}
```

Then delete the old build output and build again.

If you must ship ES5, compile the library too, so that both sides are functions.

## Cause 4: old inheritance code with a class as parent

```js
function Child() {
  Base.call(this);          // TypeError if Base is a class
}
Child.prototype = Object.create(Base.prototype);
```

Rewrite it as a class:

```js
class Child extends Base {
  constructor() {
    super();
  }
}
```

If you can't, `Reflect.construct` creates the parent correctly:

```js
function Child() {
  return Reflect.construct(Base, [], new.target);
}
Object.setPrototypeOf(Child.prototype, Base.prototype);
Object.setPrototypeOf(Child, Base);
```

## Built-in classes

Built-ins give a slightly different message for the same mistake: `Constructor Map requires 'new'` or `Promise constructor cannot be invoked without 'new'`. `Constructor Map requires 'new'` also appears when ES5 output extends `Map`, and the fix is the same as in cause 3.

## If you want to allow calls without `new`

Export a small factory function next to the class:

```js
export const createUser = (...args) => new User(...args);
```
