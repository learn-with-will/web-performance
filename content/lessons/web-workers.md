---
slug: web-workers
title: "Web workers"
topic: main-thread
kind: task
summary: "Move heavy work that doesn't touch the page to a web worker, talk to it with postMessage, and know what a worker cannot do."
goal: "Move a heavy calculation into a web worker, exchange data with postMessage, and decide when a worker is worth it."
requires: [yielding]
aliases: [offloading-to-web-workers]
api: ["Worker", "postMessage"]
tags: [web-workers, main-thread, threads]
related: [yielding, event-loop-and-long-tasks, javascript-cost]
---
## Why you need it

> **Key idea:** some work doesn't need the page at all, so it doesn't need the **main thread**.

The café is adding a loyalty feature: when a customer opens "My rewards", the page goes through a
year of past orders, totals the points, and works out which free drinks they have earned. On a cheap
phone that calculation takes hundreds of milliseconds. Yielding (lesson 10.3) would split it up, but
the calculation never touches the page: it only reads data and produces a number.

Work like that can run on a different thread entirely, in a **web worker**, and the main thread stays
free for taps and painting the whole time.

> **Web worker:** a script that runs on its own background thread, next to the page. MDN notes that the
> browser creates a real operating-system thread for it.

## Try it

A worker is a separate file. It listens for messages, does the work, and sends a message back:

```javascript
// rewards-worker.js
onmessage = (event) => {
  const orders = event.data;
  let points = 0;
  for (const order of orders) points += Math.floor(order.total);
  postMessage({ points, freeDrinks: Math.floor(points / 100) });
};
```

The page starts the worker, sends it the data, and handles the answer:

```javascript
// rewards.js
const worker = new Worker('rewards-worker.js');

worker.onmessage = (event) => {
  const { points, freeDrinks } = event.data;
  document.querySelector('#rewards').textContent = `${points} points, ${freeDrinks} free drinks`;
};

worker.postMessage(pastOrders);
```

- `new Worker(url)` starts the worker script on its own thread.
- `postMessage(data)` sends data across; the other side receives it in `onmessage` as `event.data`.
- The page, not the worker, updates the DOM with the result.

On the café test page, a worker summed a very long loop while the page ran a timer every 10 ms. The
timer kept firing more than a thousand times during the calculation, and the worker's result matched
the same loop run on the main thread. While the worker was busy, the main thread was not.

## What a worker can't do

> **Key idea:** a worker has **no DOM**; it works with **data** only.

MDN: you can't directly manipulate the DOM from inside a worker, and `window` is not available.
A worker can use many other APIs, such as `fetch`, IndexedDB and WebSockets. So the rule is:

- **Good for workers:** calculations on data, parsing a large JSON file, filtering and sorting big
  lists, image processing on raw pixels, encryption or compression.
- **Not possible in workers:** reading or changing elements, measuring layout, handling clicks.

## Messages are copied

> **Key idea:** data sent to a worker is **copied**, which costs time for big data.

MDN: the data is copied rather than shared. The browser uses the **structured clone** algorithm,
which copies objects, arrays, dates, maps and more, but not everything:

- **functions** and **DOM nodes** cannot be sent; they throw a `DataCloneError`,
- class instances arrive as plain objects, without their methods.

Copying a huge array takes time on both threads. For large binary data such as image pixels, you can
**transfer** an `ArrayBuffer` instead of copying it: `worker.postMessage(buffer, [buffer])`. MDN
describes this as a large performance improvement for big data sets; the sender can no longer use the
buffer afterwards.

## Modules and cleanup

> **Key idea:** use **module** workers, and **terminate** them when you're done.

A worker can be a JavaScript module, so it can use `import`:

```javascript
// rewards.js
const worker = new Worker('rewards-worker.js', { type: 'module' });
```

When the page no longer needs it, `worker.terminate()` stops it immediately. A worker that keeps
running holds memory and a thread for nothing.

## When it is worth it

> **Key idea:** workers are for **heavy, page-free** work; for the rest, **yield**.

A worker has costs: starting a thread, copying data in and out, and extra code. For small tasks
these costs can outweigh the gain. Use a worker when the work is both:

- **heavy**: tens or hundreds of milliseconds, especially on slow phones, and
- **independent of the page**: it needs data in and data out, not elements.

For work that touches the DOM, like rendering a long menu, the answer is yielding (lesson 10.3) or
less work (chapter 11).

> **You might think:** moving JavaScript to a worker makes it run faster.
>
> **Actually:** it runs on another thread, not necessarily faster. The win is that the **main thread**
> stays free, so the page keeps reacting.

## Common mistakes

- **Trying to update the page from the worker.** There is no DOM there; send the result back and
  update it in the page.
- **Sending functions or elements in `postMessage`.** They can't be cloned; send plain data.
- **Using a worker for tiny jobs.** The overhead can cost more than it saves.
- **Never terminating workers.** Stop them when the feature is closed.

## Recap

- A web worker runs a script on its own thread, so heavy work doesn't block the main thread.
- The page and the worker talk with `postMessage` and `onmessage`; data is copied.
- Workers have no DOM; use them for calculations on data.
- Transfer large `ArrayBuffer`s instead of copying them; use `{ type: 'module' }` and `terminate()`.
- Use a worker for heavy, page-free work; yield for work that touches the page.

**You now know every way to keep the main thread free.** Next, chapter 11 uses them to make the café's
"Add to order" button respond fast.
