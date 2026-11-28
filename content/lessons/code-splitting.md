---
slug: code-splitting
title: "Code splitting"
topic: bundles
kind: task
summary: "Load code only when it is needed with dynamic import(), and let a bundler split it into separate files by route or interaction."
goal: "Load a feature's code only when the visitor uses it, with import() and a bundler that splits it into its own file."
requires: [event-handlers-and-presentation-delay]
aliases: [code-splitting-with-dynamic-import]
api: ["import()", "esbuild --splitting"]
tags: [javascript, code-splitting, dynamic-import, bundles]
related: [bundle-size, javascript-cost, script-loading]
---
## Why you need it

> **Key idea:** the first screen should only pay for the code **the first screen uses**.

The café site's JavaScript is one bundle: the menu, the order button, the loyalty rewards, the chat
widget and the admin page for staff. Every visitor downloads, parses and runs all of it at startup,
even though most never open the chat and none of them see the admin page.

**Code splitting** breaks that bundle into pieces and loads each piece only when it is needed. Less
JavaScript at startup means fewer long tasks during the load (lesson 10.1) and a shorter input delay
for early taps (lesson 11.1).

## Dynamic import()

> **Key idea:** `import()` loads a module **when the line runs**, not when the page starts.

A normal `import` at the top of a file is **static**: the module is loaded before your code runs. The
**dynamic** form, `import()`, is a function-like expression that loads a module on demand and returns
a promise of it:

```javascript
// main.js
document.querySelector('#chat').addEventListener('click', async () => {
  const { openChat } = await import('./chat.js');
  openChat();
});
```

The chat module is requested only when someone clicks the chat button. On the café test page, a
check of the browser's resource list showed no request for the module before `import()` ran, and the
request right after; the module's function then worked as normal. MDN lists `import()` as available
across browsers since January 2020.

Use static `import` for what the page needs at startup, and `import()` for what can wait. MDN notes
that static imports are easier for tools to analyse, which matters for tree shaking (lesson 12.2).

## Try it

On its own, `import('./chat.js')` simply loads that file. In a real project a **bundler**, a tool that
combines your modules and their dependencies into a few files, sees `import()` and puts that module
and everything only it uses into a separate file, called a **chunk**. web.dev names webpack, Parcel
and Rollup; esbuild and Vite do the same.

With the example above saved as `split.js`, esbuild was asked to bundle it with splitting on:

```bash
# terminal
npx esbuild split.js --bundle --format=esm --splitting --outdir=out
```

It produced two files:

```text
out/split.js             the code that runs at startup
out/chat-EERFPI6V.js     the chat code, loaded on click
```

The random-looking part of the chunk's name is a **hash** of its contents. It changes only when the
code changes, which lets the file be cached for a long time (lesson 13.3).

## Where to split

> **Key idea:** split by **route**, then by **interaction**.

web.dev describes two common places to split:

- **By route.** Each page or view of a site loads its own code. The café's admin page never ships to
  customers; the rewards page loads its code only when visited. Frameworks such as Angular, React
  Router and Vue Router support lazy-loaded routes with a few lines of configuration.
- **By interaction.** Features behind a click: the chat widget, a map of the café's location, a date
  picker for table booking. Load them when the visitor opens them.

Third-party libraries are often put into a separate **vendor** chunk. They change less often than your
own code, so visitors can keep them in the cache across releases.

## The trade-off

> **Key idea:** a split feature costs a **round trip** when it is first used.

Code loaded on click must still download when the visitor clicks. For a big, rarely used feature
that is a good trade; for the "Add to order" button that everyone uses, it would add a delay to the
most important interaction. Some ways to soften it:

- show immediate feedback, such as a "Loading chat…" message, while the chunk loads,
- start loading on **intent**: when the pointer moves over the chat button or it scrolls into view,
- prefetch chunks the visitor will probably need soon, once the page is idle (lesson 15.2).

Don't split into dozens of tiny chunks either: each is a request with its own overhead. V8's rule of
thumb (lesson 10.2) suggests splitting bundles above roughly 50–100 KB.

> **You might think:** code splitting makes the whole app smaller.
>
> **Actually:** the total stays the same or grows slightly. What shrinks is what the **first screen**
> downloads and runs.

## Common mistakes

- **Splitting the code for the main interaction.** Everyone pays the extra round trip on their first
  tap. Keep critical code in the main bundle.
- **No feedback while a chunk loads.** On a slow network the click seems to do nothing.
- **Splitting into very small pieces.** Many tiny requests can be slower than one reasonable bundle.

## Recap

- Code splitting loads each piece of JavaScript only when it is needed.
- `import()` loads a module when it runs and returns a promise of the module.
- Bundlers turn each `import()` into a separate chunk; esbuild produced a separate chat chunk.
- Split by route first, then by interaction; keep third-party code in a cacheable vendor chunk.
- A split feature costs a round trip on first use, so give feedback or load on intent.

**The first screen now loads only its own code.** Next, lesson 12.2 makes each piece smaller.
