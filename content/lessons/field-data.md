---
slug: field-data
title: "Field data"
topic: measurement
kind: concept
summary: "Performance data from real visitors: real-user monitoring, the Chrome UX Report, PageSpeed Insights, and why lab and field numbers differ."
goal: "Find a site's field data in PageSpeed Insights, explain where CrUX data comes from, and explain why lab and field numbers differ."
requires: [lighthouse-performance-score]
aliases: [field-data-and-rum, chrome-ux-report-crux, pagespeed-insights-analysis, why-lab-and-field-differ]
tags: [field-data, crux, pagespeed-insights, rum]
related: [lab-data-and-lighthouse, web-vitals-library, field-data-segments]
---
## Why you need it

> **Key idea:** only **real visits** show what real visitors experience.

Suppose Lighthouse gives the café page a good LCP in the lab. But the café's customers are mostly
on phones, many of them on the bus, and some arrive from a slow link in a newsletter. What is their
LCP? No lab test can tell you. For that you need **field data**: measurements collected in the
browsers of real visitors.

> **Field data:** performance data collected from real visits to a site. Collecting it yourself is
> called **real-user monitoring (RUM)**.

## Two sources of field data

> **Key idea:** Chrome collects some field data **for you**; you can collect your own.

There are two ways to get field data:

- **Your own RUM.** A small script on your pages measures each visit and sends the numbers to a server
  you control. You see every visitor, every page and every detail you choose to record. Lesson 18.1
  builds this with the web-vitals library.
- **The Chrome UX Report (CrUX).** Google's public dataset of real Chrome visits to popular sites. You
  set nothing up, but you get less detail and only for sites with enough traffic.

This lesson uses CrUX, because you can look at it for any popular site today.

## The Chrome UX Report

> **Key idea:** CrUX is the field data behind the **Core Web Vitals assessment**.

CrUX collects data only from some Chrome users: on desktop (Windows, macOS, ChromeOS, Linux) or
Android, who have turned on usage-statistics reporting and browser history sync. Chrome on iOS, other
Chromium-based browsers such as Edge, and apps that show pages in a WebView are not included.

A page or site appears in CrUX only if it is public and **sufficiently popular**; Google does not
publish the exact threshold. Data is kept as:

- **URL-level** data, for a single page,
- **origin-level** data, for all pages of a site together (an *origin* is the scheme and host, such
  as `https://cornercafe.example`).

Each value covers the visits of the previous **28 days**, so a fix you ship today shows its full
effect in CrUX only about four weeks later. Like the Core Web Vitals themselves, CrUX reports the
75th percentile.

## PageSpeed Insights

> **Key idea:** PageSpeed Insights shows **field data on top**, **lab data below**.

PageSpeed Insights (PSI) is a web page from Google: enter a URL and it shows two kinds of results.

- At the top, **field data from CrUX** for the last 28 days: LCP, INP and CLS, plus FCP and TTFB, for
  mobile and desktop separately. It says whether the page **passes the Core Web Vitals assessment**:
  the 75th percentile of LCP, INP and CLS must all be good (or LCP and CLS, if there is not enough INP
  data).
- Below, **lab data**: a Lighthouse run on Google's servers, with the performance score and insights
  from lesson 5.1.

If a page has too little traffic for URL-level data, PSI falls back to the origin's data and says so.
If the whole origin has too little, PSI shows no field data at all, only the lab test. A small café
site will often be in that situation, which is one reason to collect your own RUM.

## Why lab and field differ

> **Key idea:** the lab is **one visit**; the field is **every visit**.

It is normal for the lab and the field to disagree, sometimes a lot. web.dev lists reasons such as:

- **Different devices and networks.** The lab simulates one phone on one network; the field has every
  phone and every network.
- **Different LCP elements.** Screen size, being signed in, A/B tests or a cookie banner can make a
  different element the largest one.
- **Cache.** The lab usually loads with an empty cache; many real visitors already have some files,
  or come back through the browser's back/forward cache, which is almost instant.
- **Interaction.** The field stops looking for LCP when the visitor scrolls or taps; it counts layout
  shifts that happen while scrolling; and only the field has INP.

> **You might think:** if the lab and the field disagree, one of them is wrong.
>
> **Actually:** they measure **different things**: one controlled visit versus thousands of real
> ones. Use the field to decide what matters, the lab to find out why.

web.dev's advice is to prioritise with field data and to debug with lab data. The lab is also useful
for slow devices and networks that may be missing from your field data, because people who cannot
load the site at all never get measured.

## Common mistakes

- **Expecting CrUX to update the day after a fix.** It covers the last 28 days.
- **Reading origin data as page data.** When PSI falls back to the origin, the numbers describe the
  whole site, not the page you entered.
- **Assuming every visitor is in CrUX.** Only some Chrome users are; Safari and Firefox users are not.
  Your own RUM covers them too.

## Recap

- Field data is measured on real visits; collecting your own is real-user monitoring.
- CrUX is Google's public field data from some Chrome users, for sufficiently popular pages and origins.
- CrUX values cover 28 days and report the 75th percentile.
- PageSpeed Insights shows CrUX field data and the Core Web Vitals assessment above a Lighthouse run.
- Lab and field differ in devices, caches, LCP elements and interactions; decide with field data.

**You now know both sides of measurement.** Next, lesson 5.4 puts them together in a first audit of
the café page.
