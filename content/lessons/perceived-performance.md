---
slug: perceived-performance
title: "Perceived performance"
topic: web-performance
kind: concept
summary: "How fast a page feels, the four questions a visitor asks while it loads, and the RAIL time budgets behind them."
goal: "Explain perceived performance, use the four user-centric questions to judge a page, and state RAIL's time budgets."
requires: [web-performance]
aliases: [rail-model, optimizing-for-real-users]
tags: [perceived-performance, rail, users]
related: [web-performance, core-web-vitals, field-data]
---
## Why you need it

> **Key idea:** people judge speed by what they **see**, not by a stopwatch.

Two versions of the café page both finish loading after three seconds. In the first, the screen stays
white for three seconds and then everything appears at once. In the second, the café's name and the
menu appear after half a second, and the photo fades in later.

Ask people which one is faster and almost everyone picks the second, although the "load time" is the
same. That difference has a name, and it explains why the metrics in this course measure *moments
the visitor notices*, not the moment the last byte arrives.

> **Perceived performance:** how fast a website *seems* to the person using it. MDN calls it a
> subjective measure of performance, responsiveness and reliability.

## The four questions

> **Key idea:** while a page loads, the visitor asks four questions, **in order**.

web.dev describes the experience of loading a page as four questions the visitor asks, one after
the other:

| Question | What it means on the café page | Metric that answers it |
|---|---|---|
| Is it happening? | Did the server answer? Does anything appear? | TTFB, First Contentful Paint |
| Is it useful? | Is the menu there to read? | Largest Contentful Paint |
| Is it usable? | Does "Add to order" react when tapped? | Interaction to Next Paint |
| Is it delightful? | Is scrolling smooth, does nothing jump? | Cumulative Layout Shift, smooth animation |

Each question is a moment in time the visitor experiences. A single number such as "the page loaded
in 3 seconds" answers none of them well. That is why modern metrics are called **user-centric**:
each one is tied to one of these moments.

## Making a page feel faster

> **Key idea:** show **something useful early** and keep the page **calm** and **responsive**.

MDN lists ways to improve perceived performance. Most of them are also real speed improvements that
later lessons teach in detail:

- **Load less up front.** Load the photo at the bottom of the menu only when the visitor scrolls near
  it (lesson 7.2), so the top of the page arrives sooner.
- **Don't let content jump.** Reserve space for things that arrive late, such as the opening-hours
  banner (chapter 9).
- **Don't hide text while fonts load.** Show a similar system font first (chapter 8).
- **Respond to input at once.** Give immediate feedback when someone taps, even if the real work takes
  longer (chapter 11).

A spinner or a skeleton screen can make waiting feel more acceptable, but it is not a substitute for
being fast. Showing the real menu early beats showing a placeholder for it.

> **You might think:** perceived performance is a trick to cover up a slow page.
>
> **Actually:** the visitor's experience *is* the goal. Showing useful content sooner is a **real**
> improvement, not a trick, as long as the page is truly usable when it looks usable.

## The RAIL model

> **Key idea:** RAIL turns human perception into **time budgets**.

Before the Core Web Vitals existed, Google described performance goals with the **RAIL model**: four
parts of a page's life, each with a time budget based on how people perceive delays.

| Part | What it covers | web.dev's budget |
|---|---|---|
| **R**esponse | Reacting to a tap, click or key press | Handle input within 50 ms, so the visible result comes within 100 ms |
| **A**nimation | Scrolling, transitions, moving things | Produce each frame in 10 ms (a frame lasts about 16 ms at 60 frames per second, and the browser needs the rest) |
| **I**dle | Work the page does in the background | Split it into chunks of 50 ms or less, so input never waits long |
| **L**oad | Opening the page | Be interactive in under 5 seconds on a mid-range phone on a slow 3G connection |

web.dev now recommends the Core Web Vitals over RAIL for setting goals, and the thresholds are
different. RAIL is still useful as a way of thinking. The **50 ms** idea comes back in chapter 10,
where any task longer than 50 ms is called a *long task*. The frame budget comes back in chapter 9,
for smooth animations.

## Real users, not your laptop

> **Key idea:** the experience that counts happens on **visitors'** devices.

The four questions are answered differently for every visitor (lesson 1.1). There are two ways to
find out how a page does:

- **Lab data** comes from a test you run yourself, on one device and one simulated network. It is
  repeatable, so it is good for debugging and for comparing before and after a change.
- **Field data** comes from real visits, collected from visitors' browsers. It shows what people
  actually experience, including slow phones and bad networks you never tested.

web.dev advises using both. Chapter 5 shows the tools for each, and explains why their numbers
often disagree.

## Common mistakes

- **Measuring only "load time".** It answers none of the four questions well. Use user-centric
  metrics instead.
- **Adding a spinner instead of fixing the wait.** A placeholder helps a little; showing the real
  content sooner helps much more.
- **Trusting only lab tests.** A lab run is one device and one network. Check field data for what
  real visitors see.

## Recap

- Perceived performance is how fast a page seems; it is what visitors judge.
- Visitors ask four questions in order: is it happening, useful, usable, delightful?
- Each modern metric answers one of those questions.
- RAIL gives time budgets: 50 ms to handle input, 10 ms per frame, 50 ms idle chunks.
- Lab data is for debugging; field data shows what real visitors experience.

**You now know how speed is felt.** Next, chapter 2 follows a navigation from the tap on a link to
the first byte of the page.
