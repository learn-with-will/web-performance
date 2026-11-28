---
slug: font-loading
title: "Font loading"
topic: fonts
kind: task
summary: "How the browser finds and loads web fonts, font-display, WOFF2, subsetting, and preloading the one font that matters."
goal: "Load the café's web font early and small, and choose a font-display value that keeps text visible."
requires: [responsive-images]
aliases: [font-display-strategies, shipping-woff2, font-subsetting, preloading-critical-fonts]
api: ["@font-face", "font-display", "unicode-range"]
tags: [fonts, font-display, woff2, preload]
related: [fallback-fonts, lcp-phases, render-blocking-css]
---
## Why you need it

> **Key idea:** a web font is found **late** and can **hide** your text while it loads.

The café uses a handwritten-style font for its name and headings. It gives the site character, but
it is one more file the first screen depends on, and a sneaky one: the browser only finds out it
needs the font after it has downloaded the CSS *and* found an element that uses it. Until the font
arrives, the browser may show no text at all.

This lesson loads the font early, makes it small, and keeps text visible while it loads.

## How fonts are discovered

> **Key idea:** a font downloads only when **a visible element uses it**.

A web font is declared with `@font-face` in CSS:

```css
/* styles.css */
@font-face {
  font-family: 'Cafe Script';
  src: url('/fonts/cafe-script.woff2') format('woff2');
  font-display: swap;
}
h1, h2 { font-family: 'Cafe Script', cursive; }
```

web.dev explains that the `@font-face` rule alone downloads nothing. The browser fetches the font
only once it knows a rendered element needs it, which means: the HTML has arrived, the stylesheet has
arrived, and style has been calculated. That makes fonts some of the latest requests in the waterfall,
often a **chain**: HTML, then CSS, then font.

Two ways to make it start earlier:

- **Put the `@font-face` rule in the HTML**, inside the inlined critical CSS (lesson 3.2), so the
  browser does not first wait for the external stylesheet. Inline the *declaration*, not the font file
  itself; web.dev advises against inlining font files.
- **Preload** the one font the first screen needs (below).

## font-display

> **Key idea:** `font-display` decides what visitors see **while the font loads**.

While a font loads, the browser can hide the text (a *block period*) or show it in a fallback font
and swap later (a *swap period*). `font-display` chooses. web.dev's table:

| Value | Text hidden for | Swap to the web font |
|---|---|---|
| `block` | up to about 3 s | any time later |
| `swap` | 0 ms | any time later |
| `fallback` | about 100 ms | only within about 3 s |
| `optional` | about 100 ms | not at all, if it wasn't ready |
| `auto` | the browser decides | the browser decides |

Showing invisible text is called **FOIT** (flash of invisible text); showing the fallback first and
then swapping is **FOUT** (flash of unstyled text). By default, Chrome and Firefox hide text for up to
3 seconds, and web.dev notes that Safari can hide it indefinitely.

Which to choose:

- **`swap`** shows text at once and always switches to the web font. Good when the font matters to
  the brand, like the café's headings. The switch can move text (lesson 8.2).
- **`optional`** shows text at once and uses the web font only if it is already there, usually from
  the cache on later visits. web.dev calls it the most performant option and notes it avoids
  font-swap layout shifts.
- **`block`** keeps text invisible; avoid it for body text. For LCP text, web.dev's advice is any value
  other than `auto` or `block`.

## Smaller font files

> **Key idea:** **WOFF2** only, and only the **characters you use**.

**WOFF2** is a font format compressed with Brotli. web.dev says it compresses about 30 % better than
the older WOFF, has the widest support, and quotes the advice to use only WOFF2. There is no reason to
ship TTF, EOT or WOFF to current browsers.

**Subsetting** removes the characters you don't need. A Latin font may contain hundreds to a thousand
glyphs (character shapes); a café menu in English needs far fewer. Tools such as glyphhanger or subfont
create a subset; check the font's licence first.

`unicode-range` tells the browser which characters a font file covers. If the page uses none of
them, the file is not downloaded at all:

```css
/* styles.css */
@font-face {
  font-family: 'Cafe Script';
  src: url('/fonts/cafe-script-latin.woff2') format('woff2');
  unicode-range: U+0000-00FF;   /* basic Latin: English and most of Western Europe */
  font-display: swap;
}
```

Google Fonts uses this to split fonts into many small files, one per alphabet.

## Try it

Preload the heading font so it starts with the HTML, not after the CSS:

```html
<!-- index.html (head) -->
<link rel="preload" href="/fonts/cafe-script-latin.woff2"
      as="font" type="font/woff2" crossorigin>
```

- `as="font"` and `type="font/woff2"` tell the browser what it is; a browser that doesn't support the
  type skips the download.
- `crossorigin` is **required**, even for a font on your own site. MDN explains that fonts are always
  fetched in CORS mode; without the attribute the preload doesn't match the real request and the font
  downloads twice.

Then open the Network panel, reload, and check that the `.woff2` request now starts next to the
stylesheet instead of after it, and that it appears only once.

Preload only the one or two fonts the first screen needs. web.dev warns that every preload takes
bandwidth from other files, and preload ignores `unicode-range`, so it downloads the file whether the
page needs it or not.

> **You might think:** self-hosting fonts is always faster than Google Fonts.
>
> **Actually:** web.dev says the benefit is less clear-cut than it seems, and depends on a CDN and
> HTTP/2. If you use a third-party font service, `preconnect` to it (lesson 15.1).

## Common mistakes

- **Missing `crossorigin` on a font preload.** The font is downloaded twice.
- **`font-display: block` on body text.** Visitors stare at a page without words for up to 3 seconds.
- **Shipping several formats and the whole character set.** WOFF2 and a subset are enough.
- **Preloading every weight and style.** Only the font the first screen needs is worth a preload.

## Recap

- A font downloads only after the CSS has arrived and an element uses it, so it starts late.
- Inline the `@font-face` declaration and preload the one font the first screen needs.
- `font-display: swap` shows text at once; `optional` also avoids swaps; avoid `block` for body text.
- Ship only WOFF2, subset the font, and use `unicode-range` to skip unused files.
- A font preload needs `as="font"`, `type` and `crossorigin`.

**Your font now loads early and small.** Next, lesson 8.2 stops the text from jumping when the font
swaps in.
