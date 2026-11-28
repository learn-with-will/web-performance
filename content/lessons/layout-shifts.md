---
slug: layout-shifts
title: "Layout shifts"
topic: layout-stability
kind: troubleshoot
summary: "Find which element moved and why, and stop images and embeds from shifting the page with width, height and aspect-ratio."
goal: "Find the element behind a layout shift, and reserve space for images and embeds with width, height and aspect-ratio."
requires: [fallback-fonts]
aliases: [anatomy-of-a-layout-shift, setting-explicit-image-dimensions]
api: ["width/height", "aspect-ratio", "LayoutShift.sources"]
tags: [cls, images, layout-shift, aspect-ratio]
related: [cumulative-layout-shift, dynamic-content-and-animations, responsive-images]
---
## What you see

The café menu page has a photo of the day's cake at the top, followed by the menu. On a slow
connection the menu appears first, right under the heading. A moment later the photo arrives and the
whole menu jumps down by the height of the photo.

On the café test page (375 pixels wide), this one jump was measured with the layout-shift observer
from lesson 4.3:

```text
image without width and height   shift 0.0415
same image with width and height  no shift
```

0.0415 is under the 0.1 limit on its own, but CLS adds up every shift in a burst, and this page has
more to come: the opening-hours banner and the font swap. Each small shift costs score and, worse,
wrong taps.

## Why it happens

The browser lays out the page with what it knows **now**. An `<img>` without `width` and `height` has
no known size until its file has downloaded, so it is laid out with a height of zero. Everything below
it is placed directly underneath. When the image arrives, its real height appears and everything
below moves down: that is the shift.

The same happens with anything whose size is only known later:

- `<img>` and `<video>` without dimensions,
- `<iframe>` embeds such as a map or a video player,
- ads, which often arrive from another server long after the page,
- content added by JavaScript, and web fonts (lessons 9.2 and 8.2).

### Finding the culprit

Before fixing, find out which element moved and which one caused it. Each layout-shift entry has
`sources`, a list of the elements that moved with their old and new rectangles:

```javascript
// console (DevTools)
new PerformanceObserver((list) => {
  for (const shift of list.getEntries()) {
    for (const s of shift.sources) {
      console.log(shift.value.toFixed(4), s.node, s.previousRect.y, '->', s.currentRect.y);
    }
  }
}).observe({ type: 'layout-shift', buffered: true });
```

`sources` names the elements that **moved**, such as the menu. The **cause** is usually the element
just above them that changed size: here, the image. In DevTools, the Performance panel and Lighthouse
show the same as the **Layout shift culprits** insight, which also tries to name the cause, such as an
unsized image or a web font.

## How to fix it

**1. Give every image `width` and `height`.** They don't fix the display size; CSS still does that.
They tell the browser the image's **aspect ratio** (its width divided by its height) before the file
arrives:

```html
<!-- menu.html -->
<img src="cake-of-the-day.jpg" width="1200" height="600" alt="Today's carrot cake">
```

```css
/* styles.css */
img { max-width: 100%; height: auto; }
```

Since 2019, browsers use the two attributes to compute a default aspect ratio. With `max-width: 100%`
and `height: auto`, the image is as wide as its column and exactly as tall as its ratio requires,
**before** it has loaded. On the test page, that removed the shift completely.

`width` and `height` should be the image's real pixel size, or any numbers with the same ratio. With
`srcset` (lesson 7.2), use the ratio of the images in the set; they should all share one.

**2. Use `aspect-ratio` for boxes that are not images.** An embedded map or video in an `<iframe>`
often has no intrinsic size. Reserve it with CSS:

```css
/* styles.css */
.map-embed { width: 100%; aspect-ratio: 16 / 9; }
```

`aspect-ratio` makes the box take its final height from its width before anything loads inside it.

**3. Reserve space for ads and embeds that vary.** If an embed can be one of several sizes, reserve the
most likely height with `min-height`. web.dev also advises not to collapse the space if nothing is
returned: an empty box that disappears is another shift.

**Check the fix** by reloading with a slow network and the observer running: the shift when the
image arrives should be gone.

> **You might think:** `width` and `height` attributes make images fixed-size and break responsive
> layouts.
>
> **Actually:** with `max-width: 100%` and `height: auto` in CSS, the image still **scales**; the
> attributes only give the browser the ratio it needs to reserve space.

## Recap

- An image without `width` and `height` takes no space until it loads, then pushes content down.
- On the café test page, one such image caused a shift of 0.0415; with dimensions, none.
- `sources` in a layout-shift entry, and the Layout shift culprits insight, show what moved and why.
- Give images `width` and `height` plus `max-width: 100%; height: auto` in CSS.
- Use `aspect-ratio` or `min-height` to reserve space for embeds and ads, and never collapse it.

**Images no longer push the page around.** Next, lesson 9.2 deals with content that arrives later and
with animations.
