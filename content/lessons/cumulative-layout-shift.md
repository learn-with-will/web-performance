---
slug: cumulative-layout-shift
title: "Cumulative Layout Shift (CLS)"
topic: core-web-vitals
kind: concept
summary: "What a layout shift is, how each shift is scored, how shifts are grouped into session windows, and which shifts don't count."
goal: "Explain how a layout shift is scored and grouped into CLS, and measure the shifts on the café page."
requires: [core-web-vitals]
aliases: [cumulative-layout-shift-metric]
api: ["PerformanceObserver", "layout-shift"]
tags: [cls, core-web-vitals, layout-shift]
related: [layout-shifts, dynamic-content-and-animations, fallback-fonts]
---
## Why you need it

> **Key idea:** content that **moves** while people read and tap is a bug they can feel.

On the café page, the opening hours are loaded a moment after the rest. When they arrive, a yellow
banner appears above the menu and pushes the menu down. Someone who was about to tap "Latte" taps
"Croissant" instead.

**Cumulative Layout Shift** turns that experience into a number: how much visible content moved
unexpectedly, and how far.

> **Layout shift:** a visible element changes its position from one frame to the next, without the
> visitor causing it.

## One layout shift

> **Key idea:** a shift's score is **how much** of the screen moved **times how far** it moved.

The browser scores each shift with two fractions, both measured against the viewport:

- The **impact fraction** is how much of the viewport the moving elements cover, counting both where
  they were and where they are now.
- The **distance fraction** is how far the elements moved, divided by the viewport's larger dimension
  (its height, on a phone held upright).

```text
layout shift score = impact fraction × distance fraction
```

web.dev's example: an element that covers half the viewport moves down by a quarter of the viewport.
Old and new position together cover 75 % of the viewport, so the impact fraction is 0.75. The
distance fraction is 0.25. The score is 0.75 × 0.25 = **0.1875**.

Only elements whose **start position** changes count as shifting. Adding a new element is not a
layout shift on its own, and neither is an element growing without moving anything. It is the
elements *pushed* by it that shift. And an element moved with CSS `transform` does not cause a layout
shift, which is why chapter 9 animates with `transform`.

## Session windows

> **Key idea:** CLS is the **worst burst** of shifts, not the sum of the whole visit.

A long visit can have many small shifts. Simply adding them up would punish pages people keep open
for a long time. So the browser groups shifts into **session windows**:

- a window collects shifts that happen less than **1 second** apart,
- and it is closed after **5 seconds** at most.

**CLS is the total of the window with the largest total.** One bad burst of shifts sets the score.

| CLS | Rating |
|---|---|
| 0.1 or less | Good |
| up to 0.25 | Needs improvement |
| more than 0.25 | Poor |

## Shifts that don't count

> **Key idea:** a shift the visitor **caused** is expected.

If someone taps "Show more" and the menu opens, the content below moves, but that is what they asked
for. Shifts that happen within **500 ms** after a tap, a click or a key press are marked with
`hadRecentInput` and left out of CLS.

Scrolling, dragging and pinch-zooming are not counted as such input. A banner that pushes content
while the visitor scrolls still counts.

## Measuring CLS

> **Key idea:** a `PerformanceObserver` for `layout-shift` shows **every shift**.

On the café test page, a script adds the opening-hours banner one second after the page loads. This
observer records the shifts:

```javascript
// console (DevTools)
new PerformanceObserver((list) => {
  for (const shift of list.getEntries()) {
    console.log(shift.value.toFixed(4), shift.hadRecentInput, shift.sources);
  }
}).observe({ type: 'layout-shift', buffered: true });
```

The test recorded one shift with a score of **0.0198**, with `hadRecentInput: false`. That is
under 0.1, so this single shift would still be rated good, but the visitor who tapped the wrong drink
would not agree: the score depends on how much moves, not on what the visitor was doing. A larger
banner, or several late elements, would quickly add up.

`sources` lists the elements that moved, with their old and new positions, so you can see *what*
shifted. For real monitoring, the web-vitals library's `onCLS()` does the session-window maths for
you (lesson 18.1).

> **You might think:** a page with a good CLS never annoys anyone with shifts.
>
> **Actually:** CLS is a **75th percentile** of a score. A small shift in exactly the wrong place, under
> a finger, can still cause a wrong tap. Aim to remove shifts, not just stay under 0.1.

## What causes shifts

> **Key idea:** most shifts come from things that arrive **without reserved space**.

Chapter 9 fixes these one by one. The usual causes are:

- images and videos without `width` and `height`, which take no space until they load,
- content inserted above existing content: banners, ads, cookie notices,
- web fonts that swap in with a different size than the fallback font (chapter 8),
- animations that change `top`, `left`, `width` or `height` instead of `transform`.

## Common mistakes

- **Testing without scrolling.** In the field, shifts during scrolling count; in a quick lab test
  you may never see them.
- **Assuming a shift after a tap never counts.** Only shifts within 500 ms of the input are excluded.
- **Animating layout properties.** Changing `top` or `height` in an animation shifts content in every
  frame; `transform` does not.

## Recap

- A layout shift is visible content changing position without the visitor causing it.
- Each shift scores impact fraction × distance fraction.
- Shifts less than 1 s apart form a session window of at most 5 s; CLS is the worst window.
- Shifts within 500 ms of a tap, click or key press are excluded.
- Good CLS is 0.1 or less at the 75th percentile.

**You can now measure how much a page moves.** Next, lesson 4.4 measures how quickly it reacts:
Interaction to Next Paint.
