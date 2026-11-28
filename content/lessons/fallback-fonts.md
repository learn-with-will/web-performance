---
slug: fallback-fonts
title: "Fallback fonts"
topic: fonts
kind: troubleshoot
summary: "Why text jumps when a web font swaps in, and how size-adjust and metric overrides make the fallback font take the same space."
goal: "Explain why a font swap shifts text, and build an adjusted fallback font that takes the same space as the web font."
requires: [font-loading]
aliases: [font-fallback-metric-overrides, preventing-font-layout-shifts]
api: ["size-adjust", "ascent-override", "font-display: optional"]
tags: [fonts, cls, size-adjust, fallback]
related: [font-loading, layout-shifts, cumulative-layout-shift]
---
## What you see

The café page shows its headings and menu at once in a system font, thanks to `font-display: swap`
(lesson 8.1). A moment later the web font arrives, the text redraws in the café's own font, and
everything below it moves: the heading got a little wider, wrapped onto a second line, and pushed the
menu down by a line. A visitor about to tap "Latte" taps the item below it.

In the Network panel the font arrives at the same moment the text jumps; in the layout-shift observer
from lesson 4.3 a shift appears at that time, with the heading's paragraph in its `sources`.

## Why it happens

Two fonts at the same `font-size` rarely take the same space. Each font has its own:

- **average character width**, so the same words make a longer or shorter line,
- **ascent** and **descent**, the height above and below the baseline that CSS uses to build each line
  box,
- **line gap**, the extra space the font asks for between lines.

So when the browser swaps the fallback for the web font, lines change width and height, text may wrap
differently, and every element below moves. Chrome's article on font fallbacks names this swap as a
common cause of layout shifts. web.dev adds that even hidden text (with `block`) is laid out in the
fallback font first, so it shifts too; it is only less visible.

## How to fix it

**1. Make the fallback take the same space.** Create a second `@font-face` that points at a font the
visitor already has, such as Arial, and adjust its size and line metrics to match the web font:

```css
/* styles.css */
@font-face {
  font-family: 'Cafe Script Fallback';
  src: local('Arial');
  size-adjust: 104%;
  ascent-override: 92%;
  descent-override: 24%;
  line-gap-override: 0%;
}
h1, h2 { font-family: 'Cafe Script', 'Cafe Script Fallback', cursive; }
```

| Descriptor | What it changes |
|---|---|
| `size-adjust` | Scales the glyphs and all metrics by a percentage, to match character width |
| `ascent-override` | The height above the baseline used for line boxes |
| `descent-override` | The height below the baseline |
| `line-gap-override` | The extra space between lines |

The numbers above are examples; the right values come from the two fonts' own metrics. Chrome's
article gives the formulas (for example, `size-adjust` = the web font's average character width
divided by the fallback's) and names tools that compute them for you, such as **Fontaine** (also in
Nuxt as `@nuxtjs/fontaine`) and `next/font` in Next.js. Order matters in `font-family`: the web font
first, then the adjusted fallback.

`local('Arial')` uses a font installed on the device. Arial and Times New Roman are on most desktops,
but not on Android, which has Roboto instead, so a good setup lists a fallback per platform.

**Support.** `size-adjust` is Baseline: all major browsers since 2023 (Safari since 17). The three
override descriptors are supported in Chromium and Firefox, but MDN marks them as limited
availability, so check its table for Safari. Browsers that don't support a descriptor simply ignore
it, so the page is never worse than without it.

**2. Or don't swap at all.** With `font-display: optional` the web font is used only if it is ready at
the first layout, so there is no swap and no shift. On a first visit people may see the system font;
on later visits the font usually comes from the cache. web.dev calls this the most performant option.

**3. Load the font sooner.** A font that arrives before the first paint (preloaded, lesson 8.1) has
nothing to swap. It does not guarantee it on slow networks, so combine it with 1 or 2.

**Check the fix** the same way you found the problem: reload with a slow network in the Network panel
and watch the layout-shift observer. The shift at the moment the font arrives should disappear, or
shrink to almost nothing.

> **You might think:** `font-display: swap` is the cause, so the fix is `block`.
>
> **Actually:** `block` hides the text and **still** shifts it when the font arrives. Keep the text
> visible and make the fallback the same size instead.

## Recap

- A font swap shifts text because two fonts differ in character width, ascent, descent and line gap.
- An adjusted fallback `@font-face` with `src: local(...)` and `size-adjust` plus the three overrides
  takes the same space as the web font.
- Tools such as Fontaine and `next/font` compute the values; don't guess them.
- `font-display: optional` avoids the swap entirely, at the cost of the fallback on some first visits.
- Preloading the font helps, but only a matched fallback or `optional` removes the shift reliably.

**Your text now stays put while fonts load.** Next, chapter 9 removes the other layout shifts on the
café page.
