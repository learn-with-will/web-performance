---
slug: preconnect-and-preload
title: "Preconnect and preload"
topic: resource-hints
kind: task
summary: "Open connections to important third-party servers early with preconnect and dns-prefetch, fetch late-discovered files with preload, and avoid hinting too much."
goal: "Add preconnect, dns-prefetch and preload hints where they help, and recognise when a hint costs more than it saves."
requires: [cdns]
aliases: [connection-hints-dns-and-preconnect, preloading-critical-assets, priority-budget-and-over-hinting]
api: ["rel=preconnect", "rel=dns-prefetch", "rel=preload"]
tags: [resource-hints, preconnect, preload]
related: [lcp-resource-priority, font-loading, navigation]
---
## Why you need it

> **Key idea:** the browser often knows **too late** what it will need.

The café page uses a font from a font service and a booking widget from another company. The browser
learns about those servers only after downloading and reading the CSS or a script. Only then does it
start the DNS lookup, connection and TLS for each one (lesson 2.1): several round trips of waiting
that could have happened while the HTML was still arriving.

**Resource hints** are `<link>` elements that tell the browser early what it will need, so it can
prepare.

## Try it

Add the hints to the `<head>`, as early as possible:

```html
<!-- index.html (head) -->
<link rel="preconnect" href="https://fonts.cdn.example" crossorigin>
<link rel="dns-prefetch" href="https://booking.example">
<link rel="preload" href="/hero.avif" as="image" fetchpriority="high">
```

Then open the Network panel and reload. With the preconnect, the first font request no longer shows
long **DNS Lookup** and **Initial connection** phases: the connection was already open. With the
preload, the hero image starts with the first requests instead of after the CSS (lesson 6.2 measured
this on the café page).

## preconnect

> **Key idea:** `preconnect` does **DNS, TCP and TLS** for a server **before** the first request.

MDN: preconnect performs DNS plus TCP for HTTP origins, and DNS plus TCP plus TLS for HTTPS. It only
helps for **other** servers; your own page's server is already connected.

- **`crossorigin` matters.** Fonts and other CORS requests use a separate, anonymous connection. web.dev
  explains that without `crossorigin` on the preconnect, the browser only does the DNS part for such
  requests. For a font server, add `crossorigin`.
- **Use few.** Each open connection costs the browser and the server work, and web.dev notes that a
  preconnected connection unused within about 10 seconds is closed again, wasting the effort. Preconnect
  only to the one or two servers the first screen needs; MDN warns that preconnecting to all
  third-party domains can be counterproductive.

## dns-prefetch

> **Key idea:** `dns-prefetch` is the **cheap** version: only the DNS lookup.

For servers that are needed, but not urgently, such as the booking widget further down the page,
`dns-prefetch` does only the DNS lookup. It costs almost nothing, so it can be used more freely.
web.dev recommends a separate `<link>` for each hint, not one combined `rel="preconnect dns-prefetch"`,
which caused a bug in Safari.

## preload

> **Key idea:** `preload` **downloads** a file the browser would find **late**, now.

Lesson 6.2 used `preload` for an LCP image hidden in CSS, and lesson 8.1 for a font. In general,
preload is for files that are:

- **needed for the first screen**, and
- **discovered late**: referenced from CSS (fonts, background images) or inserted by JavaScript.

`as` is required: it tells the browser the type, so it can set the right priority and match the
preload to the later request. Fonts need `crossorigin` too. A file already in the HTML, such as an
`<img>` near the top, does not need a preload.

For JavaScript modules, `rel="modulepreload"` goes further: MDN says it fetches the module, parses and
compiles it, ready to run.

## Hinting too much

> **Key idea:** every hint **competes**; hint only what the first screen needs.

A preload is not a suggestion: web.dev calls it a mandatory fetch. Ten preloads are ten downloads that
start before everything else, competing with the HTML's own CSS and the real LCP image. That is how
over-hinting makes pages **slower**:

- preloading files the page doesn't use on this screen, or at all (Chrome logs a console warning when a
  preloaded file isn't used soon after load),
- preloading several images with `fetchpriority="high"`, so none of them stands out,
- preconnecting to many servers, which costs connections that may be closed unused.

> **You might think:** more hints always make the page faster.
>
> **Actually:** hints **reorder** the queue. Pushing everything to the front is the same as pushing
> nothing, and wasted downloads cost bandwidth the important files needed.

## Common mistakes

- **Preconnect to a font server without `crossorigin`.** Only the DNS step is reused.
- **Preloading what is already in the HTML.** It adds nothing but a duplicate line.
- **Preloading without `as`.** The browser can't prioritise or match it, and may download it twice.
- **Preconnecting to every third party.** Unused connections are closed after about 10 seconds.

## Recap

- `preconnect` opens DNS, TCP and TLS to another server early; add `crossorigin` for fonts and CORS.
- `dns-prefetch` only resolves the name; use it for less urgent servers.
- `preload` downloads a late-discovered file needed for the first screen; `as` is required.
- `modulepreload` also parses and compiles a JavaScript module.
- Hint sparingly: every hint competes with the files that matter most.

**The browser now prepares early for the first screen.** Next, lesson 15.2 prepares the *next* page.
