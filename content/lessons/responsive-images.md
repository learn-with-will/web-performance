---
slug: responsive-images
title: "Responsive images"
topic: images
kind: task
summary: "Send each screen an image of the right size with srcset and sizes, change the crop with picture, and lazy-load images below the fold."
goal: "Write srcset and sizes so each screen downloads one right-sized image, and lazy-load only images below the fold."
requires: [image-formats]
aliases: [responsive-images-srcset-sizes, the-picture-element-art-direction, native-lazy-loading]
api: ["srcset", "sizes", "loading=lazy"]
tags: [images, srcset, sizes, lazy-loading]
related: [image-formats, lcp-resource-priority, layout-shifts]
---
## Why you need it

> **Key idea:** a phone does not need the **desktop-sized** photo.

The café's hero photo is 1200 pixels wide, sized for a laptop. On a phone 375 CSS pixels wide, most
of those pixels are thrown away after they have been downloaded. Sending one image to every screen
means phones, often on the slowest networks, download the most wasted bytes.

**Responsive images** let you offer several sizes of the same image and let the browser pick one.

> **CSS pixel:** the unit of CSS sizes. A phone screen may have 2 or 3 real (device) pixels per CSS
> pixel; this ratio is the **device pixel ratio** (DPR). A sharp image needs about width × DPR pixels.

## Try it

Export the photo in three widths and list them in `srcset`, with the width of each file after a `w`:

```html
<!-- index.html -->
<img src="hero-800.png"
     srcset="hero-400.png 400w, hero-800.png 800w, hero-1200.png 1200w"
     sizes="100vw"
     width="1200" height="600" alt="Inside the café">
```

- `srcset` lists the files and their real widths in pixels (`400w` = 400 pixels wide).
- `sizes` tells the browser how wide the image will be **shown**, here the full viewport width
  (`100vw`). Without `sizes`, the browser also assumes `100vw`.
- `src` is the fallback for browsers that don't understand `srcset`.

The café test page with this markup was opened at two screen sizes:

| Screen | Slot × DPR | File downloaded |
|---|---|---|
| Phone, 375 px wide, DPR 2 | 375 × 2 = 750 | `hero-800.png` |
| Laptop, 1280 px wide, DPR 1 | 1280 × 1 = 1280 | `hero-1200.png` |

On the phone the browser needed about 750 pixels, so it took the next larger file, 800 wide. On the
laptop it needed 1280 and took the largest there was. Each screen downloaded **one** file only.

## sizes

> **Key idea:** `sizes` describes the **layout**, because the browser must choose before it has CSS.

The browser picks the file while reading the HTML, long before layout, so it cannot measure how wide
the image will be. `sizes` tells it. If the photo fills half the screen on wide screens and the full
width on phones:

```html
<!-- index.html (menu photo) -->
<img src="latte-800.jpg"
     srcset="latte-400.jpg 400w, latte-800.jpg 800w, latte-1200.jpg 1200w"
     sizes="(min-width: 700px) 50vw, 100vw"
     width="1200" height="800" alt="A latte with leaf art">
```

`sizes` is a list of conditions; the first one that matches wins, and the last value has no
condition. On the café test page, an image with these `sizes` on the 1280-pixel laptop had a slot of
640 pixels (50vw), and the browser downloaded the 800w file instead of the 1200w one.

The browser is free to choose: it may also consider zoom or a slow network. `srcset` is a menu, not
an order.

> **You might think:** `sizes` must match the CSS exactly.
>
> **Actually:** it only needs to be **close enough** for the browser to choose a sensible file. If it
> is far off, the browser picks too large or too small.

## Art direction

> **Key idea:** `<picture>` with `media` shows a **different crop** on different screens.

Sometimes a smaller version of the same photo is not enough. The wide café photo shrunk to a phone
shows a tiny counter in a big room. A tighter crop of the counter works better. That is called **art
direction**, and it uses `<source media>`:

```html
<!-- index.html (hero) -->
<picture>
  <source media="(max-width: 600px)" srcset="counter-600.jpg">
  <img src="room-1200.jpg" alt="Inside the café" width="1200" height="600">
</picture>
```

MDN's advice: use `media` only for art direction. For the same picture at different sizes, `srcset`
and `sizes` on the `<img>` are enough and leave the choice to the browser. You can combine `media`
and `type` (lesson 7.1) on `<source>` elements.

## Lazy loading

> **Key idea:** `loading="lazy"` **delays** images until they get **close** to the screen.

The café menu has a photo for every drink, far below the first screen. Most visitors never scroll
that far. With `loading="lazy"`, the browser downloads such an image only when it gets near the
viewport:

```html
<!-- index.html (menu, far down the page) -->
<img src="banana-bread.jpg" loading="lazy" width="600" height="400" alt="Banana bread">
```

- Chrome starts loading lazy images some distance before they scroll into view; web.dev reports
  1250 px on fast connections and 2500 px on slow ones, so they are usually ready in time.
- It works on `<img>` and `<iframe>`, in all current major browsers.
- Always give lazy images `width` and `height`. Without them they take no space, and the browser
  cannot tell when they are near the screen.
- It does not apply to CSS background images.

And the rule from lesson 6.2: **never** lazy-load the LCP image or anything else on the first screen.

## Common mistakes

- **One huge image for every screen.** Phones pay for pixels they never show. Offer several widths.
- **`srcset` without `sizes` on an image that is not full width.** The browser assumes `100vw` and
  downloads a file that is too large.
- **Using `media` for plain resizing.** It forces a file on the browser; `srcset` and `sizes` let it
  choose.
- **Lazy-loading images on the first screen.** They start late and can delay LCP.

## Recap

- `srcset` lists image files with their widths; `sizes` says how wide the image is shown.
- The browser needs about slot width × device pixel ratio pixels and picks one file.
- On the café test page, a 375-pixel phone at DPR 2 got the 800w file, a laptop the 1200w one.
- `<picture>` with `<source media>` is for art direction: different crops for different screens.
- `loading="lazy"` with `width` and `height` saves data for images below the fold.

**You can now send the right image to every screen.** Next, chapter 8 deals with the other heavy file
of the first screen: the web font.
