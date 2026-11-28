---
slug: network-waterfall
title: "The network waterfall"
topic: navigation
kind: task
summary: "Record a page load in the DevTools Network panel, read its columns and timing phases, and spot chains of requests."
goal: "Record the café page in the Network panel, read each request's timing, and find the request chains that delay it."
requires: [navigation]
aliases: [secondary-resources-waterfall, reading-the-waterfall, network-panel-columns, recording-network-traces, spotting-loading-bottlenecks]
api: ["Network panel", "PerformanceResourceTiming"]
tags: [devtools, network, waterfall, requests]
related: [navigation, render-blocking-css, lcp-resource-priority]
---
## Why you need it

> **Key idea:** the HTML is only the **first** of many requests.

Lesson 2.1 followed the request for the HTML. But the café page also needs a stylesheet, a photo,
a font and a few scripts. The browser finds them while reading the HTML (and the CSS), and each one
is a request of its own, with its own waiting time.

The **Network panel** in the browser's DevTools records every request of a page load and draws them
as bars on a timeline. Because the bars start one after another and flow down the screen, this view
is called a **waterfall**. Reading it is the first skill of performance work: it shows what was
downloaded, when, and what was waiting for what.

## Try it

Chrome's DevTools are used here; Firefox and Safari have a similar Network panel.

1. Open the café page, then open DevTools (F12, or right-click the page and choose **Inspect**).
2. Open the **Network** tab.
3. Tick **Disable cache**, so you see what a first-time visitor downloads.
4. In the throttling menu next to it, choose a slow network such as **Slow 4G** or **3G**. On a fast
   connection everything looks instant and you learn nothing.
5. Reload the page. Each row is one request; the right-hand column is the waterfall.

The café page with its photo as a CSS background (the "before" version from lesson 6.2) gives this
picture, using the times recorded by the browser:

```text
                0 ms      500       1000      1500
index.html      |======|
styles.css             |============|
hero.png                            |================|
```

Three requests, one after the other: the HTML, then the stylesheet it names, then the photo the
stylesheet names. That staircase shape is the most important thing to learn to spot.

You can read the same times from JavaScript, which is how these numbers were collected:

```javascript
// console (DevTools)
for (const r of performance.getEntriesByType('resource')) {
  console.log(r.name.split('/').pop(), Math.round(r.startTime), Math.round(r.responseEnd));
}
```

```text
styles.css 332 941
hero.png 942 1763
```

## Columns

> **Key idea:** each column answers **one** question about a request.

By default the Network panel shows these columns:

| Column | What it tells you |
|---|---|
| Name | The file that was requested |
| Status | The HTTP result, such as `200` (OK) or `304` (not modified, use your copy) |
| Type | What kind of file it is: document, stylesheet, script, image, font... |
| Initiator | **What caused** the request: the HTML parser, a script, a stylesheet, a redirect |
| Size | The bytes delivered over the network, headers included |
| Time | How long the whole request took |
| Waterfall | When the request started and ended, as a bar |

Right-click any column header to add more. Two are especially useful: **Priority**, how important
the browser thinks the request is (lesson 6.2), and **Render-blocking**, whether the request holds
back the first paint (lesson 3.2).

## Timing phases

> **Key idea:** a request's bar is made of **phases**, the same steps as lesson 2.1.

Click a request and open its **Timing** tab to see its bar broken into phases. The names, as Chrome
shows them:

| Phase | What happens |
|---|---|
| Queueing | The browser holds the request back, for example because more important requests go first |
| Stalled | The request waits before it can be sent, for any of the reasons in Queueing |
| DNS Lookup | Finding the server's IP address |
| Initial connection | Opening the TCP connection, including setting up TLS for https |
| Request sent | Sending the request itself |
| Waiting (TTFB) | Waiting for the first byte of the response |
| Content Download | Receiving the rest of the response |

DNS Lookup and Initial connection appear only on the first request to a server. Later requests to the
same server reuse the connection, so their bars start with Waiting. In the bar, the lighter part is
waiting and the darker part is downloading bytes.

## Reading the shape

> **Key idea:** look at the **shape** before you look at the numbers.

A few patterns tell you most of what you need:

- **A staircase** means a **chain**: each request could only start after the previous one finished,
  because it was discovered inside it. The Initiator column confirms it: `hero.png` shows
  `styles.css` as its initiator. Chains are the main thing to remove, because their waits add up.
- **A long bar** is a slow request. If most of it is *Waiting (TTFB)*, the server is slow to answer.
  If most of it is *Content Download*, the file is large (chapter 7 and chapter 14).
- **A gap** where no request runs means the network was idle while the browser was busy with
  something else, usually running JavaScript (chapter 10).
- **Many requests to other servers** each pay for their own DNS, connection and TLS, which is why
  every extra third-party origin has a cost.

The two vertical lines across the waterfall mark page events: blue for **DOMContentLoaded** (the
HTML has been fully read) and red for **load** (every file of the page has arrived).

## Common mistakes

- **Testing without throttling and with the cache on.** The waterfall looks perfect and hides the
  chains that hurt real visitors.
- **Looking only at the total time.** The order matters more: one late request at the start of a
  chain delays everything after it.
- **Ignoring the Initiator column.** It is the quickest way to see why a request started late.

## Recap

- The Network panel records every request of a page load as a waterfall.
- Tick Disable cache and choose a slow network to see a first visit on a phone.
- Initiator shows what caused a request; Size, Time and Priority describe it.
- Each bar splits into phases: Queueing, DNS Lookup, Initial connection, Waiting (TTFB), Content
  Download.
- A staircase of requests is a chain, and chains are the first thing to break.

**You can now read a waterfall.** Next, chapter 3 explains what the browser does with the HTML and
CSS once they arrive.
