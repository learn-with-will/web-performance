---
slug: render-blocking-css
title: "Render-blocking CSS"
topic: rendering-path
kind: task
summary: "Find the stylesheets that hold back the first paint, use media to unblock them, and inline critical CSS."
goal: "Find render-blocking stylesheets, stop the ones the first screen does not need from blocking, and inline critical CSS."
requires: [dom-cssom-render-tree]
aliases: [cssom-and-render-blocking-css, identifying-render-blockers, media-queries-for-stylesheets, inlining-critical-css, async-non-critical-css]
api: ["media", "rel=preload", "renderBlockingStatus"]
tags: [css, render-blocking, critical-css, fcp]
related: [dom-cssom-render-tree, script-loading, lcp-phases]
---
## Why you need it

> **Key idea:** every stylesheet in the `<head>` is a file the first paint **waits** for.

Lesson 3.1 showed that the browser does not paint until it has all the CSS the page needs. On the
café page that means: nothing appears until `styles.css` has downloaded, even though the HTML, with
the café's name and the menu, arrived long before.

That is fine for a small stylesheet on a fast connection. It hurts when the stylesheet is large, when
there are several of them, or when the network is slow. This lesson shows how to see which files
block, and three ways to stop them from blocking.

## Try it

Chrome records, for every file, whether it blocked rendering. Open the café page and run:

```javascript
// console (DevTools)
for (const r of performance.getEntriesByType('resource')) {
  console.log(r.name.split('/').pop(), r.renderBlockingStatus);
}
```

On the café page with a normal `<link rel="stylesheet">` in the `<head>`, the test server gave:

```text
styles.css blocking
```

In the Network panel you can see the same thing: right-click a column header and add the
**Render-blocking** column. In Lighthouse (chapter 5) the **render-blocking** insight lists these
files and estimates what they cost. `renderBlockingStatus` is not available in every browser yet, so
use it as a debugging tool in Chrome, not in production code.

## Stylesheets for other screens

> **Key idea:** a stylesheet whose `media` does not match **does not block**.

The café also has a stylesheet that only matters when someone prints the menu. With a `media`
attribute, the browser knows it is not needed for the screen:

```html
<!-- index.html (head) -->
<link rel="stylesheet" href="styles.css">
<link rel="stylesheet" href="print.css" media="print">
```

In the test, Chrome still **downloaded** `print.css`, but marked it `non-blocking`: the page could be
painted without it. The same works for any media query, for example
`media="(min-width: 60em)"` for styles only wide screens need. If the condition later becomes true,
the browser applies the stylesheet then.

So splitting one large stylesheet by media can shrink what blocks the first paint, at the cost of
more files.

## Critical CSS

> **Key idea:** put the CSS for the **first screen** inside the HTML.

The CSS the visitor needs to see the top of the page is called **critical CSS**. For the café that is
the page margins, the font, and the size of the header; the menu's details and the footer can wait.

If that small amount of CSS is **inlined** in a `<style>` element, it arrives with the HTML, and no
other file has to be waited for before the first paint:

```html
<!-- index.html (head) -->
<style>
  body { margin: 0; font-family: system-ui, sans-serif; }
  .hero { position: relative; height: 60vh; padding: 24px; }
</style>
```

web.dev's guideline is to keep the content needed for the first screen, critical CSS included, under
about **14 KB compressed**. The reason is how a new connection starts: the server can only send about
ten network packets, roughly 14 KB, in the first round trip, and anything more needs another round
trip.

Inlining has a cost: inlined CSS is part of the HTML, so the browser cannot cache it separately and
reuse it on the next page. Keep it small, and let the rest come from a normal cached file. Writing
critical CSS by hand is error-prone; tools such as **Critical** and **Penthouse** extract it
automatically from a page.

## Loading the rest later

> **Key idea:** the non-critical stylesheet can load **without blocking**.

With the critical CSS inlined, the full stylesheet can be loaded in a way that does not block. web.dev
shows this pattern:

```html
<!-- index.html (head) -->
<link rel="preload" href="styles.css" as="style"
      onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="styles.css"></noscript>
```

- `rel="preload" as="style"` downloads the file early without applying it, so it does not block.
- When it has arrived, `onload` turns the link into a normal stylesheet, and the styles apply.
- `this.onload=null` stops the handler from running twice.
- The `<noscript>` line loads the stylesheet normally for visitors who have JavaScript turned off.

On the café page with this pattern, the browser reported `styles.css` as `non-blocking`. web.dev
notes that this is not the standard way to load CSS. A Content Security Policy can also block the
inline `onload`; a small helper library such as loadCSS avoids that.

> **You might think:** making all CSS non-blocking is always faster.
>
> **Actually:** without critical CSS the browser paints **unstyled** content first and then restyles
> it, which looks broken and can move things around. Defer only what the first screen does not need.

## Common mistakes

- **Deferring all CSS without inlining critical CSS.** The visitor sees an unstyled flash, and the page
  shifts when the styles arrive.
- **Inlining a large stylesheet.** It makes every HTML response bigger and cannot be cached. Keep
  inlined CSS to what the first screen needs.
- **Loading print or desktop-only styles without `media`.** They then block the first paint on every
  device for no reason.
- **Chaining stylesheets with `@import`.** The imported file is discovered only after the first one
  arrives, which adds a round trip to the critical path.

## Recap

- Every stylesheet in the `<head>` blocks the first paint until it is downloaded and processed.
- The Render-blocking column, Lighthouse's render-blocking insight and `renderBlockingStatus` show
  which files block.
- A stylesheet with a non-matching `media` downloads but does not block.
- Inline the small critical CSS for the first screen; keep it under about 14 KB compressed.
- Load the rest with `rel="preload"` and `onload`, with a `<noscript>` fallback.

**You can now keep CSS off the critical path.** Next, lesson 3.3 does the same for scripts.
