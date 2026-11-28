---
slug: interaction-to-next-paint
title: "Interaction to Next Paint (INP)"
topic: core-web-vitals
kind: concept
summary: "What counts as an interaction, the three phases of its delay, how one INP value is chosen for a visit, and why INP replaced FID."
goal: "Explain what INP measures, name the three phases of an interaction, and describe how the reported INP value is chosen."
requires: [core-web-vitals]
aliases: [interaction-to-next-paint-metric]
api: ["PerformanceObserver", "event"]
tags: [inp, core-web-vitals, responsiveness]
related: [input-delay, event-handlers-and-presentation-delay, event-loop-and-long-tasks]
---
## Why you need it

> **Key idea:** a tap with **no visible reaction** feels like a broken button.

A customer taps "Add to order" on the café page. The code behind the button recalculates the order,
updates the basket and sends some analytics. Until all of that is done, the screen does not change.
After a moment the customer taps again, and orders two lattes.

**Interaction to Next Paint** measures that moment: from the tap until the screen shows the result.

> **INP:** for the interactions on a page, the time from the input until the browser paints the next
> frame. Good is 200 ms or less; poor is more than 500 ms.

## What counts as an interaction

> **Key idea:** **click**, **tap** and **key press**; not hovering or scrolling.

web.dev lists the inputs INP observes:

- a click with a mouse,
- a tap on a touchscreen,
- a key press, on a physical or on-screen keyboard.

Hovering and scrolling are not interactions for INP (smooth scrolling is a different problem). If a
visitor only scrolls and reads, or the visit is from a bot, there is **no INP value** for that visit.

One interaction can fire several events: a tap fires `pointerdown`, `pointerup` and `click`. INP
groups them and measures the longest of them as one interaction.

## The three phases

> **Key idea:** **waiting**, **working**, **drawing**.

Every interaction's time is made of three parts:

```sequence
@steps
actor user: Customer @primary
actor main: Main thread | runs the page's JavaScript
actor screen: Screen @green
user -> main: Taps "Add to order"
= The tap is queued as an event.
note main: Input delay | busy with other work @amber
= If the main thread is still running another task, the event waits for it to finish.
note main: Processing | the click handler runs @blue
= Then the event handlers run: the code that updates the order.
note main: Presentation delay | style, layout, paint @neutral
= Finally the browser works out the new styles and layout and paints the frame.
main -> screen: Next frame shows the basket
= INP for this interaction ends here, when the frame is presented.
```

| Phase | What happens | Typical cause when it is long |
|---|---|---|
| Input delay | The event waits for the main thread | Another script is running (a long task) |
| Processing duration | Event handlers run | Too much work in the handler |
| Presentation delay | Style, layout and paint of the next frame | A large DOM or expensive layout |

The **main thread** is the single thread where the browser runs a page's JavaScript and does its
style and layout work. Chapter 10 explains it; chapter 11 fixes each phase.

## One value per visit

> **Key idea:** INP reports one of the **slowest** interactions of the visit.

A visit can have many interactions. To give the visit one INP value, web.dev describes this rule:

- For most visits, INP is the **slowest** interaction.
- On pages with many interactions, one slowest interaction is ignored for every **50** interactions,
  so a single unlucky hiccup on a long session does not decide the result.

Then, as for every Core Web Vital, a page's INP is the **75th percentile** of its visits.

Using the slowest interaction, not the average, is deliberate: the one sluggish tap is the one the
customer remembers.

## Why INP replaced FID

> **Key idea:** FID measured **only the wait** before the **first** interaction.

The earlier metric, First Input Delay (FID), had two blind spots:

- it measured only the **first** interaction of a visit,
- it measured only the **input delay**, not the time the handler took or the time to paint.

A page could have a perfect FID and still take a second to react to every tap after the first. INP
covers every interaction and the whole time until the screen changes. It became a stable Core Web
Vital and replaced FID in March 2024.

## Measuring INP

> **Key idea:** INP needs a **real person** to interact.

There is no INP without an interaction, so a page-load test cannot measure it. In the lab, Lighthouse
reports **Total Blocking Time** instead (lesson 4.1), which hints at how busy the main thread is. To
measure a single interaction yourself, use the **Performance** panel in DevTools: record, tap the
button, and look at the interaction's three phases. For real visitors, the web-vitals library's
`onINP()` reports the value and can tell you which phase was slow (lesson 18.1).

```javascript
// main.js (field measurement, see lesson 18.1)
import { onINP } from 'https://unpkg.com/web-vitals@5?module';

onINP((metric) => console.log('INP', Math.round(metric.value)));
```

`onINP` reports when the page is hidden or closed, because only then is the visit's slowest
interaction known.

> **You might think:** a fast-loading page is automatically responsive.
>
> **Actually:** INP is about what happens **after** the load. A page that loads in one second can
> still freeze for 400 ms on every tap.

## Common mistakes

- **Testing on a fast laptop.** Handlers that take 30 ms there can take several times longer on a
  cheap phone.
- **Looking only at the click handler.** The tap may have waited for another script (input delay) or
  for a slow layout afterwards (presentation delay).
- **Expecting a lab score for INP.** Use TBT as a hint in the lab, and field data for the real value.

## Recap

- INP measures the time from a click, tap or key press until the next frame is painted.
- Each interaction has an input delay, a processing duration and a presentation delay.
- A visit's INP is its slowest interaction, ignoring one per 50 interactions on busy pages.
- Good INP is 200 ms or less at the 75th percentile; poor is more than 500 ms.
- INP replaced First Input Delay as a Core Web Vital in March 2024.

**You now know all three Core Web Vitals.** Next, chapter 5 shows how to measure them in the lab and
in the field.
