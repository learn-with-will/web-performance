---
slug: dynamic-content-and-animations
title: "Dynamic content and animations"
topic: layout-stability
kind: task
summary: "Reserve space for content that arrives late, such as the opening-hours banner, and animate with transform instead of layout properties."
goal: "Stop late content and animations from shifting the page by reserving space and animating with transform and opacity."
requires: [layout-shifts]
aliases: [reserving-space-for-dynamic-content, shift-free-css-animations]
api: ["min-height", "transform", "opacity"]
tags: [cls, animations, transform, dynamic-content]
related: [layout-shifts, cumulative-layout-shift, event-handlers-and-presentation-delay]
---
## Why you need it

> **Key idea:** content that arrives **after** the first layout needs a **place** waiting for it.

The café's opening hours come from a small script that runs after the page has loaded (lesson 5.4).
When the banner appears, it pushes the menu down. Images can get `width` and `height`, but this banner
is built by JavaScript from data that arrives later. The same happens with cookie notices, "you might
also like" boxes and late ads.

Animations can shift the page too, if they move things the wrong way. This lesson fixes both.

## Try it

The café test page inserted the banner one second after loading, first without and then with a
reserved space, at 375 pixels wide:

```html
<!-- index.html -->
<div id="hours" class="hours-slot"></div>
<section class="menu">...</section>
```

```css
/* styles.css */
.hours-slot { min-height: 72px; }   /* the banner's height: 24px padding + one line */
```

```text
banner inserted, no reserved space   shift 0.017
banner inserted into a 72px slot      no shift
```

The empty `.hours-slot` takes 72 pixels from the start, so the menu is already placed where it will
stay. When the banner arrives, it fills the reserved space and nothing else moves.

## Reserving space

> **Key idea:** reserve the **likely** size; a **placeholder** is better than an empty gap.

A few ways to keep late content from pushing the page:

- **`min-height` on the container**, with the size the content usually has, as above.
- **A placeholder or skeleton** in that space: a grey box the size of the banner, so the space doesn't
  look broken while it waits.
- **Put late content lower down.** A banner inserted *below* the menu, or at the bottom of the screen,
  moves nothing the visitor is looking at. web.dev suggests placing late content lower in the
  viewport when you can.
- **Show it on request.** Content that appears because the visitor tapped something does not count
  toward CLS if it appears within 500 ms of the tap (lesson 4.3). If it needs a slow network request
  first, reserve the space right away, at the tap.
- **Overlay instead of insert.** A cookie notice fixed to the bottom of the screen (`position: fixed`)
  covers content instead of moving it.

If the late content may not come at all, keep the reserved space anyway, or fill it with something.
Removing it later is another shift.

## Animations

> **Key idea:** animate **`transform`** and **`opacity`**, not `top`, `left`, `width` or `height`.

The café's "Added to order" message slides down 40 pixels when it appears. There are two ways to write
that:

```css
/* styles.css (shifts the page) */
.toast.show { top: 40px; }
```

```css
/* styles.css (no shift) */
.toast.show { transform: translateY(40px); }
```

On the test page, moving the element with `top` produced a layout shift of **0.0066**; the same
movement with `transform` produced **none**.

The difference is in the rendering steps from lesson 3.1. `top`, `left`, `width`, `height` and
`margin` change the element's **layout** position, so the browser recalculates layout, and elements
whose start position changed count as shifted. `transform` moves the element only when the layers are
put together at the **composite** step: its layout box stays where it was, nothing else moves, and no
layout shift is reported. web.dev lists `translate`, `scale`, `rotate` and `skew` transforms as
animations that do not trigger re-layout.

The same is true for performance in general. Changing layout properties every frame of an animation
makes the browser redo layout and paint every frame, which is easy to drop below the 60 frames per
second the RAIL model aims for (lesson 1.2). `transform` and `opacity` can usually be handled at the
composite step only, which is much cheaper.

| Instead of animating | Animate |
|---|---|
| `top`, `left` | `transform: translate()` |
| `width`, `height` | `transform: scale()` |
| `display` switched on and off for a fade | `opacity` |

> **You might think:** an animation the visitor sees is never an "unexpected" shift.
>
> **Actually:** the browser can't tell. A layout-changing animation that starts without a recent tap
> counts toward CLS like any other shift.

## Common mistakes

- **Inserting banners and notices at the top of the page.** Reserve their space, or put them where
  they move nothing.
- **Collapsing a reserved space when the content fails to load.** That is a shift of its own.
- **Animating `top`, `height` or `margin`.** Use `transform` and `opacity`.
- **Reserving too little space.** Measure the real content's height on small screens, where text wraps
  more.

## Recap

- Late content shifts the page unless a space is reserved for it before it arrives.
- On the café test page, the banner shifted the page by 0.017; in a 72px `min-height` slot, not at all.
- Use `min-height`, placeholders, lower placement, overlays, or content shown on a tap.
- Animate `transform` and `opacity`; on the test page `top` shifted the page and `transform` did not.
- Layout-property animations also cost layout and paint every frame.

**The café page now stays still.** Next, chapter 10 looks at the main thread, where slow clicks start.
