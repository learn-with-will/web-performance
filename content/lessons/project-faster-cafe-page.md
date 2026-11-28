---
slug: project-faster-cafe-page
title: "Project: a faster café page"
topic: bundles
kind: build
summary: "Fix the three problems from your first audit on the café page, then measure again and compare before and after."
goal: "Fix the café page's late LCP image, layout shift and blocking files, and prove each fix with a measurement."
requires: [bundle-size]
aliases: [fixing-core-vitals-in-practice, fixing-the-critical-path-in-practice]
tags: [project, lcp, cls, critical-path]
related: [project-first-audit, lcp-resource-priority, dynamic-content-and-animations]
---
## What you'll build

In lesson 5.4 you built the Corner Café page and wrote an audit note with three problems:

1. the LCP image is a CSS background, so it starts late,
2. the opening-hours banner shifts the menu,
3. the stylesheet and a plain script block the first paint.

Now you fix all three with what Track 2 taught, using the same `cafe` folder and the same server, and
then measure again. The goal is not a perfect page but a **before-and-after** you can prove with
numbers.

## Steps

**Step 1. Move the photo into the HTML.** In `index.html`, put the photo in the header as an `<img>`
with its size and high priority (lesson 6.2):

```html
<!-- cafe/index.html (body) -->
<header class="hero">
  <img src="hero.png" alt="Inside the café" width="1200" height="600" fetchpriority="high">
  <h1>Corner Café</h1>
</header>
<div id="hours" class="hours-slot"></div>
<section class="menu">
  <h2>Menu</h2>
  <p>Espresso, latte, croissant, banana bread.</p>
</section>
```

**Step 2. Reserve the banner's space.** The `hours-slot` class on `#hours` above gets a `min-height` of
72 pixels, the banner's height (lesson 9.2). It goes into the inlined CSS in the next step.

**Step 3. Unblock the first paint.** Replace the `<head>` contents after the `<title>` with inlined
critical CSS, a non-blocking stylesheet and a deferred script (lessons 3.2 and 3.3):

```html
<!-- cafe/index.html (head, after the title) -->
<style>
  body { margin: 0; font-family: system-ui, sans-serif; }
  .hero { position: relative; height: 60vh; display: grid; place-items: end start; padding: 24px; }
  .hero img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; z-index: -1; }
  .hours-slot { min-height: 72px; }
</style>
<link rel="preload" href="styles.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="styles.css"></noscript>
<script src="hours.js" defer></script>
```

**Step 4. Trim `styles.css`.** The layout of the first screen is now inline, so the stylesheet keeps only
what can arrive later:

```css
/* cafe/styles.css */
.hero { color: #fff; }
.hero h1 { margin: 0; text-shadow: 0 1px 4px #000; }
.menu { padding: 24px; }
.banner { margin: 0; padding: 24px; background: #fde68a; }
```

`hours.js` stays as it was: it still adds the banner a second after the load.

**Step 5. Measure again.** Restart the server, open DevTools with **Disable cache** on, reload, wait
until the banner is there, and paste the same measurement script as in lesson 5.4, Step 4. Then run the
LCP breakdown from lesson 6.1 and, if you like, Lighthouse.

**Step 6. Write the result.** Add a "before → after" line for each problem to your audit note.

## Check your work

When this was tested on the local server, the new page gave:

```text
styles.css 342 967  non-blocking
hours.js   342 775  non-blocking
hero.png   342 1195 non-blocking
layout shifts: none (banner present)
```

Compared with lesson 5.4:

| Problem | Before | After |
|---|---|---|
| Photo download starts | 931 ms | 342 ms |
| Photo download ends | 1757 ms | 1195 ms |
| Blocking files | 2 | 0 |
| Layout shift from the banner | 0.0198 | none |

- `hero.png` now starts with the other files, right after the HTML, instead of waiting for the CSS.
  Its **resource load delay** is almost gone, so LCP should come about half a second earlier; check
  your own LCP and breakdown.
- `renderBlockingStatus` reports no blocking files: the first paint only waits for the HTML.
- The banner appears inside its reserved slot, and the layout-shift observer reports nothing.

If `hero.png` still starts late, check that it is an `<img>` in the HTML and not still a background in
`styles.css`. If a shift remains, check the slot's height against the banner's on a narrow screen,
where the text may wrap onto two lines.

## Solution

The full solution is the four code blocks above, applied to the files from lesson 5.4. A good final
audit note:

1. **LCP image discovered late: fixed.** Download now starts at 342 ms instead of 931 ms; the photo
   arrives about 560 ms earlier.
2. **Banner shifts the menu: fixed.** A 72-pixel slot reserves its space; no layout shift.
3. **Blocking files: fixed.** Critical CSS is inline, the full stylesheet loads without blocking, and
   `hours.js` is deferred.

What is left: the photo is still a 1.6 MB PNG and is still the largest part of LCP. The next step is
lesson 7.1 and 7.2: AVIF or WebP in several sizes. On a real server, caching (chapter 13) and
compression (chapter 14) come next, in Track 3.

## Recap

- Fix one problem at a time and keep each fix tied to the problem in your audit note.
- Moving the photo into the HTML started its download about 590 ms earlier.
- A reserved `min-height` slot removed the banner's layout shift.
- Inlined critical CSS, a non-blocking stylesheet and `defer` left no blocking files.
- Measure again with the same tools and settings, and write down before and after.

**You have finished Track 2.** Track 3 covers caching, delivery, rendering architectures and keeping
the site fast as it grows; pick the chapters you need, starting with HTTP caching in lesson 13.1.
