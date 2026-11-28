---
slug: project-first-audit
title: "Project: a first audit"
topic: measurement
kind: build
summary: "Run the café page on your own computer, measure it with the Network panel, observers and Lighthouse, and write down its three biggest problems."
goal: "Build the café page locally, measure its LCP, CLS and blocking files, and list its three biggest problems with evidence."
requires: [field-data, script-loading]
tags: [project, audit, lighthouse, measurement]
related: [lab-data-and-lighthouse, lcp-resource-priority, layout-shifts]
---
## What you'll build

A copy of the Corner Café home page that runs on your own computer. A tiny Node server waits a little
before sending each file, so the page loads like it would on a slow network. Then you audit it like a
professional: measure first, then name the problems with numbers as evidence.

At the end you will have a short **audit note** listing the page's three biggest problems. Track 2
fixes them one by one, and lesson 12.3 measures the same page again.

You need Node.js 22 or later, Chrome, and any large photo (save it as `hero.png`, or change the name in
`styles.css`).

## Steps

**Step 1. Create the files.** Make a folder `cafe` with these four files and your `hero.png`:

```javascript
// cafe/server.mjs
import { createServer } from 'node:http';
import { readFile } from 'node:fs/promises';
import { extname, join } from 'node:path';

const DELAY = { '.html': 300, '.css': 600, '.js': 400, '.png': 800, '.jpg': 800 };
const TYPE = {
  '.html': 'text/html', '.css': 'text/css', '.js': 'text/javascript',
  '.png': 'image/png', '.jpg': 'image/jpeg',
};

createServer(async (req, res) => {
  const path = new URL(req.url, 'http://localhost').pathname;
  const file = join(import.meta.dirname, path === '/' ? 'index.html' : path);
  try {
    const body = await readFile(file);
    await new Promise((done) => setTimeout(done, DELAY[extname(file)] ?? 200));
    res.writeHead(200, { 'Content-Type': TYPE[extname(file)] ?? 'text/plain' });
    res.end(body);
  } catch {
    res.writeHead(404).end('Not found');
  }
}).listen(4221, () => console.log('Café running on http://localhost:4221'));
```

```html
<!-- cafe/index.html -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Corner Café</title>
  <link rel="stylesheet" href="styles.css">
  <script src="hours.js"></script>
</head>
<body>
  <header class="hero">
    <h1>Corner Café</h1>
  </header>
  <div id="hours"></div>
  <section class="menu">
    <h2>Menu</h2>
    <p>Espresso, latte, croissant, banana bread.</p>
  </section>
</body>
</html>
```

```css
/* cafe/styles.css */
body { margin: 0; font-family: system-ui, sans-serif; }
.hero {
  height: 60vh;
  display: grid;
  place-items: end start;
  padding: 24px;
  color: #fff;
  background: url(hero.png) center / cover;
}
.hero h1 { margin: 0; text-shadow: 0 1px 4px #000; }
.menu { padding: 24px; }
.banner { margin: 0; padding: 24px; background: #fde68a; }
```

```javascript
// cafe/hours.js
window.addEventListener('load', () => {
  setTimeout(() => {
    const banner = document.createElement('p');
    banner.className = 'banner';
    banner.textContent = 'Open today 7:00–18:00';
    document.getElementById('hours').append(banner);
  }, 1000);
});
```

The server sends each file after a fixed delay (300 ms for HTML, 600 ms for CSS, 800 ms for images),
which makes the order of downloads easy to see. `hours.js` adds the opening-hours banner a second
after the page has loaded, as a script fetching real data might.

**Step 2. Start the server.** In the `cafe` folder run:

```bash
# terminal
node server.mjs
```

Open `http://localhost:4221` in Chrome.

**Step 3. Record the waterfall.** Open DevTools, the **Network** panel, tick **Disable cache** and
reload. Add the **Render-blocking** column (right-click a column header). Note which request starts
last, and what its **Initiator** is (lesson 2.2).

**Step 4. Measure LCP, CLS and blocking files.** Reload the page, wait until the banner has appeared,
then paste this into the console:

```javascript
// console (DevTools)
new PerformanceObserver((list) => {
  const lcp = list.getEntries().at(-1);
  console.log('LCP', Math.round(lcp.startTime), lcp.element);
}).observe({ type: 'largest-contentful-paint', buffered: true });

new PerformanceObserver((list) => {
  for (const s of list.getEntries()) console.log('shift', s.value.toFixed(4), s.sources);
}).observe({ type: 'layout-shift', buffered: true });

for (const r of performance.getEntriesByType('resource')) {
  const name = r.name.split('/').pop();
  console.log(name, Math.round(r.startTime), Math.round(r.responseEnd), r.renderBlockingStatus);
}
```

**Step 5. Run Lighthouse.** In the **Lighthouse** panel choose Navigation, Mobile and Performance,
and click **Analyze page load** (lesson 5.1). Look at the insights about the LCP request, render
blocking and layout shifts, and compare them with your own numbers.

**Step 6. Write the audit note.** For each problem, write one line: what is wrong, the number that
proves it, and which metric it hurts. Rank the three by how much they hurt the visitor.

## Check your work

When this page was tested on the local server, the console showed (shortened):

```text
styles.css 310 930 blocking
hours.js 310 722 blocking
hero.png 931 1757 non-blocking
LCP 1824 <header class="hero">
shift 0.0198
```

Your numbers will differ a little, but the pattern should be the same:

- `hero.png` starts only after `styles.css` has finished, and its Initiator is `styles.css`.
- The LCP element is the `<header>`, the element with the background image, and LCP comes just after
  the image finishes.
- Two files block the first paint: the stylesheet and the plain script in the `<head>`.
- One layout shift happens about a second after the load, when the banner pushes the menu down.

Is your LCP element the heading instead? Then your photo may be small or still loading. Use a large
photo, and wait a few seconds before running the script.

## Solution

A good audit note for the café page:

1. **The LCP image is discovered late** (hurts LCP). The photo is a CSS background, so it starts
   downloading only after `styles.css` arrives, about 600 ms after the HTML; LCP is about 1.8 s even
   on a local machine. Fix: lesson 6.2.
2. **A late banner shifts the menu** (hurts CLS). `hours.js` inserts the banner above the menu with no
   reserved space; one shift of about 0.02 per visit, right where people tap. Fix: chapter 9.
3. **Two files block the first paint** (hurts FCP and LCP). The plain `<script>` in the `<head>` stops
   the parser and waits for the CSS, and the full stylesheet blocks rendering. Fix: `defer` (lesson
   3.3) and critical CSS (lesson 3.2).

Problem 1 comes first: it is the largest delay, and it hits the main content. Problem 2 is small in
score but causes wrong taps. Problem 3 delays the first paint for every visitor.

## Recap

- An audit starts with measurement: the waterfall, LCP, CLS and the blocking files.
- Each problem in an audit note needs a number as evidence and the metric it hurts.
- The café page's LCP image is discovered late, a late banner shifts the menu, and two files block
  the first paint.
- Compare Lighthouse's insights with your own measurements; each tool confirms the other.
- Keep the note: Track 2 fixes each problem and measures again in lesson 12.3.

**You have finished Track 1.** Next, Track 2 starts fixing the café page, beginning with the four
phases of LCP in lesson 6.1.
