---
slug: project-audit-report
title: "Project: an audit report"
topic: audits
kind: build
summary: "Finish the café site with caching and compression, measure the result, and write a complete performance audit report with evidence, fixes and verification."
goal: "Add caching and compression to the café server, prove the effect, and write an audit report that a team could act on."
requires: [audit-workflow]
aliases: [verifying-and-measuring-gains]
tags: [project, audit, caching, compression]
related: [audit-workflow, project-faster-cafe-page, caching-strategy]
---
## What you'll build

The café page from lesson 12.3 loads fast on a first visit. Two things from Track 3 are still missing:
**caching**, so returning customers download almost nothing, and **compression**, so text files travel
small. You add both to the café's server, measure the result, and then write the full **audit report**
the café's owner asked for in lesson 20.1: what was wrong, what was fixed, what is left, and how each
claim is proven.

Use the `cafe` folder from lesson 12.3.

## Steps

**Step 1. Fingerprint the static files.** Rename the files that never change under the same name, and
update `index.html` to match (lesson 13.3):

```text
styles.css  ->  styles.4c2e9a.css
hours.js    ->  hours.81f0d3.js
hero.png    ->  hero.a91c07.png
```

A build tool would compute the hash from the content; here any six hexadecimal characters will do,
as long as you change them whenever the file changes.

**Step 2. Add caching headers and compression to the server.** In `server.mjs`, import Brotli and
replace the part that sends the file:

```javascript
// cafe/server.mjs (changed part)
import { brotliCompressSync } from 'node:zlib';

const TEXT = new Set(['.html', '.css', '.js']);

// inside the request handler, after reading `body`:
const headers = { 'Content-Type': TYPE[extname(file)] ?? 'text/plain', Vary: 'Accept-Encoding' };
headers['Cache-Control'] = /\.[0-9a-f]{6}\./.test(path) ? 'max-age=31536000, immutable' : 'no-cache';
if (TEXT.has(extname(file)) && /\bbr\b/.test(req.headers['accept-encoding'] ?? '')) {
  body = brotliCompressSync(body);
  headers['Content-Encoding'] = 'br';
}
res.writeHead(200, headers);
res.end(body);
```

Change `const body` to `let body`, since it may be replaced by the compressed version. Fingerprinted
files get a one-year immutable cache; everything else, including the HTML, is revalidated. Text is
compressed with Brotli when the browser accepts it; the PNG is not (lesson 14.1).

**Step 3. Check the headers.** Restart the server and ask for each file with `curl`:

```bash
# terminal
curl -s -D - -o /dev/null -H "Accept-Encoding: br" http://localhost:4221/styles.4c2e9a.css
```

**Step 4. Check a return visit.** Open the page in Chrome, then open it again by entering the address
(not with the reload button, which revalidates everything, lesson 13.1). In the console, list each
resource's `transferSize`, as in lesson 5.4.

**Step 5. Plan field measurement and a budget.** Add the RUM snippet from lesson 18.1 and a
`budget.json` with limits for the CSS and the script (lesson 19.2). On this local copy there are no real
visitors, so this step is about having them ready for the real site.

**Step 6. Write the report.** Use the structure from lesson 20.1 for every finding: what, evidence, fix,
how to verify. Include the before and after numbers from lessons 5.4 and 12.3 and from this lesson.

## Check your work

When this was tested, `curl` showed:

```text
/                    Cache-Control: no-cache                       Content-Encoding: br
/styles.4c2e9a.css   Cache-Control: max-age=31536000, immutable    Content-Encoding: br
/hours.81f0d3.js     Cache-Control: max-age=31536000, immutable    Content-Encoding: br
/hero.a91c07.png     Cache-Control: max-age=31536000, immutable    (not compressed)
```

The HTML dropped from 1,062 to 408 bytes with Brotli. On the return visit, Chrome reported a transfer size
of **0** for the stylesheet, the script and the 1.6 MB photo, each taking 0 ms: nothing but the HTML was
downloaded.

The HTML was downloaded in full again, because this server sends no `ETag`. Adding one (lesson 13.2)
would turn that into a small 304. That is a good extra step if you want it.

## Solution

The server changes are the code above. A complete report might read:

**Corner Café: performance audit**

*Scope:* home page, phones and desktop. Lab measurements on a local copy with simulated delays; field
data to be collected with RUM after release.

1. **LCP image discovered late (fixed).** Evidence: photo download started at 931 ms, after the CSS;
   load delay 624 ms, 34 % of LCP. Fix: `<img>` in the HTML with `fetchpriority="high"`. Result: download
   starts at 342 ms. Verify in the field: LCP load delay near zero in RUM attribution.
2. **Banner shifted the menu (fixed).** Evidence: layout shift 0.0198 when the hours banner appeared.
   Fix: 72 px reserved slot. Result: no shift. Verify: CLS attribution shows no shift from `#hours`.
3. **Render-blocking CSS and script (fixed).** Evidence: two files reported as blocking. Fix: inline
   critical CSS, non-blocking stylesheet, `defer`. Result: no blocking files.
4. **No caching or compression (fixed).** Evidence: every visit downloaded every file uncompressed. Fix:
   fingerprinted files cached for a year, Brotli for text. Result: return visit downloads only the HTML;
   HTML 62 % smaller.
5. **Hero image too large (open).** Evidence: 1.6 MB PNG, the largest part of LCP. Fix: AVIF or WebP in
   several sizes with `srcset` (chapter 7). Expected: the largest remaining LCP gain.
6. **No field data yet (open).** Fix: RUM with web-vitals attribution and a budget check in CI.

*Next step:* fix 5, release, and compare RUM data at the 75th percentile on phones after two weeks.

## Recap

- Fingerprint static files, cache them for a year as immutable, and revalidate the HTML.
- Compress text with Brotli when the browser accepts it; don't compress images.
- On the café server, a return visit downloaded only the HTML; Brotli shrank it by 62 %.
- A good report gives every finding evidence, a fix, a result and a way to verify it in the field.
- Open items and the next step belong in the report too.

**You have finished the course.** You can now find out why a page is slow, fix it, prove it, and keep it
fast. The best next step is to run the workflow from lesson 20.1 on a site of your own.
