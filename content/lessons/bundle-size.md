---
slug: bundle-size
title: "Bundle size"
topic: bundles
kind: task
summary: "Make JavaScript bundles smaller with tree shaking, minification, careful dependencies and no code for browsers you don't support."
goal: "Shrink a bundle with tree shaking and minification, spot heavy dependencies, and stop shipping unneeded polyfills."
requires: [code-splitting]
aliases: [tree-shaking-dead-code, build-time-minification, auditing-bundle-dependencies, removing-legacy-polyfills]
api: ["sideEffects", "esbuild --minify"]
tags: [javascript, tree-shaking, minification, dependencies]
related: [code-splitting, javascript-cost, compression]
---
## Why you need it

> **Key idea:** most bundles carry code that **never runs**.

The café's menu code imports a helper file with price formatting, sorting, grouping and a nutrition
table. The home page only formats a price. Its bundle also includes a date library used for one date,
and code that makes modern JavaScript work in browsers nobody has used for years.

Every byte of it is downloaded, parsed and compiled on every visit (lesson 10.2). This lesson removes
what isn't needed: unused code, extra characters, heavy dependencies and old-browser code.

## Try it

Here is the helper file and the page that uses one of its four functions:

```javascript
// menu-utils.js (bodies of the last three shortened here)
export function formatPrice(cents) {
  return '$' + (cents / 100).toFixed(2);
}
export function sortByPrice(items) { /* ... */ }
export function groupByCategory(items) { /* ... */ }
export function buildNutritionTable(items) { /* ... */ }
```

```javascript
// main.js
import { formatPrice } from './menu-utils.js';

document.querySelector('#price').textContent = formatPrice(450);
```

Bundled with esbuild (`npx esbuild main.js --bundle --format=esm --outfile=out.js`), the output was
167 bytes and contained **only** `formatPrice`:

```javascript
// out.js
// menu-utils.js
function formatPrice(cents) {
  return "$" + (cents / 100).toFixed(2);
}

// main.js
document.querySelector("#price").textContent = formatPrice(450);
```

The three unused functions are gone. That is **tree shaking**.

## Tree shaking

> **Key idea:** tree shaking needs **ES modules**: static `import` and `export`.

web.dev calls tree shaking a form of dead code elimination: the bundler follows your imports and
leaves out exports nobody uses. It only works when it can see, before running anything, exactly what
is imported. ES modules (`import`/`export`) allow that; CommonJS (`require`/`module.exports`), the
older Node.js style, mostly does not.

The same helpers written as CommonJS and loaded with `const utils = require('./menu-utils.cjs')` gave
a bundle of **1079 bytes**, with all four functions included, because the bundler cannot tell which
properties of `utils` will be used.

So:

- prefer libraries that publish ES modules,
- import only what you use: `import { formatPrice } from ...`, not the whole library,
- in your own `package.json`, `"sideEffects": false` tells bundlers such as webpack that your files do
  nothing when imported except define exports, so unused ones can be dropped. Files that do have side
  effects, such as CSS imports, must be listed: `"sideEffects": ["**/*.css"]`.

## Minification

> **Key idea:** minification removes what **people** need and **machines** don't.

MDN describes minification as removing unnecessary or redundant data without changing how the code
works: comments, spaces, line breaks, and long variable names. The same bundle with `--minify`:

```javascript
// out.min.js
function r(o){return"$"+(o/100).toFixed(2)}document.querySelector("#price").textContent=r(450);
```

96 bytes instead of 167. Bundlers do this automatically in production builds. Minification is not the
same as **compression** (lesson 14.1): compression shrinks the bytes on the network and is undone by
the browser, while minified code stays smaller, also for parsing.

## Dependencies

> **Key idea:** check what each **dependency** costs before you add it.

Third-party packages are often the largest part of a bundle. Ways to keep them in check:

- **Look before you install.** Many sites show a package's bundled size; a small helper can pull in
  hundreds of kilobytes.
- **Look at the bundle.** Bundle analysers (for example esbuild's `--metafile` with its analyser,
  `rollup-plugin-visualizer` or `webpack-bundle-analyzer`) draw a map of what takes space.
- **Replace heavy packages** with built-in browser features where possible: `Intl.DateTimeFormat` and
  `Intl.NumberFormat` cover much of what date and number libraries are used for.
- **Remove what you no longer use.** Old features often leave their dependencies behind.

## Code for old browsers

> **Key idea:** don't ship **polyfills** for browsers you don't support.

A **polyfill** is code that adds a missing feature to an old browser. **Transpiling** rewrites modern
JavaScript into older syntax. Both make code larger: web.dev notes that transpiled output is usually
larger than the source. If your build targets very old browsers, every visitor on a modern browser
downloads and runs code they don't need.

Set your build's browser targets to what your visitors actually use, for example with a `browserslist`
query or your bundler's `target` option. web.dev's article on serving modern code now opens with a note
that its older module/nomodule technique is no longer recommended, because modern browsers support the
features. Lighthouse's **Legacy JavaScript** insight lists polyfills and transforms it thinks are
unnecessary.

> **You might think:** compression makes bundle size unimportant.
>
> **Actually:** compression only shrinks the download. The browser still parses, compiles and runs the
> **full** code.

## Common mistakes

- **Importing a whole library for one function.** Import the function, from an ES module build.
- **CommonJS dependencies in a front-end bundle.** They mostly can't be tree-shaken.
- **`"sideEffects": false` with CSS imports.** The CSS disappears; list side-effect files instead.
- **Build targets that include ancient browsers.** Everyone pays for their polyfills.

## Recap

- Tree shaking drops unused exports, but only with ES modules; the CommonJS version kept all four
  functions (1079 vs 167 bytes).
- Minification removes spaces, comments and long names; 167 bytes became 96.
- Check each dependency's cost and use a bundle analyser to see what takes space.
- Target the browsers your visitors use, so you don't ship unneeded polyfills.
- Compression doesn't replace any of this: the browser runs the full code.

**The café's JavaScript is now small and split.** Next, lesson 12.3 puts Track 2 together and measures
the café page again.
