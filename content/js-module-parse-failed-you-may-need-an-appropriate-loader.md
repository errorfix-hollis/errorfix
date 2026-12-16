---
error: "Module parse failed: Unexpected token. You may need an appropriate loader to handle this file type"
error_full: |
  ERROR in ./src/App.jsx 5:2
  Module parse failed: Unexpected token (5:2)
  You may need an appropriate loader to handle this file type, currently no loaders are configured to process this file. See https://webpack.js.org/concepts#loaders
cat: javascript
description: "webpack tried to parse a file as plain JavaScript, but it contains something its parser doesn't understand (JSX, TypeScript, CSS, an image, or newer syntax) and no loader rule matched the file to transform it first."
tldr: "Add a `module.rules` entry for that file type, e.g. `{ test: /\\.[jt]sx?$/, exclude: /node_modules/, use: 'babel-loader' }` with `@babel/preset-react`, `ts-loader` for `.ts`, `['style-loader','css-loader']` for `.css`, or `type: 'asset/resource'` for images. Check that `test`, `include` and `exclude` actually match the failing path."
keywords: webpack module parse failed unexpected token you may need an appropriate loader to handle this file type no loaders are configured babel-loader ts-loader css-loader jsx optional chaining
related: [js-module-not-found-error-cant-resolve, js-syntaxerror-unexpected-token-export, js-uncaught-syntaxerror-unexpected-token-lt]
---
## What it means

Out of the box, webpack only understands JavaScript (and JSON). Everything else has to go through a **loader** configured in `module.rules`. The error shows the file and the position of the first character the parser choked on, e.g. the `<` of JSX, a `:` of a TypeScript type, or `.` of a CSS selector. "currently no loaders are configured to process this file" means no rule's `test` matched that path.

## Cause 1: JSX without babel-loader

```bash
npm i -D babel-loader @babel/core @babel/preset-env @babel/preset-react
```

```js
// webpack.config.js
module.exports = {
  module: {
    rules: [
      {
        test: /\.(js|jsx)$/,
        exclude: /node_modules/,
        use: 'babel-loader',
      },
    ],
  },
  resolve: { extensions: ['.js', '.jsx'] },
};
```

```json
// babel.config.json
{ "presets": ["@babel/preset-env", ["@babel/preset-react", { "runtime": "automatic" }]] }
```

Common slip: the rule only tests `/\.js$/` while the file is `App.jsx`.

## Cause 2: TypeScript files

```bash
npm i -D ts-loader typescript
```

```js
rules: [{ test: /\.tsx?$/, use: 'ts-loader', exclude: /node_modules/ }],
resolve: { extensions: ['.ts', '.tsx', '.js'] },
```

For `.tsx`, also set `"jsx"` in `tsconfig.json` (e.g. `"react-jsx"`). Alternatively use `babel-loader` with `@babel/preset-typescript`.

## Cause 3: CSS, images and fonts

```bash
npm i -D style-loader css-loader
```

```js
rules: [
  { test: /\.css$/i, use: ['style-loader', 'css-loader'] },
  { test: /\.(png|jpe?g|gif|svg|webp)$/i, type: 'asset/resource' },
  { test: /\.(woff2?|ttf|eot)$/i, type: 'asset/resource' },
]
```

`type: 'asset/resource'` is webpack 5's built-in asset handling; on webpack 4 use `file-loader` / `url-loader` instead. For SCSS add `sass-loader` and `sass` after `css-loader`.

## Cause 4: the file is excluded from the rule

If the failing path is inside `node_modules` (or a linked monorepo package), your `exclude: /node_modules/` or `include: path.resolve(__dirname, 'src')` keeps it out of babel-loader. Packages that ship untranspiled JSX/TS — typically workspace packages — need to be included:

```js
{
  test: /\.[jt]sx?$/,
  include: [path.resolve(__dirname, 'src'), path.resolve(__dirname, '../shared')],
  use: 'babel-loader',
}
```

## Cause 5: modern syntax on old webpack

If the position points at `?.`, `??` or another newer operator in a dependency, you're probably on **webpack 4**, whose parser doesn't support optional chaining or nullish coalescing. Best fix: upgrade to webpack 5 (or the matching newer version of Create React App / your framework). Otherwise transpile that package with babel-loader as in Cause 4.

## Cause 6: wrong loader order

`use` arrays run **right to left**. `['css-loader', 'style-loader']` is wrong; it must be `['style-loader', 'css-loader']` so `css-loader` runs first.

After changing the config, restart the dev server: webpack doesn't reload its own config.
