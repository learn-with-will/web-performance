---
slug: lcp-resource-priority
title: "LCP resource priority"
topic: lcp
kind: task
summary: "Make the LCP image start downloading early: put it in the HTML, give it fetchpriority=\"high\", preload it when needed, and never lazy-load it."
goal: "Find why an LCP image starts late and fix it with an HTML img, fetchpriority, or a preload."
requires: [lcp-phases, network-waterfall]
aliases: [prioritizing-the-lcp-resource, fetchpriority-attribute, never-lazy-load-lcp]
api: ["fetchpriority", "rel=preload", "loading=lazy"]
tags: [lcp, images, fetchpriority, preload]
related: [lcp-phases, responsive-images, preconnect-and-preload]
---
## Why you need it

> **Key idea:** an image cannot download until the browser **knows** it exists.

The Corner Café home page opens with a big photo of the café. It is the largest thing on the
screen, so it is the page's **LCP element**: Largest Contentful Paint is the moment it appears.

A designer tidied up the code and moved the photo from an `<img>` into the CSS, as a background.
The page looks exactly the same, but LCP got worse. Lesson 6.1 split LCP into four parts; this change
made the second part, **resource load delay** (the time between the first byte of HTML and the
start of the image download), much longer. web.dev's advice is to keep that delay close to zero.
This lesson shows how.

## Try it

The café page was loaded from a local test server that waits a fixed time before sending each file:
300 ms for the HTML, 600 ms for the CSS and 800 ms for the image. That makes the order of the
downloads easy to see. First, the photo as a CSS background:

```html
<!-- index.html (before) -->
<link rel="stylesheet" href="styles.css">
...
<header class="hero hero-bg">
  <h1>Corner Café</h1>
</header>
```

```css
/* styles.css */
.hero-bg { background: url(hero.png) center / cover; }
```

Then the photo as an `<img>` in the HTML:

```html
<!-- index.html (after) -->
<header class="hero">
  <img src="hero.png" alt="Inside the café"
       width="1200" height="600" fetchpriority="high">
  <h1>Corner Café</h1>
</header>
```

The start and end of each download, read with the browser's Resource Timing API:

| Photo is a... | CSS (ms) | Image (ms) |
|---|---|---|
| CSS background | 332–941 | **942**–1763 |
| HTML `<img>` | 329–952 | **329**–1169 |

With the background, the image starts only after `styles.css` has arrived, because only then does the
browser read the rule that mentions `hero.png`. With the `<img>`, the browser finds the image while
reading the HTML and downloads it at the same time as the CSS. The image arrived about 600 ms
earlier, and not a single byte of it changed.

## Discovery

> **Key idea:** the LCP image should be **in the HTML** the server sends.

As soon as HTML arrives, the browser scans it for files to fetch: stylesheets, scripts, images. A file
named there starts early. web.dev lists three ways an LCP image hides from that scan:

- it is a **CSS background image**, as in the example,
- it is an `<img>` **added by JavaScript**, so it exists only after the script has run,
- a lazy-loading **library** hides its address in an attribute such as `data-src`, and a script
  copies it into `src` later.

The fix for all three is the same: put a real `<img src="...">` for the LCP image in the HTML.

## fetchpriority

> **Key idea:** `fetchpriority="high"` tells the browser this image **matters** more than the others.

Finding the image early is half the job. When many files compete for a slow connection, the browser
also decides which one goes first. According to web.dev, Chrome starts images at **Low** priority.
Since Chrome 117, the first five large images (bigger than 10,000 square pixels) start at **Medium**.
An image only moves to **High** after layout, once the browser sees it is on screen.

`fetchpriority="high"` gives the LCP image high priority from the start. In the test above it made no
difference, because three files on an idle local connection do not compete. On a real page with
dozens of requests on a phone network, it can move the image ahead of the others.

Use it on **one** image, two at most. web.dev warns that marking more images as high makes it
unhelpful: if everything is important, nothing is. The attribute is Baseline since October 2024
(Chrome and Edge 102, Firefox 132, Safari 17.2), and older browsers simply ignore it.

## Preload

> **Key idea:** a preload **announces** a file the HTML does not mention.

Sometimes the image has to stay in the CSS, for example when a theme you do not control sets it.
Then announce it in the `<head>`:

```html
<!-- index.html (head) -->
<link rel="preload" href="hero.png" as="image" fetchpriority="high">
<link rel="stylesheet" href="styles.css">
```

`as="image"` tells the browser what kind of file it is. In the test, the CSS-background version with
this preload started the image at 322 ms instead of 942 ms, like the `<img>` version, and the image
was downloaded only once.

A preload is an order, not a hint: the browser always downloads the file, even if the page never uses
it. So preload only the LCP image, only in the one format most visitors will use, and do not preload
an image that is already an `<img>` near the top of the HTML.

## Lazy loading

> **Key idea:** **never** put `loading="lazy"` on the LCP image.

`loading="lazy"` tells the browser to wait until an image is close to the screen before downloading
it. For a photo at the bottom of the menu, that saves data. For the LCP image it only adds delay: the
browser has to finish layout to learn that the image is on screen, and only then starts the download.

web.dev compared real-user data (CrUX): pages using built-in lazy loading had a median LCP of
3,546 ms, against 2,922 ms for pages without it. That is a correlation, not proof, but a WordPress
experiment pointed the same way: loading the images at the top of the page eagerly improved LCP.

> **You might think:** lazy loading every image is a safe default.
>
> **Actually:** it is safe only **below the fold** (the part of the page you must scroll to see).
> Images visible on the first screen should load normally.

## Common mistakes

- **Putting the hero image in CSS or JavaScript.** It looks the same, but it starts late. Use an
  `<img>` in the HTML.
- **`fetchpriority="high"` on every image.** The hint only works when it singles out one or two.
- **Lazy-loading the LCP image**, often because a plugin or a framework adds `loading="lazy"` to every
  image. Check the LCP element in the Performance panel or with the web-vitals library.
- **Preloading many files "to be safe".** Each preload is a forced download that competes with the
  files that really matter.

## Recap

- Resource load delay is the time between the HTML arriving and the LCP image starting to download.
- An image in the HTML is found at once; one in CSS waits for the stylesheet.
- `fetchpriority="high"` on the LCP image lets it beat other files; use it on one or two images only.
- `<link rel="preload" as="image">` announces an image that only CSS or JavaScript mentions.
- Never lazy-load the LCP image or anything else on the first screen.

**You now know how to make the LCP image start early.** Next, lesson 7.1 makes the image itself
smaller with the right format and compression.
