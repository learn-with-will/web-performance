---
slug: lab-data-and-lighthouse
title: "Lab data and Lighthouse"
topic: measurement
kind: task
summary: "What lab data is good for, how to run Lighthouse from DevTools or the command line, and how to read its metrics, insights and diagnostics."
goal: "Run Lighthouse on the café page, read its metrics, and use its insights to find what to fix."
requires: [interaction-to-next-paint, network-waterfall]
aliases: [lab-data-characteristics, running-lighthouse, opportunities-vs-diagnostics]
api: ["Lighthouse"]
tags: [lighthouse, lab-data, devtools, audit]
related: [lighthouse-performance-score, field-data, project-first-audit]
---
## Why you need it

> **Key idea:** a lab test gives the **same conditions** every time, so you can compare.

You changed the café's hero image from a CSS background to an `<img>`. Did LCP get better? Waiting
for real visitors to tell you takes weeks, and their numbers change for many reasons at once. A
**lab test** loads the page under fixed, known conditions, so a before-and-after comparison shows the
effect of *your* change.

> **Lab data:** performance data from a test you run on a chosen device and network, as opposed to
> **field data** collected from real visitors (lesson 5.3).

## What lab data is good for

> **Key idea:** the lab is for **debugging**, the field is for **deciding**.

A lab test is one device, on one simulated network, from one place. That makes it:

- **repeatable**: run it again after a change and compare,
- **available before launch**: you can test a page nobody has visited yet,
- **detailed**: it records everything that happened, so you can see *why* a number is bad.

It also has limits. It cannot measure INP, because nobody taps anything. It does not know about your
visitors' real devices, their caches, or the cookie banner shown only in some countries. web.dev's
advice is to use field data to choose *what* to work on, and lab data to *debug and test* the fix.

## Try it

The most common lab tool is **Lighthouse**, built into Chrome's DevTools.

1. Open the café page in Chrome, in a guest or incognito window so extensions don't interfere.
2. Open DevTools and select the **Lighthouse** panel.
3. Choose the **Navigation** mode, the **Mobile** device and only the **Performance** category.
4. Click **Analyze page load**. The page is reloaded under simulated conditions; a run takes up to a
   minute.

The same test runs from the command line, which is handy for scripts and for comparing runs. The
Lighthouse command line needs Node 22 or later and a local copy of Chrome:

```bash
# terminal
npm install -g lighthouse
lighthouse http://localhost:4220/ --only-categories=performance --view
```

`--only-categories=performance` skips accessibility, SEO and best practices; `--view` opens the HTML
report when the run is done. Add `--preset=desktop` to test as a desktop computer instead.

PageSpeed Insights (lesson 5.3) runs the same Lighthouse test on Google's servers, for any public URL.

## The test conditions

> **Key idea:** by default Lighthouse pretends to be a **mid-range phone** on a **slow network**.

In its default mobile setting, Lighthouse 13 emulates a mid-range Android phone with a screen of 412 ×
823 CSS pixels. It also simulates a slow 4G network and a slower processor than your computer. It does not actually
slow everything down while it loads: its default method, called **simulated throttling**, loads the
page quickly and then *calculates* how long it would have taken on the slow device and network.

That is why a Lighthouse result can differ from what you see when you open the page yourself, and
why it can differ between two runs on two different computers.

## Reading the report

> **Key idea:** **metrics** say how bad it is; **insights** say why.

The performance part of the report has three groups:

- **Metrics**: FCP, LCP, TBT, CLS and Speed Index (how quickly the visible content fills in). Each is
  coloured green, orange or red, and together they make the overall score (lesson 5.2).
- **Insights**: specific findings with an estimate of what fixing them could save. Examples are
  *LCP request discovery* (the LCP image was found late or lazy-loaded), *Render blocking requests*
  (lesson 3.2) and *Layout shift culprits*. They are the same insights the DevTools **Performance**
  panel shows.
- **Diagnostics**: other useful information that is not directly a saving, such as the time spent
  running JavaScript or images without width and height.

Lighthouse 12 started showing insights by default, and Lighthouse 13 (October 2025) removed the
older audits they replaced. Many tutorials still describe **Opportunities** and **Diagnostics**
sections, from older versions; the idea is the same, the names changed.

> **You might think:** fixing every item Lighthouse lists is the goal.
>
> **Actually:** insights are **suggestions with estimates**. Start with the ones tied to your worst
> metric, and check the result with field data.

## Common mistakes

- **Running Lighthouse with extensions enabled.** Extensions add their own scripts and slow the page.
  Use a guest or incognito window.
- **Comparing runs from different machines or settings.** Compare before and after on the same
  computer, the same device setting and the same version.
- **Trusting a single run.** Results vary from run to run; run a few times and look at the middle
  value.
- **Expecting INP from Lighthouse.** A page-load test has no interactions; it shows TBT instead.

## Recap

- Lab data comes from a controlled test: repeatable, available before launch, detailed.
- Lighthouse runs in DevTools, on the command line and in PageSpeed Insights.
- By default it simulates a mid-range phone on a slow 4G network.
- The report shows metrics, insights (what to fix and the estimated saving) and diagnostics.
- Use field data to decide what to work on, lab data to debug and check fixes.

**You can now run a lab test.** Next, lesson 5.2 explains where the single performance score comes
from, and why it is not the goal.
