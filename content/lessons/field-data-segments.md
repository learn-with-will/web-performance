---
slug: field-data-segments
title: "Field data segments"
topic: rum
kind: concept
summary: "Split field data by device, connection, country and page type to find the visitors with the worst experience, and read percentiles correctly."
goal: "Split field data into useful segments and explain why one overall number can hide a poor experience for many visitors."
requires: [web-vitals-library]
aliases: [segmenting-field-data]
tags: [rum, field-data, segments, percentiles]
related: [web-vitals-library, field-data, core-web-vitals]
---
## Why you need it

> **Key idea:** one overall number is an **average of very different people**.

Suppose that after a month of RUM, the café's overall LCP at the 75th percentile is 2.3 seconds: good. Yet customers
on the bus keep complaining. Splitting the same data by device shows why: desktop visitors, mostly the
staff and a few planners at work, have an LCP of 1.2 seconds; phone visitors, most of the customers,
are at 3.4 seconds. The good overall number came from mixing them.

Looking at groups separately is called **segmenting**, and it is how you find the people a site is
failing.

## The usual segments

> **Key idea:** split by what **changes the experience**: device, network, place, page.

| Segment | Why it matters |
|---|---|
| Device type (phone, tablet, desktop) | Processor speed and screen size change LCP and INP |
| Connection speed | Round trips and bandwidth change TTFB and LCP |
| Country or region | Distance to the server or CDN edge, typical devices and networks |
| Page or page type | Menu, blog and booking pages have different content and scripts |
| Navigation type | New load, reload, back/forward cache restore |
| New or returning visitor | Returning visitors have a warm cache |

CrUX uses some of these too. Its documentation lists **form factor** (`phone`, `tablet`, `desktop`,
from the browser's user-agent) and **country** (available in the BigQuery data, not in the CrUX APIs).
Its older *effective connection type* dimension was removed in February 2025 and replaced by a
round-trip-time metric.

With your own RUM (lesson 18.1) you choose the segments: send the page type, a device class and
`metric.navigationType` along with each metric.

## Percentiles per segment

> **Key idea:** compute the **75th percentile inside each segment**, not across all of them.

The 75th percentile of the whole site is not the 75th percentile of any group. Compute it per segment:

```text
LCP, 75th percentile          visits    p75
all visits                     12 400   2.3 s
  desktop                       4 100   1.2 s
  phone                         8 300   3.4 s
    phone, menu page            5 200   3.9 s
    phone, blog                 1 800   2.1 s
```

(The numbers in this example are made up to show the method.)

Now the target is clear: the menu page on phones. Two cautions:

- **Small segments are noisy.** A percentile from 40 visits jumps around from day to day. Only trust
  segments with enough visits, and combine rare ones.
- **Look at more than one percentile.** The 75th is the Core Web Vitals line, but the 90th or 95th
  shows how bad the worst common experience is.

## Hidden effects

> **Key idea:** a change in the **mix of visitors** can move the overall number without anything
> changing.

Segmenting also protects you from misleading trends:

- A newsletter brings many desktop readers one week: the overall LCP improves, although no page got
  faster.
- More visits are restored from the back/forward cache after you remove an `unload` listener (lesson
  13.3). web.dev notes this can make the remaining page loads look slower, because the instant ones are
  now counted as restores.
- A new market with slower phones opens: overall INP worsens, although nothing regressed.

When an overall number moves, look at the segments before concluding that the site changed.

> **You might think:** a good overall score means most visitors are happy.
>
> **Actually:** a large group of fast visits can **hide** a smaller group with a poor experience.
> Segment before you conclude.

## Common mistakes

- **Mixing desktop and phone.** Always look at them separately; web.dev and CrUX do.
- **Trusting tiny segments.** Too few visits give unstable percentiles.
- **Explaining a trend without checking the mix.** A change in who visits can move the overall numbers.

## Recap

- Segmenting splits field data into groups that experience the site differently.
- Useful segments are device, connection, country, page type, navigation type and new versus returning.
- CrUX offers form factor and, in BigQuery, country; effective connection type was removed in 2025.
- Compute the 75th percentile inside each segment, and ignore segments with too few visits.
- A change in the visitor mix can move overall numbers without any real change.

**You now know who has the worst experience.** Next, chapter 19 sets limits that keep it from getting
worse.
