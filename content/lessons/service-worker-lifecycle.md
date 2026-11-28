---
slug: service-worker-lifecycle
title: "The service worker lifecycle"
topic: service-workers
kind: concept
summary: "What a service worker is, and how it is registered, installed, activated and updated, including why a new version waits."
goal: "Register a service worker, explain each stage of its lifecycle, and predict when a new version takes over."
requires: [prefetch-and-speculation-rules]
aliases: [service-worker-architecture]
api: ["navigator.serviceWorker.register()", "install / activate", "skipWaiting()"]
tags: [service-workers, lifecycle, offline]
related: [cache-api-and-caching-strategies, caching-strategy, web-workers]
---
## Why you need it

> **Key idea:** a service worker is a script that sits **between the page and the network**.

The HTTP cache (chapter 13) is controlled by headers, and the browser decides the rest. Sometimes you
want more control: show the café's menu even when the customer's phone has no signal on the train,
answer from a local copy first and update it later, or keep an offline page ready.

A **service worker** gives you that control. It is a script that the browser runs separately from the
page, and that can intercept every request the page makes and decide how to answer it.

> **Service worker:** a script registered by a page that runs in the background, separately from the
> page, and can handle that site's network requests. Like a web worker (lesson 10.4), it has no DOM.

## Registering

> **Key idea:** the page **registers** the worker; its **scope** is the part of the site it controls.

```javascript
// main.js
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js');
}
```

- MDN: service workers need a **secure context**, meaning HTTPS; `localhost` counts as secure for
  development.
- The **scope**, the URLs it controls, defaults to the folder the worker file is in. `/sw.js` controls
  the whole site; `/js/sw.js` would only control `/js/...`. That's why service workers usually live at
  the root.

## The lifecycle

> **Key idea:** **install**, then **activate**, then handle **fetches**.

```sequence
@steps
actor page: Page @primary
actor sw: Service worker @blue
page -> sw: register('/sw.js')
= The browser downloads sw.js and starts it.
note sw: install @amber
= The install event runs once per version. A good place to store files in a cache.
note sw: activate @green
= The activate event runs when the worker takes over. A good place to delete old caches.
page -> sw: fetch events for every request
= From now on, the pages it controls send their requests through the worker.
```

On the café test page, the new worker's state went `installing` → `installed` → `activating` →
`activated`, recorded with the `statechange` event.

One surprise: the page that registered the worker was **not** controlled by it
(`navigator.serviceWorker.controller` was `null`). Only after a reload did requests go through the
worker. A page keeps the worker it started with, or none, for its whole life. A worker can take control
of open pages at once with `clients.claim()` in its activate event, but web.dev's author notes that this
is rarely needed.

## Updates and waiting

> **Key idea:** a new version **waits** until no page uses the old one.

On every navigation to a page in its scope, the browser checks whether `sw.js` has changed. If it has,
the new version installs, but then **waits**. On the café test page, after changing the worker to
version 2 and reloading:

```text
active:   activated (version 1)
waiting:  installed (version 2)
caches:   cafe-v1, cafe-v2
```

web.dev explains why: two versions must never control pages at the same time, because the new one may
expect different caches or files. So the new version waits until every tab using the old one has been
closed or navigated away. A simple reload is not enough, because during the reload the old worker is
still in control.

`self.skipWaiting()` in the install event makes a new version activate immediately. web.dev warns that
pages loaded under the old worker may then be served by the new one, which can break them if the two
versions don't agree. Many sites instead show a "New version available, reload" message.

> **You might think:** deploying a new `sw.js` updates every visitor at once.
>
> **Actually:** the new version **waits** while any tab uses the old one. Plan for both versions
> running for a while.

## What it costs

> **Key idea:** a service worker has to **start** before it can answer.

A service worker that isn't running must be started before it can handle a request, which adds time,
and TTFB includes that start-up (lesson 2.1). For navigations, **navigation preload** lets the browser
start fetching the page from the network in parallel with starting the worker. MDN shows how to enable
it in the activate event:

```javascript
// sw.js
self.addEventListener('activate', (event) => {
  event.waitUntil(self.registration.navigationPreload?.enable());
});
```

The fetch handler then finds the early response in `event.preloadResponse`. A worker with a `fetch`
handler that just passes requests to the network adds this cost and gains nothing, so only add one if
it does something useful.

## Common mistakes

- **Putting `sw.js` in a subfolder.** Its scope then covers only that folder.
- **Expecting the first page to be controlled.** Only the next navigation is, unless you use
  `clients.claim()`.
- **Calling `skipWaiting()` without thinking about open pages.** Old pages may break under the new
  worker.
- **A `fetch` handler that does nothing useful.** It adds start-up delay to every request.

## Recap

- A service worker sits between the site's pages and the network and can answer their requests.
- It needs HTTPS (or `localhost`), and its scope defaults to the folder of its script.
- Lifecycle: register, install (once per version), activate, then fetch events.
- A new version installs and then waits until no page uses the old one; `skipWaiting()` skips that.
- Start-up adds time; navigation preload reduces it for page navigations.

**You now know how a service worker lives and updates.** Next, lesson 16.2 uses it to cache and serve
the café's files.
