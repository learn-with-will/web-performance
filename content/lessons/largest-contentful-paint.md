---
slug: largest-contentful-paint
title: "Largest Contentful Paint (LCP)"
topic: core-web-vitals
kind: concept
summary: "What LCP measures, which elements can be the LCP element, when the browser stops looking, and how to read it in JavaScript."
goal: "Explain which element becomes the LCP element, when LCP stops changing, and measure it on the café page."
requires: [core-web-vitals]
aliases: [largest-contentful-paint-metric]
api: ["PerformanceObserver", "largest-contentful-paint"]
tags: [lcp, core-web-vitals, loading]
related: [lcp-phases, lcp-resource-priority, image-formats]
---
## Why you need it

> **Key idea:** LCP answers "**is it useful** yet?" with one moment in time.

The first paint (FCP) only tells you that *something* appeared, perhaps just the café's logo. What
the visitor waits for is the main content: the big photo and the headline. **Largest Contentful
Paint** marks the moment the largest image or block of text visible on the first screen has been
drawn. It is a simple stand-in for "the main content has loaded".

> **LCP:** the time from the start of the navigation until the largest image or text block in the
> viewport is rendered. Good is 2.5 seconds or less.

## Which elements count

> **Key idea:** only **images** and **blocks of text** can be the LCP element.

web.dev lists the kinds of element the browser considers:

- `<img>` elements (an `.svg` file loaded through `<img>` counts too),
- `<image>` elements inside an `<svg>`,
- `<video>` elements, using the poster image or the first frame, whichever appears first,
- elements with a background image loaded with `url()` (CSS gradients do not count),
- block-level elements that contain text, such as a heading or a paragraph.

An `<svg>` drawn directly in the page is not considered. Chrome also ignores some elements that are
unlikely to be the "main content": elements with `opacity: 0`, elements that cover the whole viewport
(usually backgrounds), and placeholder or low-detail images.

**Size** means the size the element shows *inside the viewport* when it first appears: the part
below the fold does not count, nor do margins, padding or borders. So on a phone and on a laptop the
LCP element of the same page can be different.

## Candidates

> **Key idea:** the LCP element can **change** while the page loads.

The browser does not know in advance which element will be largest. As the page renders, it reports
a **candidate** each time a new largest element appears:

```sequence
@steps
actor browser: Browser @primary
actor page: Café page @green
page -> browser: The heading "Corner Café" is painted
= The first candidate: the largest thing on screen so far is the text of the heading.
page -> browser: The hero photo is painted
= The photo is larger, so it becomes the new candidate and the LCP time moves later.
note browser: Visitor taps or scrolls @amber
= The browser stops reporting candidates once the visitor interacts with the page.
```

An image becomes a candidate only once it has loaded and been drawn. The **last** candidate before
the visitor interacts is the page's LCP. The browser stops at the first tap, scroll or key press,
because after that, what appears is a reaction to the visitor, not part of the load.

## Measuring LCP

> **Key idea:** a `PerformanceObserver` **hears** every candidate.

The browser reports candidates as `largest-contentful-paint` performance entries. Paste this into the
console of the café page:

```javascript
// console (DevTools)
new PerformanceObserver((list) => {
  const entries = list.getEntries();
  const last = entries[entries.length - 1];   // the latest candidate
  console.log('LCP', Math.round(last.startTime), last.element);
}).observe({ type: 'largest-contentful-paint', buffered: true });
```

- `buffered: true` also delivers candidates that happened before the observer was created.
- `startTime` is the LCP time in milliseconds; `element` is the element itself, so the console lets
  you hover it and see it highlighted on the page.

On the café test page with the photo as a CSS background, the last candidate was the `<header>`
element, the one carrying the background. Its time came right after the photo finished downloading. With the photo as an `<img>`, the candidate was the `<img>`.

web.dev points out that the raw API differs from the metric in a few details: entries from a page
loaded in a background tab, or restored from the back/forward cache, need special handling. For
real measurement use the **web-vitals** library and its `onLCP()` function, which handles these
cases (lesson 18.1). The observer above is fine for exploring.

## What makes LCP slow

> **Key idea:** LCP waits for the **HTML**, the **resource** and the **render**.

Chapter 6 splits LCP into four parts. In short, the LCP element appears late when:

- the HTML arrives late (slow TTFB, chapter 2),
- the image starts downloading late, because it is discovered late or has low priority (lesson 6.2),
- the image takes long to download because it is large (chapter 7),
- or the image has arrived but cannot be drawn yet, because CSS or JavaScript is still blocking
  (chapter 3).

> **You might think:** LCP is when the page has finished loading.
>
> **Actually:** it is when the **largest visible** element has been drawn. Images further down,
> scripts and fonts for other parts can still be loading.

## Common mistakes

- **Guessing the LCP element.** It depends on the screen size and can be text, not the image you
  expected. Measure it.
- **Measuring only on a desktop screen.** On a phone a different element is often the largest.
- **Thinking a tiny decorative image cannot matter.** It can't be LCP, but it can still compete with
  the LCP image for bandwidth.

## Recap

- LCP marks when the largest image or text block in the viewport is rendered.
- Images, video posters, `url()` backgrounds and blocks of text can be the LCP element.
- The browser reports candidates as the page renders and stops at the first interaction.
- A `PerformanceObserver` for `largest-contentful-paint` shows the time and the element.
- Good LCP is 2.5 seconds or less at the 75th percentile.

**You can now find a page's LCP element.** Next, lesson 4.3 measures how much the page moves:
Cumulative Layout Shift.
