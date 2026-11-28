---
slug: lighthouse-performance-score
title: "The Lighthouse performance score"
topic: measurement
kind: concept
summary: "How Lighthouse turns five lab metrics into one score from 0 to 100, why the score varies, and why it is not the goal."
goal: "Explain how the performance score is calculated from weighted metrics, why it varies, and what it cannot tell you."
requires: [lab-data-and-lighthouse]
aliases: [lighthouse-score-weights, lighthouse-score-traps]
tags: [lighthouse, score, lab-data]
related: [lab-data-and-lighthouse, field-data, core-web-vitals]
---
## Why you need it

> **Key idea:** one number is easy to share and **easy to misread**.

The café owner runs Lighthouse, sees a performance score of 62 in orange, and asks for "a green 90 by
Friday". Before anyone starts, it helps to know what the 62 is made of: which metrics move it, how
much, and what a higher score would and would not mean for the customers.

## From metrics to scores

> **Key idea:** each metric gets its **own score** first, compared with real websites.

Lighthouse does not add milliseconds together. It first converts each metric into a score from 0 to
100. To do that, it compares the value with real websites recorded by the **HTTP Archive**, a public
dataset of millions of pages:

- a value as good as the 25th percentile of those websites scores **50**,
- a value as good as the 8th percentile scores **90**.

In other words, to score 90 on a metric, the page must be faster than about 92 % of the websites in
the dataset. Near the top the curve flattens: going from fast to very fast earns only a few points.
Lighthouse uses separate curves for mobile and desktop.

## The weights

> **Key idea:** the score is a **weighted average** of five metric scores.

The overall performance score is a weighted average of the metric scores. These are the weights in
Lighthouse 13, the same as in Lighthouse 10:

| Metric | Weight |
|---|---|
| Total Blocking Time (TBT) | 30 % |
| Largest Contentful Paint (LCP) | 25 % |
| Cumulative Layout Shift (CLS) | 25 % |
| First Contentful Paint (FCP) | 10 % |
| Speed Index | 10 % |

Two things stand out:

- **TBT is the biggest weight.** It is the lab stand-in for responsiveness (lesson 4.1), so heavy
  JavaScript during the load costs many points.
- **INP is not in the score.** A page-load test has no interactions. Lighthouse reports an INP only in
  its *timespan* mode, where you interact with the page yourself, and it has no weight there either.

The final score is coloured: **0–49** red (poor), **50–89** orange (needs improvement), **90–100**
green (good). The weights have changed between versions, so scores from different Lighthouse versions
are not directly comparable.

## Why the score varies

> **Key idea:** the **same page** can score differently on two runs.

Run Lighthouse twice on the café page and you may get 62 and then 68. The performance-scoring
documentation lists common reasons:

- the page itself changes between runs: A/B tests, different ads, different third-party scripts,
- the network path to the server differs,
- the test runs on a different computer, or the computer is busy with something else,
- browser extensions or antivirus software interfere.

So treat a single score as an estimate. For decisions, run several times and compare the middle
values, on the same machine with the same settings.

## What the score is not

> **Key idea:** the score summarises **one lab run**, not your visitors' experience.

The score is useful as a quick summary and for spotting regressions. It is a poor *goal*:

- **It is not field data.** A page can score 95 and still fail the Core Web Vitals for real visitors
  on slower phones, or score 60 and pass them. Lesson 5.3 explains why lab and field differ.
- **It ignores INP.** The metric visitors feel most when they use a page is not part of it.
- **It can be gamed.** Hiding content from the lab test, or optimising only for the test conditions,
  raises the number without helping anyone.
- **It hides the trade-offs.** A higher score from a smaller TBT does not tell you which customers got
  a faster page.

> **You might think:** a score of 100 means the page is as fast as it can be.
>
> **Actually:** it means **this lab run** beat almost every website in the dataset on five metrics.
> Real visitors, real interactions and real devices can still tell a different story.

So when the café owner asks for a green 90, the better goal is: "pass the Core Web Vitals for mobile
visitors in the field", with the lab score as a tool for getting there.

## Common mistakes

- **Using the score as the target.** Target the Core Web Vitals in the field; use the score to track
  lab progress.
- **Comparing scores across Lighthouse versions.** Weights and curves change; compare like with like.
- **Panicking about a small change.** A few points up or down between runs is normal variation.

## Recap

- Each metric is scored 0–100 against real websites from the HTTP Archive.
- The 25th percentile of websites scores 50; the 8th percentile scores 90.
- The overall score weights TBT 30 %, LCP 25 %, CLS 25 %, FCP 10 % and Speed Index 10 %.
- Red is 0–49, orange 50–89, green 90–100; the score varies between runs.
- The score summarises one lab run and leaves out INP, so it is a tool, not the goal.

**You can now read the score with care.** Next, lesson 5.3 looks at field data: what real visitors
experience.
