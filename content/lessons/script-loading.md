---
slug: script-loading
title: "Script loading"
topic: rendering-path
kind: concept
summary: "Why a plain script stops the HTML parser, and how defer, async and type=\"module\" change when scripts download and run."
goal: "Predict when a classic, defer, async or module script runs, and choose the right one for each script."
requires: [render-blocking-css]
aliases: [parser-blocking-javascript, defer-and-async-scripts]
api: ["defer", "async", "type=module"]
tags: [javascript, defer, async, parser-blocking]
related: [render-blocking-css, javascript-cost, code-splitting]
---
## Why you need it

> **Key idea:** a plain `<script>` makes the browser **stop reading** the HTML.

The café page has a few scripts: one for the "Add to order" button, one that loads the opening hours,
an analytics script and a chat widget. Where and how they are included decides whether the menu
appears quickly, or waits behind code the visitor does not need yet.

Scripts are special because they can change the page while it is being read: a script could add
HTML, remove elements or read styles. So by default the browser has to treat each script as a
possible change to everything after it.

## Parser-blocking scripts

> **Key idea:** a classic script is **downloaded and run** before the parser continues.

When the HTML parser meets a script without `async` or `defer`, it stops. The HTML specification
says such a script is fetched and evaluated immediately, blocking parsing until both are complete:

```html
<!-- index.html -->
<p>Corner Café</p>
<script src="order.js"></script>
<p>Menu</p>   <!-- not even read until order.js has downloaded and run -->
```

There is a second wait hidden in this. MDN explains that waiting for CSS does not block HTML parsing,
but it does block JavaScript, because a script may read styles. So a classic script also waits for
every stylesheet above it to arrive.

On the café test page, a small script in the `<body>` had finished downloading at 753 ms. It did not
run until 962 ms, right after `styles.css` arrived at 959 ms. For those 200 ms, the parser could not
read the rest of the page.

> **Parser-blocking:** stopping the HTML parser until something finishes. A classic `<script>` is
> parser-blocking; a stylesheet is render-blocking (lesson 3.2) but not parser-blocking.

## defer, async and modules

> **Key idea:** `defer` and `async` **download in parallel**; they differ in **when** the script runs.

Two attributes, and module scripts, let the parser keep going while the script downloads. Only the
classic script stops the parser; all the others download in parallel with parsing:

| Script | Runs | Order |
|---|---|---|
| classic | At once, while the parser waits | Document order |
| `defer` | After parsing, before `DOMContentLoaded` | Document order |
| `async` | As soon as it has downloaded | First come, first run |
| `type="module"` | After parsing, like `defer` | Document order |
| module + `async` | As soon as it is ready | First come, first run |

A few details worth knowing:

- `defer` only works on scripts with a `src`; on an inline script it has no effect.
- Module scripts are deferred by default; `defer` has no effect on them.
- `DOMContentLoaded` is the event that fires when the HTML has been fully parsed. Deferred scripts run
  before it, so the event waits for them.

## Seeing the order

> **Key idea:** `defer` keeps **order**; `async` keeps **nothing**.

The café test page included four scripts in its `<head>`. The test server answered `slow-a.js` and
`slow-c.js` after 1.5 seconds, the others sooner. Each script wrote down when it ran:

```html
<!-- scripts.html (head) -->
<script src="slow-a.js" defer></script>
<script src="b.js" defer></script>
<script src="slow-c.js" async></script>
<script src="d.js" async></script>
```

```text
d (async)          ran at 1380 ms
a (defer, slow)    ran at 1851 ms
b (defer)          ran at 1851 ms   (had arrived at 1379 ms, waited for a)
DOMContentLoaded   at 1851 ms
c (async, slow)    ran at 2490 ms   (after DOMContentLoaded)
```

- `b.js` arrived long before `slow-a.js`, but ran after it: deferred scripts keep document order.
- `d.js`, an async script, ran as soon as it arrived, before the deferred ones.
- `slow-c.js`, also async, ran after `DOMContentLoaded`; nothing waited for it.

## Choosing

> **Key idea:** default to `defer`; use `async` only for **independent** scripts.

- **Your own app code** (the order button, the opening hours): use `defer` or `type="module"`. It runs
  after the HTML is parsed, in the order you wrote, and never blocks the parser.
- **Independent third-party scripts** (analytics, a chat widget) that do not depend on other scripts
  and that nothing depends on: `async` is fine. Their order does not matter.
- **A plain script in the `<head>`**: avoid it unless it truly must run before the page is read, for
  example a tiny inline script that sets the colour theme to avoid a flash.

Moving scripts to the end of `<body>` was the old way to avoid blocking. It works, but the browser
discovers those scripts late; `defer` in the `<head>` lets them download early and still run late.

> **You might think:** `async` is the faster choice because it runs as early as possible.
>
> **Actually:** running early can **interrupt** the parser and the first paint, and the order is
> unpredictable. For most scripts `defer` is both safer and fast enough.

## Common mistakes

- **Using `async` for scripts that depend on each other.** They can run in any order, so a script
  may run before the library it needs.
- **Adding `defer` to an inline script.** It is ignored; only scripts with `src` can be deferred.
- **Leaving large plain scripts in the `<head>`.** Every one of them stops the parser and waits for
  the CSS above it.

## Recap

- A classic script stops the parser until it has downloaded and run.
- Classic scripts also wait for the stylesheets above them.
- `defer` and module scripts download in parallel and run after parsing, in document order.
- `async` scripts run as soon as they arrive, in no particular order.
- Use `defer` for your code, `async` only for independent third-party scripts.

**You now know how CSS and scripts shape the first paint.** Next, chapter 4 introduces the Core Web
Vitals, the numbers that judge the result.
