---
error: "'React' must be in scope when using JSX"
error_full: |
  error  'React' must be in scope when using JSX  react/react-in-jsx-scope
cat: javascript
description: "ESLint's `react/react-in-jsx-scope` rule (or an old JSX transform) expects `import React from 'react'` in every file with JSX. With React 17+ and the new JSX transform that import is no longer needed, so the rule is outdated for your setup."
tldr: "On React 17+, extend `plugin:react/jsx-runtime` in `.eslintrc` (`extends: ['plugin:react/recommended', 'plugin:react/jsx-runtime']`), or in flat config add `reactPlugin.configs.flat['jsx-runtime']`, or turn off `react/react-in-jsx-scope`. If you get `React is not defined` at runtime, your compiler uses the classic transform: set `\"jsx\": \"react-jsx\"` in tsconfig or Babel `runtime: 'automatic'`, or add `import React from 'react'`."
keywords: react must be in scope when using jsx react/react-in-jsx-scope eslint jsx-runtime new jsx transform react 17 react is not defined eslint-plugin-react flat config tsconfig jsx react-jsx
related: [js-referenceerror-is-not-defined, js-ts17004-cannot-use-jsx-unless-the-jsx-flag-is-provided, js-adjacent-jsx-elements-must-be-wrapped-in-an-enclosing-tag]
---
## What it means

Before React 17, JSX like `<div />` compiled to `React.createElement("div")`, so `React` had to be imported in every file. React 17 introduced the *new JSX transform*: the compiler now inserts `import { jsx } from "react/jsx-runtime"` automatically, and the manual import is unnecessary.

The message comes from the ESLint rule `react/react-in-jsx-scope` in `eslint-plugin-react`. Its `recommended` config still enables that rule, so it fires in modern projects that are actually fine.

## Fix 1: use the plugin's jsx-runtime config (legacy `.eslintrc`)

```json
{
  "extends": [
    "eslint:recommended",
    "plugin:react/recommended",
    "plugin:react/jsx-runtime"
  ],
  "settings": { "react": { "version": "detect" } }
}
```

`plugin:react/jsx-runtime` disables `react-in-jsx-scope` and `jsx-uses-react`. It must come after `plugin:react/recommended`.

## Fix 2: flat config (`eslint.config.js`, ESLint 9)

```js
import react from "eslint-plugin-react";

export default [
  react.configs.flat.recommended,
  react.configs.flat["jsx-runtime"],
  {
    files: ["**/*.{js,jsx}"],   // without this, ESLint 9 skips .jsx files
    settings: { react: { version: "detect" } },
  },
];
```

## Fix 3: just turn the rule off

```json
{
  "rules": {
    "react/react-in-jsx-scope": "off",
    "react/jsx-uses-react": "off"
  }
}
```

## Check that your build really uses the new transform

Disabling the lint rule is only correct if the compiler uses the automatic runtime. If it doesn't, the app crashes at runtime with `ReferenceError: React is not defined`. Create React App 4+, Next.js and Vite's React plugin use it by default. Otherwise configure it:

TypeScript (`tsconfig.json`):

```json
{
  "compilerOptions": {
    "jsx": "react-jsx"
  }
}
```

`"jsx": "react"` is the classic transform that needs `React` in scope.

Babel:

```json
{
  "presets": [["@babel/preset-react", { "runtime": "automatic" }]]
}
```

esbuild: `--jsx=automatic`.

## Fix 4: on an older React

The new transform needs React 17, or one of the releases it was backported to (16.14.0, 15.7.0, 0.14.10). On anything older, keep the rule on and import React in every JSX file:

```jsx
import React from "react";

export default function App() {
  return <h1>Hello</h1>;
}
```

## Related TypeScript error

With `"jsx": "react"` in tsconfig you may also see TS2686: *'React' refers to a UMD global, but the current file is a module*. The same fix applies: switch to `"jsx": "react-jsx"` or import React.
