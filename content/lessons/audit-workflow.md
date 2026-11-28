---
slug: audit-workflow
title: "The audit workflow"
topic: audits
kind: task
summary: "A repeatable way to audit a site: start from field data, find the worst pages and metrics, diagnose in the lab, rank fixes by visitor impact, and verify."
goal: "Run a performance audit from field data to a ranked list of fixes, and know when a fix is proven."
requires: [budgets-in-ci]
aliases: [the-audit-workflow-overview, triage-by-user-impact]
tags: [audit, workflow, triage, field-data]
related: [project-audit-report, field-data, lcp-phases]
---
## Why you need it

> **Key idea:** without a method, an audit becomes a **list of everything** Lighthouse mentions.

The café's owner asks: "Is our site fast, and what should we fix first?" You could run Lighthouse and
paste its insights into a document. But that list ignores which pages people actually visit, which
problems they actually feel, and how much each fix would help. This lesson turns the whole course into
one repeatable workflow.

## Try it

Follow the six steps on any site, here the café's:

**Step 1. Start from the field.** Open PageSpeed Insights or your RUM data (lessons 5.3 and 18.1). For
each important page, note LCP, INP and CLS at the 75th percentile, **for phones and desktop
separately**. web.dev's advice is to use field data to decide what to work on.

**Step 2. Pick the worst metric on the most visited pages.** A poor INP on the menu page, which most
customers open, matters more than a poor CLS on the staff login. Write the target down: "Menu page,
phones, INP 340 ms, goal under 200 ms."

**Step 3. Find the cause.** Use the breakdowns:

| Metric | Breakdown | Lessons |
|---|---|---|
| LCP | TTFB, load delay, load duration, render delay | 6.1, 6.2, chapters 7 and 13–14 |
| INP | Input delay, processing, presentation delay | 11.1, 11.2, chapter 10 |
| CLS | Which element moved, and why | 9.1, 9.2, 8.2 |

RUM attribution (lesson 18.1) often names the element or script directly. Then reproduce it in the lab:
Performance panel with CPU and network throttling, or Lighthouse (lesson 5.1).

**Step 4. Rank the fixes.** For each possible fix, estimate:

- **Reach**: how many visits it affects (which pages, which devices),
- **Impact**: how much it moves the metric, from the breakdown (removing a 600 ms load delay vs. 50 ms),
- **Effort and risk**: a one-line attribute or a rewrite of the rendering approach.

High reach and impact with low effort comes first. Moving the LCP image into the HTML (lesson 6.2) is
the classic example: one line, large effect, every visit.

**Step 5. Fix one thing, measure in the lab.** Compare before and after under the same conditions
(lesson 12.3 did this for the café page).

**Step 6. Confirm in the field.** Lab improvements must show up for real visitors. With RUM you see it
within days; CrUX takes up to 28 days (lesson 5.3). Then add a budget so it doesn't come back (chapter
19).

## Triage by impact

> **Key idea:** rank by **how many visitors** a fix helps **and how much**.

```text
Fix                                   Reach         Impact          Effort
Hero image as <img> + fetchpriority   all visits    LCP -0.6 s      tiny
Defer chat widget until opened        all visits    INP, TBT        small
Reserve space for hours banner        all visits    CLS -0.02       tiny
AVIF + srcset for menu photos         phone visits  LCP, data       medium
Move booking page to SSR              booking only  LCP             large
```

(Effects for the first three come from the café test pages; the rest are estimates to show the method.)

A visitor-impact view also stops wasted effort: a perfect Lighthouse score on a page nobody visits, or
shaving 20 ms off a TTFB that is already 0.2 s, helps no one.

## Writing it down

> **Key idea:** every finding needs **evidence**, a **fix** and a **way to verify**.

For each item in the report:

- **what** is wrong, in plain words,
- the **evidence**: the number, the page, the device, the breakdown,
- the **fix** and its estimated effect,
- **how to verify**: which metric should move, in the lab and in the field.

Lesson 20.2 turns this into a full audit report for the café.

> **You might think:** an audit is finished when the report is delivered.
>
> **Actually:** it is finished when the field data **shows** the improvement, and a budget protects it.

## Common mistakes

- **Starting from Lighthouse instead of the field.** You optimise what the tool sees, not what visitors
  feel.
- **Mixing phones and desktop.** The worst experience hides in the average.
- **Fixing everything at once.** You can't tell which change helped, or which one hurt.
- **Stopping at the lab result.** Confirm with field data.

## Recap

- Start from field data per page and device; pick the worst metric on the most visited pages.
- Diagnose with the LCP, INP and CLS breakdowns and attribution, then reproduce in the lab.
- Rank fixes by reach, impact, effort and risk.
- Fix one thing at a time, measure in the lab, confirm in the field, then add a budget.
- Every finding needs evidence, a fix and a way to verify it.

**You now have a method for any site.** Next, lesson 20.2 uses it for a complete audit report of the café.
