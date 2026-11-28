---
slug: hydration
title: "Hydration"
topic: rendering-architectures
kind: concept
summary: "What hydration does to server-rendered pages, why a page can look ready but not respond, and how streaming, progressive hydration and islands reduce the cost."
goal: "Explain what hydration costs, why it can hurt INP and TBT, and name the ways frameworks reduce it."
requires: [csr-ssr-ssg]
aliases: [the-hydration-cost, streaming-ssr-and-islands]
tags: [hydration, ssr, inp, frameworks]
related: [csr-ssr-ssg, choosing-a-rendering-strategy, javascript-cost]
---
## Why you need it

> **Key idea:** server HTML **looks** ready before it **is** ready.

The café's new site is built with a JavaScript framework and server-side rendering. The menu appears
quickly, a good LCP. A customer taps "Add to order" right away, and nothing happens. A second later,
the button works.

What happened in that second is **hydration**, and its cost is one of the most common reasons modern
sites have a good LCP and a poor INP.

> **Hydration:** running client-side scripts to add application state and interactivity to
> server-rendered HTML. This is web.dev's definition.

## What hydration does

> **Key idea:** the framework **re-runs** the app in the browser to attach itself to the HTML.

A server-rendered page arrives as plain HTML: text and buttons, but no event handlers and no
application state. To make it interactive, the framework in the browser:

1. downloads the app's JavaScript (the same components that rendered the HTML on the server),
2. runs them again to rebuild its picture of the page and its state,
3. matches that picture with the existing DOM and attaches the event handlers.

Until step 3 is done for the "Add to order" button, a tap on it does nothing, or is handled late. web.dev
describes exactly this: such pages can appear loaded and interactive but can't actually respond to
input until the client-side scripts have run.

## The cost

> **Key idea:** hydration is **main-thread work** during the load, often in **long tasks**.

Steps 1 and 2 are the JavaScript costs from lesson 10.2: download, parse, compile, execute. For a whole
page, the execution is often one or a few long tasks, right when visitors start tapping. web.dev notes
that SSR with full hydration can have a significant negative impact on TBT and INP, even if it improves
FCP.

So the page can be **fast to see** and **slow to use**:

- FCP and LCP: good, the content was in the HTML.
- TBT in the lab: high, because of the long hydration tasks.
- INP in the field: worse, because early taps wait for hydration (input delay, lesson 11.1).

The cost grows with the amount of JavaScript and the size of the page. A café menu with a hundred
items, all hydrated, pays for a hundred components even though most of them are just text.

## Paying less for hydration

> **Key idea:** hydrate **less**, **later**, or **in pieces**.

Frameworks have developed several ways to reduce the cost. The names differ between frameworks; the
ideas are:

- **Streaming SSR** sends the HTML in chunks so the browser can render sooner (lesson 17.1); some
  frameworks also hydrate each chunk as it arrives.
- **Progressive hydration**: hydrate parts of the page over time, such as the visible ones first and the
  footer later, instead of in one block. web.dev describes progressive rehydration this way.
- **Partial hydration and islands**: hydrate only the interactive parts. In an "islands" design the menu
  text stays plain HTML with no JavaScript at all, and only small interactive pieces, such as the order
  button and the basket, are hydrated. Astro is built around this idea.
- **Hydrating on interaction or visibility**: load and hydrate a component only when it scrolls into
  view or is first used, similar to code splitting by interaction (lesson 12.1). Angular's incremental
  hydration, for example, uses `@defer` blocks with triggers such as `hydrate on viewport` and
  `hydrate on interaction`.
- **Less JavaScript overall**: everything in lessons 12.1 and 12.2 reduces hydration too.

web.dev's overall advice is to prefer server-side or static rendering over a full rehydration approach,
and to measure where the bottlenecks are.

> **You might think:** hydration is a one-time cost, so it doesn't matter for INP.
>
> **Actually:** it happens exactly when the page has just appeared and visitors **start tapping**. Those
> early taps wait for it.

## Seeing it

> **Key idea:** look for **long tasks** right after the content appears.

Record a page load in the Performance panel (lesson 10.1) with CPU throttling. On a hydrated page you
typically see the content painted, then one or more long scripting tasks from the framework bundle. Tap
during that time in a recording, and the interaction shows a long input delay. In the field, the
web-vitals attribution data shows whether slow interactions happen while the page is still loading
(lesson 18.1).

## Common mistakes

- **Celebrating a good LCP while INP is poor.** Check both; hydration trades one against the other.
- **Hydrating static content.** Text that never changes doesn't need components in the browser.
- **Testing on a fast laptop.** Hydration that takes 100 ms there can take several times longer on a
  cheap phone.

## Recap

- Hydration re-runs the app in the browser to attach state and event handlers to server HTML.
- Until it finishes, the page looks ready but doesn't respond.
- It is main-thread work during the load, so it raises TBT and can worsen INP.
- Streaming, progressive and partial hydration, islands and hydration on interaction reduce it.
- Look for long tasks right after the first paint in the Performance panel.

**You now know the hidden cost of server rendering.** Next, lesson 17.3 puts the options together into a
decision for each kind of page.
