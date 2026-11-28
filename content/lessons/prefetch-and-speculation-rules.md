---
slug: prefetch-and-speculation-rules
title: "Prefetch and speculation rules"
topic: resource-hints
kind: task
summary: "Get the next page ready before the click: rel=prefetch, the Speculation Rules API for prefetch and prerender, eagerness, and when not to speculate."
goal: "Add speculation rules that prefetch or prerender the café's likely next page, and choose an eagerness that doesn't waste data."
requires: [preconnect-and-preload]
api: ["rel=prefetch", "speculationrules", "document.prerendering"]
tags: [prefetch, prerender, speculation-rules, navigation]
related: [preconnect-and-preload, code-splitting, field-data]
---
## Why you need it

> **Key idea:** the fastest navigation is one that is **already done** when the visitor clicks.

Most visitors to the café's home page go on to the menu. Every one of them then waits for the menu
page's own navigation: DNS, connection, request, server time, rendering. But the browser could have
fetched the menu page during the seconds the visitor spent reading the home page.

That is **speculative loading**: loading a page the visitor will *probably* open next. If they do, it
appears almost instantly. If they don't, the work was wasted, so it must be done with care.

## Try it

Add a speculation rule to the home page:

```html
<!-- index.html -->
<script type="speculationrules">
{
  "prefetch": [
    { "where": { "href_matches": "/menu*" }, "eagerness": "moderate" }
  ]
}
</script>
```

- The rules are JSON inside a `<script type="speculationrules">`.
- `prefetch` downloads the page's HTML in advance; `prerender` (below) goes further.
- `where` is a **document rule**: it applies to links on the page whose URL matches `/menu*`. A **list
  rule** names URLs directly, as `"urls": ["/menu"]`.
- `eagerness` decides **when** the browser acts (below).

To check it in Chrome, open DevTools, **Application → Speculative loads**, which lists the rules and
whether each speculation succeeded. The prefetched request is also marked: MDN says it carries a
`Sec-Purpose: prefetch` header, which your server can see. On the café test page, Chrome reported that
it supports speculation rules; browsers without support simply ignore the script. You can check with:

```javascript
// console (DevTools)
HTMLScriptElement.supports('speculationrules');   // true in Chrome
```

## Prefetch or prerender

> **Key idea:** **prefetch** fetches the HTML; **prerender** builds the whole page invisibly.

MDN describes the difference:

- **Prefetch** downloads the page's HTML into a short-lived in-memory cache (MDN gives Chrome's
  example of 5 minutes). Its CSS, scripts and images are not loaded until the visitor navigates.
- **Prerender** loads and runs the whole page, scripts included, in an invisible tab. When the visitor
  clicks, it is swapped in, often instantly.

Prerender saves more but costs much more: data, memory and processor, for a page that may never be
seen. Chrome's guidance is to prerender only where the navigation is highly likely, and to prefetch
more freely.

A page that is prerendered runs its scripts before anyone sees it. If it counts page views or starts
a video, it should wait: `document.prerendering` is `true` while prerendering, and the
`prerenderingchange` event fires when the page is shown.

## Eagerness

> **Key idea:** **eagerness** trades how early you guess against how often you guess wrong.

| Eagerness | When the browser speculates |
|---|---|
| `immediate` | As soon as it sees the rule |
| `eager` | Very early, for example as soon as a matching link is hovered briefly |
| `moderate` | When a link is hovered for a moment, or pressed |
| `conservative` | When the link is pressed (pointer or touch down) |

According to Chrome's documentation, list rules default to `immediate` and document rules to
`conservative`. `moderate` is a good default for document rules: hovering over a link for a moment is
a strong signal, and it still gives the browser time before the click completes. Chrome also limits how
many speculations can be active at once, and skips them when the visitor has turned on data saving.

## rel=prefetch

> **Key idea:** `rel="prefetch"` is the **older**, simpler hint for one file.

```html
<!-- index.html -->
<link rel="prefetch" href="/menu.css">
```

MDN: it fetches a resource for a likely future navigation, at low priority, into the HTTP cache. It is
fine for a stylesheet or script the next page needs. For whole documents, MDN advises speculation rules
where supported.

## When not to speculate

> **Key idea:** never speculate on links that **do something**.

A speculative request must be safe to make even if nobody clicks:

- **Never** links that change things: "Log out", "Add to order", "Cancel booking". Prefetching them could
  perform the action.
- Avoid pages that are personal or change quickly, and pages that are expensive for your server to
  generate.
- Mind the visitor's data plan: `immediate` on many links downloads pages nobody asked for.

> **You might think:** prerendering every link makes the whole site instant.
>
> **Actually:** it multiplies the work for pages nobody opens, and the browser limits it anyway.
> Speculate on the **one or two** most likely next pages.

## Common mistakes

- **Speculating on action links.** A prefetch of `/logout` logs the visitor out.
- **`prerender` with `immediate` on many links.** Heavy pages are loaded in the background for nothing.
- **Analytics that count prerendered pages as views.** Check `document.prerendering` first.
- **Expecting it in every browser.** Speculation rules are not Baseline; other browsers ignore them, so
  the page must work normally without them.

## Recap

- Speculative loading prepares the likely next page before the click.
- Speculation rules are JSON in `<script type="speculationrules">`, with list or document rules.
- Prefetch downloads the HTML; prerender builds the whole page invisibly and costs much more.
- Eagerness decides when to speculate; `moderate` is a good default for document rules.
- Never speculate on links that perform actions; check `document.prerendering` for analytics.

**The café's next page is now ready before the click.** Next, chapter 16 adds a service worker that can
serve pages even without the network.
