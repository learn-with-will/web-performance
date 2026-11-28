---
slug: lcp-phases
title: "The four phases of LCP"
topic: lcp
kind: concept
summary: "Split LCP into time to first byte, resource load delay, resource load duration and element render delay, and fix the biggest part first."
goal: "Break an LCP time into its four parts, find the largest one, and pick the fix that matches it."
requires: [project-first-audit]
aliases: [identifying-the-lcp-element, the-four-phases-of-lcp, optimizing-text-lcp]
tags: [lcp, optimization, breakdown]
related: [lcp-resource-priority, largest-contentful-paint, render-blocking-css]
---
## Why you need it

> **Key idea:** "LCP is slow" is not a diagnosis; **which part** is slow is.

The first audit (lesson 5.4) found an LCP of about 1.8 seconds on the café page, on a local machine.
On a real phone it will be worse. But 1.8 seconds of *what*? Waiting for the server, waiting to
start the image, downloading it, or drawing it? Each has a different fix, and fixing the wrong one
wastes time.

web.dev splits every LCP into four parts that follow each other with no gap and no overlap. Once you
know the four numbers, the fix is usually obvious.

## The four parts

> **Key idea:** **first byte**, **wait to start**, **download**, **draw**.

| Part | From | To |
|---|---|---|
| Time to First Byte (TTFB) | Start of the navigation | First byte of the HTML |
| Resource load delay | First byte of the HTML | Start of the LCP image download |
| Resource load duration | Start of the download | End of the download |
| Element render delay | End of the download | The LCP element is drawn |

If the LCP element is text in a system font, there is no resource: both resource parts are zero, and
LCP is TTFB plus render delay.

web.dev gives a rough guide for a well-optimised page: about **40 %** TTFB, about **40 %** load
duration, and **under 10 %** each for the two delays. The two *delay* parts are time where nothing
useful happens, so they should be close to zero. web.dev stresses that these are guidelines, not
rules, and not something to turn into fixed millisecond targets.

## The café page, measured

> **Key idea:** on the café page, the biggest **waste** is the load delay.

Here are the four parts of the café page from lesson 5.4, from its measured times (HTML first byte at
307 ms, image download 931–1757 ms, LCP at 1824 ms):

```text
TTFB                    307 ms   17 %
Resource load delay     624 ms   34 %   (931 - 307)
Resource load duration  826 ms   45 %   (1757 - 931)
Element render delay     67 ms    4 %   (1824 - 1757)
LCP                    1824 ms
```

Compare with the guide: the load delay is 34 % where it should be under 10 %. The image is ready to be
requested long before the browser starts it, because it hides in `styles.css` as a background. That
is the first thing to fix, and lesson 6.2 does it.

You can compute this breakdown on any page. Paste into the console after the page has loaded:

```javascript
// console (DevTools)
new PerformanceObserver((list) => {
  const lcp = list.getEntries().at(-1);
  const nav = performance.getEntriesByType('navigation')[0];
  const res = performance.getEntriesByType('resource').find((r) => r.name === lcp.url);
  const ttfb = nav.responseStart;
  const loadStart = res ? res.startTime : ttfb;
  const loadEnd = res ? res.responseEnd : ttfb;
  console.table({
    ttfb, loadDelay: loadStart - ttfb, loadDuration: loadEnd - loadStart,
    renderDelay: lcp.startTime - loadEnd, lcp: lcp.startTime,
  });
}).observe({ type: 'largest-contentful-paint', buffered: true });
```

`lcp.url` is the address of the LCP image (empty for text), which lets the snippet find the image's
download times. The DevTools **Performance** panel and Lighthouse show the same split as the **LCP
breakdown** insight.

## Fixing the right part

> **Key idea:** remove the **delays** first, then shrink the **work**.

web.dev suggests working through the parts in this order:

1. **Remove resource load delay.** Make the LCP image discoverable in the HTML and give it high
   priority (lesson 6.2).
2. **Remove element render delay.** Make sure nothing else stops the image from being drawn once it
   has arrived: render-blocking CSS and scripts (chapter 3), or a web font the text still waits for
   (chapter 8).
3. **Reduce resource load duration.** Send fewer bytes: the right format and size (chapter 7), from a
   server close to the visitor (lesson 14.3), cached for later visits (chapter 13).
4. **Reduce TTFB.** Faster server, fewer redirects, a CDN (chapter 2 and chapter 14).

Delays come first because they are pure waste: removing them costs nothing in quality. web.dev also
warns that fixing one part can *move* time to another. A much smaller image may arrive before the
render-blocking CSS, so the time it saves turns into render delay. Measure all four parts again after
every change.

> **You might think:** a slow LCP always means the image is too big.
>
> **Actually:** on many pages the image downloads quickly once it **starts**; the problem is that it
> starts late. web.dev notes that load duration is often not the main bottleneck.

## Text as the LCP element

> **Key idea:** text LCP has **no download**, unless it needs a web font.

On a phone, the LCP element of the café page could be the heading "Corner Café" rather than the photo,
if the photo is small on that screen. Text in a system font needs no extra file, so its LCP is only
TTFB plus render delay: the CSS it waits for, and the time to draw.

With a web font, the text may wait for the font file. web.dev's advice: load that font early (lesson
8.1), and use a `font-display` value other than `block` or `auto`, so the browser shows the text in
a fallback font instead of hiding it while the font downloads.

## Common mistakes

- **Shrinking the image when the problem is the delay.** Measure the four parts first; often the
  image just starts late.
- **Treating the 40/10/40/10 guide as hard targets.** It shows where waste is, not exact budgets.
- **Changing several things at once.** Time moves between parts; change one thing and measure again.

## Recap

- LCP = TTFB + resource load delay + resource load duration + element render delay.
- The two delays should be close to zero; TTFB and load duration hold most of a good LCP.
- On the café page, load delay was 624 ms, 34 % of LCP: the image was discovered late.
- Fix delays first, then load duration, then TTFB, and measure again after each change.
- Text LCP has no resource parts, unless a web font holds the text back.

**You now know where LCP time goes.** Next, lesson 6.2 removes the café page's load delay.
