---
slug: web-vitals-library
title: "The web-vitals library"
topic: rum
kind: task
summary: "Collect LCP, CLS and INP from real visitors with Google's web-vitals library, send them reliably, and use the attribution build to learn why a metric is slow."
goal: "Collect Core Web Vitals from real visits with web-vitals, send them with sendBeacon, and record attribution data that explains slow values."
requires: [choosing-a-rendering-strategy]
aliases: [rum-with-web-vitals-library, debugging-with-attribution-data]
api: ["onLCP / onCLS / onINP", "web-vitals/attribution", "navigator.sendBeacon()"]
tags: [rum, web-vitals, field-data, attribution]
related: [field-data, field-data-segments, interaction-to-next-paint]
---
## Why you need it

> **Key idea:** CrUX tells you **that** something is slow; your own RUM can tell you **why**.

Lesson 5.3 showed the café's field data in PageSpeed Insights: a 28-day summary for the whole page, or
nothing at all if the site has too little traffic. It can't say which element was the LCP element on
phones, which button had the slow interaction, or whether last Tuesday's release made things worse.

For that you collect your own field data: **real-user monitoring** (RUM). Measuring the Core Web Vitals
correctly is subtle (lessons 4.2–4.4 listed some of the special cases), so Google publishes a small
library that does it: **web-vitals**.

## Try it

Install it with `npm install web-vitals`, or load it as a module. This sends each metric to an endpoint
on the café's server:

```javascript
// rum.js
import { onCLS, onINP, onLCP } from 'web-vitals';

const queue = new Set();
const addToQueue = (metric) => queue.add({
  name: metric.name, value: metric.value, rating: metric.rating,
  id: metric.id, page: location.pathname,
});

onCLS(addToQueue);
onINP(addToQueue);
onLCP(addToQueue);

addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'hidden' && queue.size > 0) {
    navigator.sendBeacon('/analytics', JSON.stringify([...queue]));
    queue.clear();
  }
});
```

- `onLCP`, `onCLS` and `onINP` each take a callback that receives a **metric** object.
- The callbacks don't fire right away: the README says CLS and INP should be reported whenever the page
  becomes hidden, because only then is the visit's value known. INP is not reported at all if the
  visitor never interacts.
- `navigator.sendBeacon` sends data even while the page is being closed. The README recommends
  `visibilitychange` over `unload`, which is unreliable and blocks the back/forward cache (lesson 13.3).

The pattern was tried on the café test server with the TTFB metric (the copy of the library installed
there was version 4.2.4, whose API for this is the same): the beacon was sent, and the server received
one request at `/analytics`.

## The metric object

> **Key idea:** every report has a **value**, a **rating** and an **id**.

The test page's TTFB report looked like this (shortened):

```json
{
  "name": "TTFB",
  "value": 160.1,
  "rating": "good",
  "delta": 160.1,
  "id": "v4-1795854937445-2471488364784",
  "navigationType": "navigate"
}
```

- `rating` is `good`, `needs-improvement` or `poor`, using the thresholds from lesson 4.1.
- `id` is unique per page load and metric; use it to combine several reports of the same metric.
- `delta` is the change since the last report; the README notes that on the first report it equals
  `value`.
- `navigationType` says how the page was reached, for example `navigate`, `reload` or `back-forward-cache`.

On the hidden test page, FCP and CLS were not reported at all. That matches the README: CLS, FCP and LCP
are not reported for a page that loaded in the background.

## Attribution

> **Key idea:** the attribution build adds **why** to **how much**.

Change the import to the **attribution build**, which the README says adds about 1.5 KB:

```javascript
// rum.js
import { onCLS, onINP, onLCP } from 'web-vitals/attribution';
```

Each metric then has an `attribution` object. In version 5 these include:

| Metric | Useful attribution fields |
|---|---|
| LCP | `target` (the LCP element), `timeToFirstByte`, `resourceLoadDelay`, `resourceLoadDuration`, `elementRenderDelay` |
| INP | `interactionTarget`, `interactionType`, `inputDelay`, `processingDuration`, `presentationDelay`, `longAnimationFrameEntries` |
| CLS | `largestShiftTarget`, the element that moved most |

These are exactly the breakdowns from lessons 6.1, 11.1 and 9.1, but measured for every real visitor.
Send the few fields you need (for example the target selector and the largest phase), not whole
objects: `longAnimationFrameEntries` in particular can be large. Field names have changed between major
versions, so check the README of the version you install.

## Reading the data

> **Key idea:** **aggregate** by page and element, then look at the **75th percentile**.

Once reports arrive, store them and look at them the way the Core Web Vitals are judged:

- compute the **75th percentile** per metric (lesson 4.1), not the average,
- group by **page** and by **attribution target**: web.dev's advice is to focus on the elements and
  interactions that affect the most visitors,
- split by **device** and other dimensions (lesson 18.2).

A result such as "INP is poor on the menu page; 70 % of slow interactions are on `button.add-to-order`,
mostly with long input delay during load" points directly at the fix in chapter 11.

> **You might think:** RUM means logging every number from every visit.
>
> **Actually:** send **a few fields** per metric, and sample if traffic is high. What matters is enough
> data per page and device to compute a stable 75th percentile.

## Common mistakes

- **Sending on `unload`.** Reports get lost, and the page leaves the back/forward cache.
- **Averaging values.** Use the 75th percentile, like CrUX.
- **Sending whole attribution objects.** Pick the fields you need.
- **Ignoring visits restored from the back/forward cache.** The library reports them as new values with
  their own `id`; count them, they are real (and fast) visits.

## Recap

- The web-vitals library measures LCP, CLS, INP, FCP and TTFB the same way Chrome's tools do.
- Callbacks fire when the value is known, often when the page is hidden; send with `sendBeacon` on
  `visibilitychange`.
- Each metric has `name`, `value`, `rating`, `delta`, `id` and `navigationType`.
- The attribution build adds the LCP element and phases, the INP target and phases, and the CLS target.
- Aggregate by page and target, and judge at the 75th percentile.

**You can now see what real visitors experience, and why.** Next, lesson 18.2 splits that data to find
who has the worst experience.
