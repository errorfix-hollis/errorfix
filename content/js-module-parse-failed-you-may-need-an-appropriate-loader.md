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

Out of the box, webpack only understands JavaScript and JSON (since 5.109 also plain CSS and, on Node.js 22.6+, TypeScript, but still not JSX or images). Everything else has to go through a **loader** or asset rule configured in `module.rules`. The error shows the file and the position of the first character the parser choked on, e.g. the `<` of JSX, a `:` of a TypeScript type, or `.` of a CSS selector. "currently no loaders are configured to process this file" means no rule's `test` matched that path.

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

## Cause 6: a CSS loader is missing or in the wrong order

`style-loader` alone doesn't parse CSS, so `use: ['style-loader']` still ends in this error; it needs `css-loader` too. `use` arrays run **right to left**, so the order must be `['style-loader', 'css-loader']`. The reverse order fails with a different message: `Module build failed (from ./node_modules/css-loader/...)`.

## Cause 7: `'import' and 'export' may appear only with 'sourceType: module'`

If that's the first line of the error, the nearest `package.json` says `"type": "commonjs"`, which recent versions of `npm init -y` write by default. webpack then refuses `import`/`export` in your `.js` files. Remove the line. (`"type": "module"` works too, but then a config that uses `module.exports` must be renamed to `webpack.config.cjs`.)

After changing the config, restart the dev server: webpack doesn't reload its own config.
