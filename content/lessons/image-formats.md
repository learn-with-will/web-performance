---
slug: image-formats
title: "Image formats and compression"
topic: images
kind: concept
summary: "JPEG, PNG, WebP, AVIF and SVG: what each is for, lossy versus lossless compression, and how to pick the format for each image."
goal: "Choose the right format for each kind of image and explain lossy and lossless compression."
requires: [lcp-resource-priority]
aliases: [modern-image-formats, image-decoding-and-compression]
api: ["<picture>", "decoding"]
tags: [images, avif, webp, compression]
related: [responsive-images, lcp-phases, compression]
---
## Why you need it

> **Key idea:** the same photo can be **ten times** larger or smaller depending on its format.

After lesson 6.2 the café's hero photo starts downloading early. Its download still took about 800 ms
in the test, because the file is a **1.6 MB PNG**. A photo saved as PNG is one of the most common
mistakes on the web, and the fix is free: save it in a format made for photos.

That is the third part of LCP from lesson 6.1, the **resource load duration**. Fewer bytes arrive
sooner, on every network.

## Lossy and lossless

> **Key idea:** **lossless** keeps every pixel; **lossy** throws away detail you can't see.

Every image format compresses the pixels. There are two ways to do it:

- **Lossless** compression keeps the image exactly as it was. Decompressed, every pixel is identical.
  Good for screenshots, logos and drawings with sharp edges and flat colours.
- **Lossy** compression throws away detail the eye barely notices, such as tiny colour changes in a
  photo of a café interior. Files get much smaller. A **quality** setting decides how much is thrown
  away; too low and you see blocks and smudges.

Photos almost always belong in a lossy format. Lossless is for images where exact pixels matter.

## The formats

> **Key idea:** one format per **kind** of image.

| Format | Compression | Best for |
|---|---|---|
| JPEG | Lossy | Photos, when you need the widest support |
| PNG | Lossless | Screenshots, images with transparency |
| WebP | Lossy or lossless | Photos and graphics, smaller than JPEG and PNG |
| AVIF | Lossy or lossless | Photos, usually the smallest |
| SVG | Vector (drawing instructions) | Logos, icons, diagrams |
| GIF | Lossless, 256 colours | Rarely; use video or WebP for animation |

A few notes from MDN's image format guide:

- **AVIF**: MDN states that lossy AVIF images are around **50 % smaller** than JPEG images. All
  current major browsers support it: Chrome since 85, Firefox since 93, Safari since 16.1, Edge since
  121. It does not support progressive rendering (showing a blurry version first).
- **WebP** is supported by all current major browsers, and is typically smaller than JPEG and PNG for
  the same visual quality.
- **SVG** is not pixels at all but a description of shapes, so it stays sharp at any size and is often
  tiny. The café logo should be an SVG. It is text, so HTTP compression (lesson 14.1) shrinks it
  further.

These percentages are averages. The result depends on the image. When the café's test image, a
computer-generated pattern rather than a photo, was encoded in the browser at quality 0.8, the JPEG
came out at 144 KB and the WebP at 176 KB. Always compare the real files at the quality you will use.

## Offering several formats

> **Key idea:** `<picture>` lets each browser pick the **best format it supports**.

To serve AVIF to browsers that support it and keep a fallback, use `<picture>` with `<source type>`:

```html
<!-- index.html -->
<picture>
  <source type="image/avif" srcset="hero.avif">
  <source type="image/webp" srcset="hero.webp">
  <img src="hero.jpg" alt="Inside the café" width="1200" height="600">
</picture>
```

The browser reads the `<source>` elements in order and uses the first one whose `type` it supports;
the others are not downloaded. The `<img>` is required and must come last: it is what is actually
displayed, it carries `alt`, `width`, `height` and `fetchpriority`, and it is the fallback for a
browser that supports none of the sources.

Many sites skip this markup by using an **image CDN**: a service that converts and resizes images on
the fly and sends each browser a suitable format automatically. web.dev notes that image CDNs
generally reduce image size.

## Compression settings

> **Key idea:** pick the **lowest quality** that still looks right, by looking.

Most tools, such as Squoosh, Sharp or an image CDN, let you set a quality from 0 to 100. There is no
universal best number: a busy photo hides artefacts better than a smooth sky. Compare the result with
the original at the size it will be shown, and stop lowering the quality just before you can see the
difference.

Two other easy wins:

- **Strip metadata.** Cameras store location, camera model and more in the file. Most tools remove it
  on export.
- **Don't send more pixels than shown.** A 4000-pixel-wide photo shown 400 pixels wide wastes most of
  its bytes. Lesson 7.2 sends the right size to each screen.

## Decoding

> **Key idea:** a compressed image must be **decoded** before it can be drawn.

After download the browser decompresses the image into pixels, which takes processor time,
especially for large images on slow phones. The `decoding` attribute lets you give a hint:

- `decoding="async"`: the next paint does not wait for this image to be decoded,
- `decoding="sync"`: decode it together with the rest of the content,
- `decoding="auto"` (the default): let the browser decide.

For most images the default is fine. Decoding cost is one more reason not to send more pixels than
needed.

> **You might think:** WebP and AVIF are new and risky.
>
> **Actually:** every current major browser supports both, and `<picture>` keeps a JPEG fallback for
> anything older.

## Common mistakes

- **Photos saved as PNG.** Lossless compression of a photo produces huge files. Use AVIF, WebP or
  JPEG.
- **Logos and icons as photos.** A JPEG logo is blurry and large; use SVG.
- **Trusting average savings.** Compare the actual files; some images compress differently.
- **Putting attributes on `<source>` that belong on `<img>`.** `alt`, `fetchpriority` and `loading`
  go on the `<img>`.

## Recap

- Lossless keeps every pixel; lossy removes invisible detail and is right for photos.
- AVIF and WebP are usually smaller than JPEG; MDN puts lossy AVIF at around half the size of JPEG.
- SVG is best for logos and icons; PNG for screenshots and transparency.
- `<picture>` with `<source type>` serves the best supported format, with `<img>` as the fallback.
- Choose the quality by eye, strip metadata, and don't send more pixels than shown.

**You can now pick a format.** Next, lesson 7.2 sends each screen an image of the right size.
