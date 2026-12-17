---
error: "BREAKING CHANGE: webpack < 5 used to include polyfills for node.js core modules by default."
error_full: |
  Module not found: Error: Can't resolve 'crypto' in '/app/node_modules/some-lib/lib'

  BREAKING CHANGE: webpack < 5 used to include polyfills for node.js core modules by default.
  This is no longer the case. Verify if you need this module and configure a polyfill for it.

  If you want to include a polyfill, you need to:
  	- add a fallback 'resolve.fallback: { "crypto": require.resolve("crypto-browserify") }'
  	- install 'crypto-browserify'
  If you don't want to include a polyfill, you can use an empty module like this:
  	resolve.fallback: { "crypto": false }
cat: javascript
description: "Webpack 5 stopped bundling browser shims for Node core modules (crypto, stream, buffer, path, os...). A package in your browser build imports one of them, so you must add a polyfill, stub it out, or use a browser-friendly package."
tldr: "First check whether a browser version of the package exists. Otherwise add `resolve.fallback` in webpack config, e.g. `{ crypto: require.resolve('crypto-browserify'), stream: require.resolve('stream-browserify'), buffer: require.resolve('buffer/') }` and `npm install crypto-browserify stream-browserify buffer`, or `{ fs: false }` for modules that aren't needed. With Create React App 5, apply it via craco or react-app-rewired, or use node-polyfill-webpack-plugin."
keywords: webpack 5 breaking change polyfills node.js core modules resolve.fallback crypto-browserify stream-browserify buffer process create react app react-scripts 5 craco react-app-rewired node-polyfill-webpack-plugin can't resolve crypto stream
related: [js-module-not-found-error-cant-resolve, js-referenceerror-process-is-not-defined, js-nextjs-module-not-found-cant-resolve-fs]
---
## What it means

Webpack 4 silently replaced Node built-ins like `crypto`, `stream`, `buffer`, `path`, `os`, `http` and `util` with browser shims. Webpack 5 removed that. When anything in your browser bundle imports one of them, webpack now fails with this message and tells you which module (`crypto` in the example) it couldn't resolve.

Typical triggers: upgrading to `react-scripts` 5 (Create React App), Angular 12+, or Vue CLI 5, with libraries such as web3/ethers v5 dependencies, `jsonwebtoken`, `request`, or anything written for Node.

## Fix 1: use the browser package instead

Often the real fix is not a polyfill:

- `jsonwebtoken` is Node-only; use `jose` or `jwt-decode` in the browser.
- Anything with secrets (DB drivers, AWS secret keys, `fs`) should run on a server, not in the bundle.
- Check the library's docs or `package.json` for a `browser` build and import that.

## Fix 2: add the polyfills with resolve.fallback

Install shims for the modules named in the errors:

```bash
npm install --save-dev crypto-browserify stream-browserify buffer process
```

```js
// webpack.config.js
const webpack = require('webpack');

module.exports = {
  // ...
  resolve: {
    fallback: {
      crypto: require.resolve('crypto-browserify'),
      stream: require.resolve('stream-browserify'),
      buffer: require.resolve('buffer/'),
      fs: false,          // not needed in the browser: empty module
    },
  },
  plugins: [
    new webpack.ProvidePlugin({
      Buffer: ['buffer', 'Buffer'],
      process: 'process/browser',
    }),
  ],
};
```

`ProvidePlugin` fixes the follow-up runtime errors `Buffer is not defined` and `process is not defined`, which webpack 4 also used to inject. Add only the modules that actually appear in your errors.

## Fix 3: Create React App 5 (react-scripts)

CRA hides its webpack config. Options without ejecting:

**react-app-rewired:**

```bash
npm install --save-dev react-app-rewired
```

```js
// config-overrides.js
module.exports = function override(config) {
  config.resolve.fallback = {
    ...config.resolve.fallback,
    crypto: require.resolve('crypto-browserify'),
    stream: require.resolve('stream-browserify'),
  };
  return config;
};
```

Then replace `react-scripts` with `react-app-rewired` in the `start`, `build` and `test` scripts of `package.json`. `@craco/craco` works the same way via `craco.config.js` (`webpack.configure`).

## Fix 4: polyfill everything with a plugin

```bash
npm install --save-dev node-polyfill-webpack-plugin
```

```js
const NodePolyfillPlugin = require('node-polyfill-webpack-plugin');
module.exports = { plugins: [new NodePolyfillPlugin()] };
```

This is the quickest way but adds the most bundle weight. Prefer Fix 1 or targeted fallbacks for production apps.

## Don't downgrade react-scripts

Pinning `react-scripts@4` brings back webpack 4, but also its old dependencies and known vulnerabilities. Moving the app to Vite is another option; Vite doesn't polyfill Node modules either, so Fix 1 still applies.
