---
slug: yielding
title: "Yielding"
topic: main-thread
kind: task
summary: "Break long tasks into small ones by yielding to the main thread with setTimeout or scheduler.yield(), and see how each changes task order."
goal: "Break a long task into short ones with a yieldToMain helper, and explain how setTimeout and scheduler.yield() order the work."
requires: [javascript-cost]
aliases: [yielding-to-the-main-thread, scheduling-with-scheduler-yield]
api: ["scheduler.yield()", "setTimeout"]
tags: [main-thread, long-tasks, scheduler, yield]
related: [event-loop-and-long-tasks, event-handlers-and-presentation-delay, web-workers]
---
## Why you need it

> **Key idea:** you can't make a task **interruptible**, but you can make it **shorter**.

When the café page starts, one function does everything: it builds the menu, restores the saved order,
sets up analytics and starts the chat widget. Together that is one task of about 300 ms on a phone. A
customer who taps during those 300 ms waits for all of it.

None of these jobs needs to happen in one piece. If the function gives the main thread back between
them, the browser can handle the tap, or paint, in the gaps. That is called **yielding**.

> **Yielding:** ending the current task on purpose and continuing the remaining work in a new task, so
> the browser can run other work in between.

## Try it

Here is the start-up function before and after:

```javascript
// main.js (before: one long task)
function startUp() {
  buildMenu();
  restoreOrder();
  setUpAnalytics();
  startChatWidget();
}
```

```javascript
// main.js (after: one task per job)
async function startUp() {
  const jobs = [buildMenu, restoreOrder, setUpAnalytics, startChatWidget];
  for (const job of jobs) {
    job();
    await yieldToMain();
  }
}
```

`await yieldToMain()` pauses the function and continues it in a **new task**. Each job now runs in its
own task, and between them the browser can handle a tap or paint a frame. The helper comes from web.dev:

```javascript
// yield.js
function yieldToMain() {
  if (globalThis.scheduler?.yield) {
    return scheduler.yield();
  }
  return new Promise((resolve) => setTimeout(resolve, 0));
}
```

It uses `scheduler.yield()` where the browser has it and falls back to `setTimeout` elsewhere. The
next two sections show why the difference matters.

## setTimeout: back of the queue

> **Key idea:** after a `setTimeout` yield, your work **waits behind** everything already queued.

`setTimeout(resolve, 0)` puts the rest of your function in a new task at the **end** of the task queue.
Anything that was queued before it runs first. To see it, the café test page queued another task,
started a function, yielded with `setTimeout` and recorded the order:

```javascript
// console (DevTools)
const order = [];
setTimeout(() => order.push('other task'), 0);
order.push('part 1');
await new Promise((resolve) => setTimeout(resolve, 0));
order.push('part 2');
```

```text
part 1, other task, part 2
```

The other task got in between. That is the point of yielding, but it has a downside: on a busy page,
your start-up work keeps getting pushed back by third-party scripts that queued their own tasks. web.dev
also notes that after five nested `setTimeout` calls, browsers add a minimum delay of about 5 ms.

## scheduler.yield(): front of the line

> **Key idea:** `scheduler.yield()` lets input and rendering in, then **continues your work first**.

`scheduler.yield()` also ends the task and continues in a new one, but the continuation gets
**priority** over other tasks that are waiting. Chrome's article: it prioritises the continuation of a
task over starting new tasks. The same test with `await scheduler.yield()` instead:

```text
part 1, part 2, other task
```

The browser still gets the chance to handle input and render between the two parts, but your function
finishes before the other queued tasks start. In the café's start-up function, the menu and the saved
order are ready sooner, and third-party tasks run after.

Support: `scheduler.yield()` is available in Chrome and Edge since version 129, and web.dev's support
data lists Firefox 142. MDN marks it as limited availability, not Baseline, and Safari does not
support it.
That is why `yieldToMain` checks for it first. Both orders above were measured in Chrome.

## How often to yield

> **Key idea:** yield often enough that **no piece** goes over 50 ms, not after every line.

Yielding has a small cost. If you process a list of 1000 menu items, yielding after each one wastes
time. web.dev's suggestion is to yield based on time:

```javascript
// menu.js
async function renderItems(items) {
  let lastYield = performance.now();
  for (const item of items) {
    renderItem(item);
    if (performance.now() - lastYield > 50) {
      await yieldToMain();
      lastYield = performance.now();
    }
  }
}
```

This keeps every task under about 50 ms, so a tap never waits long, while yielding only when needed.
Note that `forEach` does not wait for `await` inside its callback; use a `for...of` loop.

> **You might think:** wrapping work in `async` functions or promises already yields.
>
> **Actually:** code after `await` on a resolved promise runs as a **microtask**, in the same turn,
> before rendering or input. Only a new **task** (via `setTimeout` or `scheduler.yield()`) gives the
> main thread back.

## Common mistakes

- **Yielding with `await Promise.resolve()`.** That is a microtask; it does not let input in.
- **Using `forEach` with `await`.** The loop doesn't wait; use `for...of`.
- **Yielding after every tiny step.** Yield by time, about every 50 ms.
- **Calling `scheduler.yield()` without a check.** Safari doesn't have it; use a fallback like
  `yieldToMain`.

## Recap

- Yielding ends the current task and continues in a new one, letting input and rendering in.
- `setTimeout` puts the rest of your work at the back of the task queue.
- `scheduler.yield()` continues your work before other queued tasks; measured in Chrome, the order was
  part 1, part 2, other task.
- Use a `yieldToMain` helper with a `setTimeout` fallback, and yield about every 50 ms.
- Awaiting a resolved promise is a microtask and does not yield.

**You can now break up long tasks.** Next, lesson 10.4 moves heavy work off the main thread entirely.
