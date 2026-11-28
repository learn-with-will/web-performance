---
slug: web-performance
title: "Web performance"
topic: web-performance
kind: concept
summary: "What a fast page means to the people using it: loading, staying still and responding, on their devices, not yours."
goal: "Explain the three kinds of speed a page needs, who a slow page hurts most, and why speed is measured, not guessed."
aliases: [what-web-performance-means, business-and-human-impact]
tags: [performance, users, basics]
related: [perceived-performance, core-web-vitals, navigation]
---
## Why you need it

> **Key idea:** a page can look **finished** to you and still feel broken to the people using it.

The Corner Café has a small website: a big photo of the café, the menu, the opening hours and an
"Add to order" button. On the owner's laptop, on the café's fast Wi-Fi, it opens instantly.

A customer standing at the bus stop sees something else. On an older phone with a weak signal, the
screen stays white for a few seconds. Then the menu appears, but just as they reach for "Latte", a
banner with the opening hours pushes everything down and they tap "Croissant" instead. When they tap
"Add to order", nothing seems to happen for a moment, so they tap again and order two.

Nothing in that story is a bug. Every feature works. The page is simply **slow** in three different
ways, and this course is about finding and fixing each of them.

> **Web performance:** how quickly a page loads, shows useful content and reacts to the person using
> it, measured on the devices and networks real visitors have.

## Three kinds of fast

> **Key idea:** "fast" means **loading**, **staying still** and **responding**.

People often say a site is "slow" when they mean one of three separate things:

| Kind of speed | The visitor asks | In the café story | Metric |
|---|---|---|---|
| Loading | When can I see the content? | The white screen | LCP |
| Visual stability | Does it stay put? | The banner pushing the menu | CLS |
| Responsiveness | Does it react to my tap? | The silent button | INP |

The metrics are **Largest Contentful Paint** (LCP), **Cumulative Layout Shift** (CLS) and
**Interaction to Next Paint** (INP).

These three metrics are the **Core Web Vitals**, the numbers Google recommends every site track.
Chapter 4 explains each of them, and Track 2 fixes them one cause at a time.

The three are independent. A page can load quickly and still jump around, or show everything at
once and then freeze for a second on every tap. Improving one does not fix the others, which is why
"the site is slow" is never a precise enough bug report.

## Fast for whom?

> **Key idea:** speed depends on the visitor's **device** and **network**, not only on your code.

The same page takes a different time for every visitor. Three things change it:

- **The network.** A phone on mobile data far from the server waits much longer for each message
  than a laptop on office fibre. Chapter 2 shows exactly where that waiting goes.
- **The device.** A cheap or old phone runs JavaScript several times slower than a new laptop. Code
  that takes 50 ms on your machine can take far longer on theirs.
- **What is already cached.** A returning visitor may already have the photo and the stylesheet;
  a first-time visitor downloads everything.

So there is no single "load time" for a page. There is a spread of times, from the luckiest visitor
to the unluckiest. Performance work is mostly about the slow end of that spread: the people for whom
the page is worst. Chapter 4 shows how the Core Web Vitals handle this by looking at the 75th
percentile, a value that three out of four visits beat.

> **You might think:** the site is fast because it is fast on my computer.
>
> **Actually:** your computer is probably one of the **fastest** that will ever open it. Measure
> with a slow phone and a slow network in mind.

## Why it matters

> **Key idea:** a slow page costs people **time**, **money** and sometimes **access**.

**People give up.** When a page shows nothing, people leave; when it jumps around, they tap the wrong
thing; when it does not react, they tap twice or decide it is broken. Every one of those moments is
a customer who did not order a latte.

**It is part of accessibility.** MDN describes web performance as part of web accessibility: a page
that needs a fast device and a fast connection shuts out people who do not have them.

**Data costs money.** Many people pay for mobile data by the megabyte. A heavy page is not just slow
for them, it is expensive.

**It affects the business.** Many companies have published case studies in which a faster site went
together with more visits, more sign-ups or more sales. web.dev and MDN both link to collections of
them. The exact numbers differ from site to site, so the useful lesson is the direction, not a
promise of a particular percentage for yours.

## Measure, don't guess

> **Key idea:** performance work starts and ends with a **measurement**.

It is tempting to "optimise" by habit: compress everything, add a cache, remove a library. Some of
those changes help, some do nothing, and some make things worse. Without a number before and after,
you cannot tell which.

This course works the way performance work does in practice:

1. **Measure** the page and find the slowest part (chapter 5 shows the tools).
2. **Understand** why it is slow, using how the browser works (chapters 2 and 3).
3. **Fix** that one cause (Track 2).
4. **Measure again** to prove the fix helped.

The Corner Café website appears in every lesson, so you can watch the same page get faster as you
learn.

## Common mistakes

- **Testing only on a fast laptop and fast Wi-Fi.** You see the best case, not the experience of most
  visitors.
- **Treating "slow" as one problem.** Ask which kind: loading, stability or responsiveness. Each has
  different causes and fixes.
- **Changing things without measuring.** Without a before and after number, you cannot know whether a
  change helped.

## Recap

- Web performance is how quickly a page loads, stays still and responds, for real visitors.
- The three kinds of speed map to the Core Web Vitals: LCP, CLS and INP.
- Speed depends on the visitor's network, device and cache, so focus on the slow end.
- A slow page costs people time, money and access, and costs the site visitors.
- Measure first, fix one cause, then measure again.

**You now know what "fast" means.** Next, lesson 1.2 looks at how fast a page *feels*, which is not
always the same as how fast it is.
