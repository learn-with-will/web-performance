---
slug: csr-ssr-ssg
title: "CSR, SSR and SSG"
topic: rendering-architectures
kind: concept
summary: "Where a page's HTML is built, in the browser, on the server per request, or ahead of time, and what each choice does to TTFB, LCP and INP."
goal: "Explain client-side, server-side and static rendering, and predict how each affects TTFB, LCP and INP."
requires: [cache-api-and-caching-strategies]
aliases: [client-side-rendering, server-side-rendering, static-site-generation]
tags: [rendering, ssr, csr, ssg, architecture]
related: [hydration, choosing-a-rendering-strategy, javascript-cost]
---
## Why you need it

> **Key idea:** the **content** has to become HTML **somewhere**; where decides what waits for what.

The café's menu lives in a database. Before a customer can read it, something must turn the menu data
into HTML. That can happen in the visitor's browser with JavaScript, on the café's server for every
request, or once, ahead of time, when the site is built. These are three **rendering architectures**,
and the choice shapes TTFB, LCP and INP more than almost any later optimisation.

web.dev's article on rendering on the web defines the terms used here.

## Client-side rendering

> **Key idea:** **CSR** sends an almost empty page and builds it with JavaScript in the browser.

With **client-side rendering** (CSR), the server sends a small HTML shell and a JavaScript bundle. The
script fetches the menu data and builds the DOM. web.dev: rendering an app in the browser, using
JavaScript to modify the DOM.

On the café test page, a client-rendered menu was compared with the same menu already in the HTML:

```text
                      HTML first byte   menu in the DOM
client-side render         324 ms           775 ms   (after render-menu.js arrived at 772 ms)
already in the HTML        329 ms           340 ms
```

With CSR, the menu could not exist before the script had downloaded and run; with the menu in the
HTML, it was there as soon as the HTML was read. On a real phone, with a larger framework bundle and a
data request on top, that gap grows.

- **LCP** waits for the script, its execution and often a data request.
- **INP** can suffer: web.dev notes that the JavaScript grows with the app and can affect INP.
- **Subsequent navigations** inside the app can be fast, because only data is fetched.

## Server-side rendering

> **Key idea:** **SSR** builds the HTML on the server **for each request**.

With **server-side rendering** (SSR), the server runs the code that turns data into HTML and sends the
finished page. web.dev: rendering an app on the server to send HTML, rather than JavaScript, to the
client.

- **FCP and LCP** are usually faster: the content is in the first response.
- **TTFB** can be slower: the server has to fetch data and render before it can answer. web.dev notes
  this directly.
- **INP** depends on how much JavaScript the page still ships to become interactive (lesson 17.2).

**Streaming SSR** softens the TTFB cost: the server sends the HTML in chunks as it is ready, starting
with the `<head>` and the top of the page, so the browser can start loading CSS and painting while the
rest is still being generated.

## Static rendering

> **Key idea:** **SSG** builds the HTML **once, at build time**, and serves files.

With **static rendering**, often called static site generation (SSG), the HTML for every URL is
generated when the site is built and deployed as plain files. web.dev: usually a separate HTML file for
each URL, produced ahead of time.

- **TTFB** is consistently fast: the server only sends a file, and a CDN (lesson 14.3) can cache it at
  every edge.
- **FCP and LCP** are fast, like SSR.
- **INP** is good if little JavaScript is added on top.

The limit is content that changes per request or per visitor: a page can't be built ahead of time for
every customer's order history. And every content change needs a rebuild, or a hybrid that regenerates
single pages on demand.

## Side by side

> **Key idea:** each approach moves work **between** the server, the build and the browser.

| | Built where | TTFB | LCP | Typical risk |
|---|---|---|---|---|
| CSR | Browser, every visit | Fast | Slow | Big JavaScript, poor INP on phones |
| SSR | Server, every request | Slower | Fast | Server time; hydration cost |
| SSG | Build, once | Fastest | Fast | Not for per-visitor content |

These are tendencies, not rules: a well-built CSR page with little JavaScript can be fast, and a slow
database makes SSR slow. Measure your own pages (lesson 6.1 splits LCP so you can see where the time
goes).

> **You might think:** SSR makes a page fast by itself.
>
> **Actually:** it moves the rendering work to the **server** and makes the content arrive sooner, but
> the page may still ship lots of JavaScript to become interactive. Lesson 17.2 covers that cost.

## Common mistakes

- **CSR for content pages.** A menu, a blog post or a landing page waits for JavaScript to show text that
  could have been in the HTML.
- **SSR with slow data on every request.** TTFB grows; cache the data or the rendered pages, or stream.
- **SSG for personal content.** It can't know the visitor; render those parts on request or in the
  browser.

## Recap

- CSR builds the page in the browser; content waits for JavaScript.
- On the café test page, the client-rendered menu appeared at 775 ms, the one in the HTML at 340 ms.
- SSR builds HTML per request: faster content, but TTFB includes the server's work; streaming helps.
- SSG builds HTML at build time: fastest TTFB and CDN-friendly, but not for per-visitor content.
- Each moves work between browser, server and build; measure where your time goes.

**You now know where HTML can be built.** Next, lesson 17.2 looks at what it costs to make server HTML
interactive: hydration.
