---
slug: performance-budgets
title: "Performance budgets"
topic: budgets
kind: concept
summary: "Limits that keep a fast site fast: quantity, timing and rule-based budgets, and how to set realistic numbers for the café site."
goal: "Choose the kinds of performance budget a site needs and set realistic limits from measurements."
requires: [field-data-segments]
aliases: [performance-budget-types, setting-realistic-targets]
tags: [budgets, performance-culture, limits]
related: [budgets-in-ci, field-data-segments, bundle-size]
---
## Why you need it

> **Key idea:** sites rarely get slow in one step; they get slow **one small addition at a time**.

After Track 2, the café page was fast. Six months later it has a new chat widget, a bigger hero video, a
second analytics tool and a newsletter pop-up. Each addition was reasonable, each made the page a
little slower, and nobody noticed until the field data turned orange.

A **performance budget** prevents that by agreeing on limits in advance. web.dev defines it as a set of
limits imposed on metrics that affect site performance.

## Three kinds of budget

> **Key idea:** budget **what you send**, **when things happen**, or **a score**.

web.dev describes three kinds:

| Kind | Examples | Strength |
|---|---|---|
| Quantity-based | JavaScript under 170 KB compressed, at most 2 web fonts, under 50 requests | Easy to check at build time, before anything ships |
| Milestone timings | LCP under 2.5 s, INP under 200 ms at the 75th percentile | Measures what visitors feel |
| Rule-based | Lighthouse performance score of at least 80 | A single, easy-to-share number |

They work best together. Quantity budgets are **early warnings**: a JavaScript bundle that grows from
150 KB to 300 KB fails the build before it reaches anyone. Timing budgets are the **real goal**: they
tell you whether visitors are fine. Rule-based budgets are a convenient summary, with the limits of a
lab score (lesson 5.2).

## Setting the numbers

> **Key idea:** start from **where you are**, then aim at **where you need to be**.

A budget that is already broken on day one gets ignored. Good starting points:

- **Your current measurements.** Measure today's bundle sizes and field metrics. A common rule for size
  budgets, from the size-limit tool's documentation, is to add about 25 % to the current size as the
  limit, so normal work fits but a big jump fails.
- **The Core Web Vitals thresholds.** For timing budgets, "good" at the 75th percentile on phones (lesson
  4.1) is the natural target.
- **Competitors.** web.dev suggests looking at similar sites: being noticeably faster than them is a
  meaningful goal.
- **Older defaults.** web.dev's article mentions under 170 KB of critical-path resources for a page,
  based on slow 3G; treat such numbers as a starting point, not a law.

For the café:

```text
Timing (field, phones, p75):   LCP ≤ 2.5 s   INP ≤ 200 ms   CLS ≤ 0.1
Quantity (build):              app JS ≤ 100 KB br   CSS ≤ 20 KB br   hero image ≤ 150 KB
Rule (lab):                    Lighthouse performance ≥ 90 on the home and menu pages
```

## A budget is a decision tool

> **Key idea:** going over budget means **deciding**, not automatically refusing.

When the café wants a new feature that breaks a budget, there are three honest options:

1. **Make room**: remove or slim down something else (lesson 12.2), so the total stays the same.
2. **Make the feature cheaper**: load it later (lesson 12.1), on interaction, or in a lighter form.
3. **Change the budget on purpose**: agree that the feature is worth it, write down why, and adjust the
   number.

What a budget prevents is the fourth, silent option: shipping it anyway because nobody looked.

> **You might think:** budgets are for big companies with performance teams.
>
> **Actually:** a small site benefits most: a single heavy widget can double its JavaScript, and a
> budget checked on every build costs almost nothing.

## Common mistakes

- **Budgets nobody checks.** A number in a document changes nothing; check it automatically (lesson
  19.2).
- **Only a lab score.** It can be gamed and leaves out INP; add timing budgets from field data.
- **Budgets set far below today's reality.** They fail on every build and get switched off. Start near
  today and tighten.
- **No owner.** Someone has to decide when a budget is broken.

## Recap

- A performance budget is a set of agreed limits on metrics that affect performance.
- Quantity budgets catch growth at build time; timing budgets measure what visitors feel; rule-based
  budgets summarise.
- Set limits from current measurements, the Core Web Vitals thresholds and competitors.
- Going over budget means making room, making the feature cheaper, or consciously changing the budget.
- A budget works only if it is checked automatically and someone owns it.

**The café now has limits to protect its speed.** Next, lesson 19.2 checks them on every change.
