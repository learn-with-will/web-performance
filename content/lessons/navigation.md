---
slug: navigation
title: "Navigation"
topic: navigation
kind: concept
summary: "Every step between tapping a link and the first byte of the page: redirects, DNS, the connection, TLS and the request."
goal: "Name each step of a navigation, explain why each one costs time, and read those steps from the Navigation Timing API."
requires: [web-performance]
aliases: [anatomy-of-a-navigation, dns-resolution, tcp-and-tls-handshakes, ttfb-and-first-byte]
api: ["PerformanceNavigationTiming"]
tags: [navigation, network, ttfb, latency]
related: [network-waterfall, core-web-vitals, cdns]
---
## Why you need it

> **Key idea:** before the browser can draw **anything**, it has to wait for the first bytes of HTML.

Someone taps a link to the Corner Café website. For a moment the screen stays blank, or still shows
the old page. Nothing is wrong yet: the browser simply has no HTML to work with. It is busy finding
the café's server, opening a connection to it and asking for the page.

That waiting time is the start of *every* page load, and nothing you do to images, fonts or
JavaScript can make it shorter. To make it shorter, you first need to know what happens in it.

> **Navigation:** loading a new page into a tab, for example by typing a URL, tapping a link or
> reloading. It is different from fetching an image *inside* a page that is already open.

## Round trips

> **Key idea:** most of the wait is **distance**, not the size of the page.

Many steps of a navigation are a short conversation: the browser sends a small message, and has to
wait for the answer before it can go on. One message there and one answer back is called a
**round trip**. Its length depends mostly on how far away the other computer is and how good the
connection is, not on how much data is sent.

A round trip between a phone and a server on the other side of the world can easily take far longer
than one to a server in the same city. And a navigation needs several of them, one after the other.
If one round trip takes 100 ms, four of them add up to 400 ms before the café's server has even
started building the page.

> **You might think:** a small HTML file arrives quickly, so its first byte comes quickly too.
>
> **Actually:** the first byte waits for **every** step below. A 2 KB page on a faraway server can
> start later than a 200 KB page on a nearby one.

## The steps of a navigation

> **Key idea:** each step must **finish** before the next one can start.

Here is what happens the first time someone opens the café's site. Step through it:

```sequence
@steps
actor browser: Browser @primary
actor dns: DNS resolver
actor server: Café server @green
note browser: Checks its caches @neutral
= First the browser looks for a usable copy it already has. If it finds one, the network steps are skipped.
browser -> dns: Where is cornercafe.example?
= DNS lookup: the browser asks for the server's address (an IP address).
dns --> browser: 203.0.113.10
= The answer comes back. One round trip, unless the address was remembered from earlier.
browser -> server: Let's connect (TCP)
= The browser opens a connection to that address.
server --> browser: Connected
= Opening a TCP connection takes one round trip before the browser can send data.
browser -> server: Let's encrypt (TLS)
= For https, both sides agree on encryption keys. With TLS 1.3 this takes one more round trip.
browser -> server: GET / (the request)
= Only now does the browser ask for the page itself.
note server: Builds the page | server time @amber
= The server works out the HTML: reading data, filling templates, and so on.
server --> browser: First bytes of HTML
= The first byte arrives. The browser can start reading the HTML and finding the other files it needs.
```

Each step has its own job:

| Step | What happens | Typical cost |
|---|---|---|
| Redirect | The URL answers "go to this other URL instead", for example from `http://` to `https://`. | A whole extra request |
| DNS lookup | The site's name is turned into an IP address, the number computers use to find each other. | About one round trip, often skipped because the answer is cached |
| TCP connection | The browser and server open a reliable connection. | One round trip |
| TLS | Both sides check who they are talking to and agree on encryption keys. | One round trip with TLS 1.3, two with TLS 1.2 |
| Request and server time | The browser sends the request, the server builds the response. | One round trip plus the server's work |

> **DNS (Domain Name System):** the system that turns a name such as `cornercafe.example` into an IP
> address. The **DNS resolver** is the server that answers that question, usually run by your
> internet provider.

A **redirect** is the most expensive step, because the browser has to start over with the new URL.
Each step after it may happen a second time.

## Time to First Byte

> **Key idea:** TTFB adds up **all** the waiting before the first byte of the page.

**Time to First Byte (TTFB)** measures the time from the start of the navigation until the first
byte of the response arrives. web.dev lists what it includes:

- redirect time,
- service worker startup time, if the site has a service worker (lesson 16.1),
- the DNS lookup,
- the connection and TLS,
- the request, until the first byte of the response arrives.

web.dev's rough guide is a TTFB of **0.8 seconds or less**; above 1.8 seconds is poor. TTFB is not
one of the Core Web Vitals, but every one of them comes after it, so a slow TTFB makes a fast page
impossible. Lesson 6.1 shows how TTFB is the first of the four parts of Largest Contentful Paint.

## Seeing the steps in your browser

> **Key idea:** the browser **records** the time of every step, and you can read it.

Open the café page, open the browser's DevTools console and run:

```javascript
// console (DevTools)
const [nav] = performance.getEntriesByType('navigation');

console.table({
  redirect: nav.redirectEnd - nav.redirectStart,
  dns: nav.domainLookupEnd - nav.domainLookupStart,
  connect: nav.connectEnd - nav.connectStart,       // includes TLS
  waiting: nav.responseStart - nav.requestStart,    // request + server time
  ttfb: nav.responseStart,
});
```

The first line asks the browser for the navigation entry of the current page. Every property
is a time in milliseconds, counted from the start of the navigation (its `startTime` is `0`).
Subtracting a start from an end gives the length of one step, and `responseStart` on its own is the
TTFB.

On the café page served from a local test server, this showed (rounded to whole milliseconds):

```text
redirect   0
dns        0
connect    0
waiting  326
ttfb     329
```

DNS and connection are `0` because `localhost` needs no lookup and the connection is on the same
computer; there is no TLS on plain `http://` either. All the waiting is server time, because the
test server was set to wait 300 ms before answering. On a real site served over the internet, the
`dns` and `connect` lines are where distance shows up.

Lesson 2.2 shows the same steps as coloured bars in the Network panel, for every file of the page.

## Making the wait shorter

> **Key idea:** remove round trips, or make each one **shorter**.

You will meet each of these again later in the course:

- **Avoid redirects.** Link straight to the final `https://` URL. HSTS (a response header) tells
  browsers to go straight to `https://` next time, and the HSTS preload list does that even for the
  first visit.
- **Reuse connections.** Later requests to the same server use the connection that is already open,
  so they skip DNS, TCP and TLS. This is one reason to keep files on few origins.
- **Move closer.** A CDN answers from a server near the visitor, so every round trip is shorter
  (lesson 14.3).
- **Cache.** A copy the browser already has needs no network at all (chapter 13).
- **Faster protocols.** TLS 1.3 needs fewer round trips than TLS 1.2, and HTTP/3 combines the
  connection and the encryption setup into one handshake (lesson 14.2).

## Common mistakes

- **Blaming the server for every slow TTFB.** Check the `dns` and `connect` steps first. If they are
  large, the problem is distance or redirects, and a faster server will not help.
- **Measuring only on your own computer.** On `localhost` or on a fast office connection the
  network steps almost disappear. Real visitors are further away and on slower networks.
- **Linking to `http://` or to an old address.** Every redirect adds a full request before the page
  can start.

## Recap

- The browser cannot show anything until the first bytes of HTML arrive.
- A navigation is a chain of steps: redirects, DNS, TCP, TLS, the request and server time.
- Most steps are round trips, so distance matters more than the size of the page.
- TTFB adds all of them up; web.dev's rough guide is 0.8 seconds or less.
- The Navigation Timing API (`getEntriesByType('navigation')`) shows the time of each step.

**You now know what happens before the first byte.** Next, lesson 2.2 shows every file of the page
in the Network panel waterfall.
