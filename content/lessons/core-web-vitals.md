---
slug: core-web-vitals
title: "Core Web Vitals"
topic: core-web-vitals
kind: concept
summary: "The three Core Web Vitals, their thresholds, the 75th percentile rule, and the supporting metrics FCP, TTFB and TBT."
goal: "State the three Core Web Vitals and their thresholds, explain the 75th percentile, and tell them apart from supporting metrics."
requires: [dom-cssom-render-tree, perceived-performance]
aliases: [core-web-vitals-overview, diagnostic-web-vitals]
tags: [core-web-vitals, lcp, cls, inp, metrics]
related: [largest-contentful-paint, cumulative-layout-shift, interaction-to-next-paint]
---
## Why you need it

> **Key idea:** "fast" needs a **definition** before anyone can agree on it.

The café owner says the site is fast. A customer says it is slow. Both are telling the truth about
their own visit. To improve the site, you need numbers that mean the same thing to everyone, that
match what visitors feel, and that come with a clear line between good and bad.

Google's **Web Vitals** project defines such numbers. A small set of them, the **Core Web Vitals**,
are the ones web.dev recommends every site measure.

## The three Core Web Vitals

> **Key idea:** one metric each for **loading**, **responsiveness** and **visual stability**.

Lesson 1.1 described three kinds of speed. Each has one Core Web Vital:

| Metric | Measures | Good | Poor |
|---|---|---|---|
| **LCP** | Loading | ≤ 2.5 s | > 4 s |
| **INP** | Responsiveness | ≤ 200 ms | > 500 ms |
| **CLS** | Visual stability | ≤ 0.1 | > 0.25 |

- **LCP**, Largest Contentful Paint: when the main content appears.
- **INP**, Interaction to Next Paint: how quickly the page reacts to taps, clicks and keys.
- **CLS**, Cumulative Layout Shift: how much content moves unexpectedly. It has no unit; it is a score,
  explained in lesson 4.3.

Values between "good" and "poor" are rated **needs improvement**. The next three lessons explain exactly what
each metric measures. For now, remember the three "good" values: **2.5 seconds, 200 milliseconds,
0.1**.

## The 75th percentile

> **Key idea:** a page is judged by a visit that is **worse than three out of four**.

Every visit gets its own LCP, INP and CLS. To give a page one value, web.dev uses the **75th
percentile** of all its visits: sort the visits from best to worst, and take the value that 75 % of
visits beat.

Why not the average, or the median (the 50th)? Because the goal is a good experience for *most*
visitors, including many on slower phones and networks. If the 75th percentile is good, at least
three out of four visits were good. The median would let half the visits be bad.

web.dev also advises looking at mobile and desktop separately, because they behave very differently.
A page **passes** the Core Web Vitals when all three metrics are good at the 75th percentile. In
PageSpeed Insights (lesson 5.3), if there is not enough INP data, a page passes when LCP and CLS are
good.

> **You might think:** the 75th percentile is the slowest 25 % of visitors.
>
> **Actually:** it is **one value**: the boundary between the best 75 % and the worst 25 %. A good
> 75th percentile still allows up to a quarter of visits to be slower.

## How they change

> **Key idea:** the Core Web Vitals are **stable**, but they can change.

web.dev gives every metric a life cycle: **experimental**, then **pending**, then **stable**. LCP,
INP and CLS are all stable. For stable metrics, web.dev promises that definitions and thresholds
change at most once a year, and records each change in a public changelog.

Change does happen. The original responsiveness metric, **First Input Delay (FID)**, only measured
how long the *first* interaction waited before its code started. In March 2024, INP replaced it as a
Core Web Vital, because it looks at every interaction and at the whole delay until the screen updates.
Older articles that talk about FID are describing a metric that is no longer used.

## Supporting metrics

> **Key idea:** supporting metrics **explain** a Core Web Vital; they are not goals of their own.

Some other metrics are not Core Web Vitals, but they help you find *why* a Core Web Vital is bad:

| Metric | Measures | web.dev's guide |
|---|---|---|
| **TTFB**, Time to First Byte | Until the first byte of the HTML arrives (lesson 2.1) | Good ≤ 0.8 s, poor > 1.8 s |
| **FCP**, First Contentful Paint | Until the first text or image is drawn (lesson 3.1) | Good ≤ 1.8 s, poor > 3 s |
| **TBT**, Total Blocking Time | In a lab test, how long the main thread was too busy to respond, after FCP | Under 200 ms on average mobile hardware |

TTFB and FCP come before LCP: a slow TTFB makes a good LCP impossible, and a slow FCP usually means
render-blocking files (chapter 3).

**TBT** needs a word more. It adds up, for every task longer than 50 ms, the part beyond 50 ms: a 70 ms
task adds 20 ms. It is a **lab** metric, because it needs no real visitor. web.dev calls it a
reasonable lab proxy for INP, but not a substitute: TBT only looks at the page load, while INP measures
what happens when a real person taps.

## Where the numbers come from

> **Key idea:** the same metric can be measured in the **lab** or in the **field**.

LCP, CLS and the supporting metrics can be measured in a lab test such as Lighthouse, and on real
visits. INP needs a real person to interact, so it only exists in field data; in the lab, TBT stands
in for it. Chapter 5 covers the tools for both.

## Common mistakes

- **Using the average.** A few very fast visits hide many slow ones. Use the 75th percentile.
- **Mixing mobile and desktop.** Fast desktop visits can make a slow mobile experience look fine.
- **Optimising TBT and calling INP fixed.** TBT is a lab hint; only field INP shows real interactions.
- **Following advice written for FID.** INP replaced it in 2024 and measures much more.

## Recap

- The Core Web Vitals are LCP (loading), INP (responsiveness) and CLS (visual stability).
- Good means LCP ≤ 2.5 s, INP ≤ 200 ms and CLS ≤ 0.1.
- A page is judged at the 75th percentile of its visits, mobile and desktop separately.
- INP replaced FID in March 2024; stable metrics change at most once a year.
- TTFB, FCP and TBT are supporting metrics that help explain a bad Core Web Vital.

**You now know the scorecard.** Next, lesson 4.2 looks closely at Largest Contentful Paint.
