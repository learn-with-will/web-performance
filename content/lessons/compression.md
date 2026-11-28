---
slug: compression
title: "Compression"
topic: delivery
kind: task
summary: "Compress text files with gzip, Brotli or Zstandard, pick levels for static and dynamic files, and skip files that are already compressed."
goal: "Turn on text compression, choose an algorithm and level for static and dynamic files, and check the result in the Network panel."
requires: [caching-strategy]
aliases: [gzip-versus-brotli, static-versus-dynamic-compression, what-not-to-compress]
api: ["Content-Encoding", "Accept-Encoding", "Vary"]
tags: [compression, brotli, gzip, zstd]
related: [bundle-size, cdns, caching-strategy]
---
## Why you need it

> **Key idea:** text compresses **very well**; sending it uncompressed wastes most of the bytes.

HTML, CSS, JavaScript, JSON and SVG are text, full of repeated words and patterns. A compression
algorithm replaces repeats with short references, and the browser restores the original. MDN says
compression can shrink some documents by up to 70 %, and for JavaScript and CSS it is often more.

Unlike minification (lesson 12.2), compression happens on the way: the server compresses, the network
carries fewer bytes, the browser decompresses. It costs no change to your code.

## How the browser and server agree

> **Key idea:** the browser **lists** what it supports; the server **says** what it used.

```text
GET /app.3f9a2c.js
Accept-Encoding: gzip, deflate, br, zstd

HTTP/1.1 200 OK
Content-Encoding: br
Vary: Accept-Encoding
```

- `Accept-Encoding` is sent by the browser: the algorithms it can decompress.
- `Content-Encoding` is sent by the server: the one it actually used, here `br` (Brotli).
- `Vary: Accept-Encoding` tells caches that the response depends on that request header, so a gzip
  copy is never given to a browser that asked for something else. MDN says the server must send it.

The three algorithms in use today are **gzip** (supported everywhere), **Brotli** (`br`, supported by
all current browsers, usually smaller) and **Zstandard** (`zstd`, newer, very fast to compress).

## Try it

To see the difference on real files, the course's own production build was compressed with Node's
built-in `zlib` module at different levels:

```javascript
// compare.mjs
import zlib from 'node:zlib';
import { readFileSync } from 'node:fs';

const file = readFileSync(process.argv[2]);
const { BROTLI_PARAM_QUALITY } = zlib.constants;
console.log('gzip 6  ', zlib.gzipSync(file, { level: 6 }).length);
console.log('brotli 4', zlib.brotliCompressSync(file, { params: { [BROTLI_PARAM_QUALITY]: 4 } }).length);
console.log('brotli 11', zlib.brotliCompressSync(file, { params: { [BROTLI_PARAM_QUALITY]: 11 } }).length);
```

For a 1,432 KB JavaScript file and a 133 KB stylesheet (sizes in KB, compression time in brackets):

| Setting | JavaScript | CSS |
|---|---|---|
| gzip, level 6 | 313 (36 ms) | 18.4 |
| Brotli, quality 4 | 308 (17 ms) | 18.4 |
| Zstandard, level 3 | 323 (8 ms) | 20.1 |
| Brotli, quality 11 | 244 (2,166 ms) | 14.7 |

Every setting removed between 77 % and 89 % of the bytes. Brotli at its highest quality was the smallest,
about 22 % smaller than gzip, but took over two seconds for one file.

## Static and dynamic

> **Key idea:** compress **once at build time** at the highest level; **per request** at a fast one.

That time cost decides the level:

- **Static files** (your bundles, CSS, fonts' CSS) are the same for every visitor. Compress them once,
  at build or deploy time, at the highest level, and serve the stored `.br` file. Two seconds once is
  nothing.
- **Dynamic responses** (HTML built per request, API JSON) must be compressed on the fly, while the
  visitor waits. Use a fast level.

web.dev's CDN article gives exactly this advice: Brotli level 11 for static resources, around level 4
for dynamic ones, and gzip 9 and 6 respectively where Brotli is not available. Most CDNs and web
servers can do both for you (lesson 14.3).

## What not to compress

> **Key idea:** images, video and fonts are **already** compressed.

JPEG, PNG, WebP, AVIF, video, audio and WOFF2 fonts use their own compression. MDN advises compressing
all files except already compressed ones like images, audio and videos. On the café's 1.6 MB hero PNG,
every algorithm saved only 1–3 %, and Brotli 11 spent almost four seconds doing it. Compressing such
files wastes server time and may even make them slightly larger.

## Checking it

In the Network panel, add the **Content-Encoding** column (right-click a column header), or click a
request and look at **Response Headers**. Turn on **Big request rows** to see both sizes in the Size
column: the transferred (compressed) size above, the full size below. Lighthouse's **document request
latency** insight also flags an HTML response sent without compression.

> **You might think:** compression replaces minification.
>
> **Actually:** they **stack**. Minified code compresses smaller still, and only minification reduces
> what the browser must parse after decompressing.

## Common mistakes

- **No compression on HTML or API responses.** Static files are often compressed by a CDN, while
  responses from the application server are not. Check each type.
- **Compressing images and fonts again.** Server time for no saving.
- **Maximum Brotli on every dynamic request.** The time to compress can cost more than it saves.
- **A missing `Vary: Accept-Encoding`.** A cache may hand a compressed response to a client that can't
  read it.

## Recap

- On real JavaScript and CSS, compression removed 77–89 % of the bytes; the browser decompresses them.
- `Accept-Encoding` lists what the browser supports; `Content-Encoding` says what the server used;
  `Vary: Accept-Encoding` keeps caches correct.
- On the course's real bundle, Brotli 11 was about 22 % smaller than gzip 6 but took 2.2 seconds.
- Pre-compress static files at the highest level; compress dynamic responses at a fast level.
- Don't compress images, video, audio or WOFF2 fonts.

**Text now travels compressed.** Next, lesson 14.2 looks at the protocol that carries it: HTTP/2 and
HTTP/3.
