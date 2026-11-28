---
slug: cache-api-and-caching-strategies
title: "The Cache API and caching strategies"
topic: service-workers
kind: task
summary: "Store files with the Cache API, answer requests with cache-first, network-first or stale-while-revalidate, and clean up old caches by version."
goal: "Precache the café's key files in a service worker, pick a caching strategy per kind of request, and remove old caches."
requires: [service-worker-lifecycle]
aliases: [the-cache-api, runtime-caching-strategies, cache-versioning-and-cleanup]
api: ["caches.open()", "cache.addAll()", "event.respondWith()"]
tags: [service-workers, cache-api, offline, strategies]
related: [service-worker-lifecycle, caching-strategy, revalidation]
---
## Why you need it

> **Key idea:** a service worker decides **where each answer comes from**: cache or network.

Lesson 16.1 set up the lifecycle. Now the café's service worker should do something useful: show the
home page and the menu instantly on a return visit, keep working without a signal, and still pick up
new menus when they change. That takes two things: a place to store responses, the **Cache API**, and a
rule per kind of request, a **caching strategy**.

## The Cache API

> **Key idea:** the Cache API is **your own** store of responses, separate from the HTTP cache.

The Cache API lets a service worker (or a page) store request/response pairs in named caches:

- `caches.open(name)` opens or creates a cache,
- `cache.addAll(urls)` fetches a list of URLs and stores them,
- `cache.put(request, response)` stores one response,
- `cache.match(request)` finds a stored response,
- `caches.keys()` and `caches.delete(name)` list and delete whole caches.

The Workbox documentation stresses that this cache is entirely separate from the HTTP cache: MDN notes
it doesn't honour HTTP caching headers. Entries stay until you delete them, although the browser may
clear an origin's storage when space runs low.

## Try it

The café test page used this service worker:

```javascript
// sw.js
const VERSION = 'v1';
const CACHE = 'cafe-' + VERSION;

self.addEventListener('install', (event) => {
  event.waitUntil(caches.open(CACHE).then((cache) => cache.addAll(['/sw-page.html', '/styles.8b1e0d.css'])));
});

self.addEventListener('activate', (event) => {
  event.waitUntil(caches.keys().then((keys) =>
    Promise.all(keys.filter((k) => k.startsWith('cafe-') && k !== CACHE).map((k) => caches.delete(k)))));
});

self.addEventListener('fetch', (event) => {
  event.respondWith(caches.match(event.request).then((hit) => hit || fetch(event.request)));
});
```

- **install** stores the key files: this is called **precaching**. `event.waitUntil` keeps the worker
  in the installing state until the promise settles; if it fails, the install fails and the old version
  stays.
- **activate** deletes caches from older versions (lesson 16.1 showed `cafe-v1` and `cafe-v2` side by
  side while version 2 waited).
- **fetch** answers from the cache if it can, and from the network otherwise.

After a reload, both the page and the stylesheet were answered by the worker from its cache: the
browser reported a transfer size of 0 for each, and the test server's log showed no request for them,
only the browser checking `/sw.js` for updates.

## Caching strategies

> **Key idea:** choose a strategy by **how fresh** the answer must be.

The Workbox documentation describes five standard strategies:

| Strategy | How it answers | Good for |
|---|---|---|
| Cache only | Only from the cache | Files precached at install |
| Network only | Only from the network | Things that must be live, such as placing an order |
| Cache first | Cache, else network (then store it) | Fingerprinted static files |
| Network first | Network, else cache when offline | HTML and data that should be current |
| Stale-while-revalidate | Cache now, update the cache in the background | Content that may be slightly old |

For the café:

- `/app.3f9a2c.js`, fonts, the logo: **cache first**. They never change under the same URL.
- The HTML pages: **network first**, so customers see the current menu, with the cached page as a
  fallback when the train enters a tunnel.
- The "today's specials" JSON: **stale-while-revalidate**, so it shows instantly and is fresh next time.
- Placing an order: **network only**. An order must reach the café.

A **network first** handler looks like this:

```javascript
// sw.js (network first for pages)
async function networkFirst(request) {
  const cache = await caches.open(CACHE);
  try {
    const response = await fetch(request);
    cache.put(request, response.clone());   // a response body can be read once, so store a copy
    return response;
  } catch {
    return (await cache.match(request)) ?? Response.error();
  }
}
```

Libraries such as **Workbox** provide these strategies ready-made, with expiry and size limits.

> **You might think:** cache first everywhere makes the site fastest.
>
> **Actually:** cache first on HTML serves the **old** page until the worker updates. Use it only for
> URLs whose content never changes.

## Common mistakes

- **Cache first for HTML.** Visitors keep seeing an old menu.
- **Never deleting old caches.** Storage fills with old versions; delete them in `activate`.
- **Caching responses that failed.** Check `response.ok` before storing, or an error page gets cached.
- **Forgetting `response.clone()`.** A response body can be read only once; store a copy and return the
  original.

## Recap

- The Cache API stores request/response pairs in named caches, separate from the HTTP cache.
- Precache key files in `install`; delete old versions' caches in `activate`.
- `event.respondWith()` in the fetch handler decides where each answer comes from.
- Cache first for fingerprinted files, network first for HTML, stale-while-revalidate for semi-fresh
  data, network only for actions.
- On the café test page, the worker served the page and CSS from its cache with no server request.

**The café now loads from its own cache and works offline.** Next, chapter 17 looks at where the HTML
itself is built.
