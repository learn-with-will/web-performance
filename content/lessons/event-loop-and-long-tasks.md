---
slug: event-loop-and-long-tasks
title: "The event loop and long tasks"
topic: main-thread
kind: concept
summary: "One main thread, one task at a time: how the event loop runs tasks, why a task over 50 ms is long, and how to find long tasks."
goal: "Explain how the event loop runs tasks on the main thread, why long tasks block input, and find them in DevTools."
requires: [dynamic-content-and-animations]
aliases: [the-single-threaded-event-loop, identifying-long-tasks]
api: ["longtask", "long-animation-frame"]
tags: [main-thread, event-loop, long-tasks]
related: [yielding, input-delay, javascript-cost]
---
## Why you need it

> **Key idea:** while JavaScript runs, the page **cannot** react to anything else.

A customer taps "Add to order" on the café page while it is still loading. Nothing happens for half a
second. The button is not broken; the browser simply was busy running another script, and the tap had
to wait its turn.

To fix slow interactions (chapter 11), you first need to know how the browser schedules work. It all
happens on one thread.

## The main thread

> **Key idea:** one thread runs your JavaScript **and** does style, layout and paint.

A **thread** is a sequence of work that a processor runs one step at a time. The browser has several,
but one of them, the **main thread**, does almost everything a page needs:

- running the page's JavaScript, including every event handler,
- calculating styles and layout (lesson 3.1),
- painting, and handling input events.

Some work happens elsewhere: downloading, decoding images, compositing, and, as V8 explains, much of
the parsing and compiling of JavaScript. But your code itself runs on the main thread, and while it
runs, nothing else on that thread can.

## The event loop

> **Key idea:** the main thread takes **one task at a time** from a queue, and finishes it.

Work arrives as **tasks**: "run this script", "handle this click", "run this timer callback". They
wait in a queue. The **event loop** is the simple rule the main thread follows:

```flow
@steps
queue: Task queue | click, timer, script... @neutral
task: Run one task | until it finishes @primary
micro: Microtasks | e.g. resolved promises @blue
render: Render | style, layout, paint, if needed @green
queue -> task
= Take the oldest task from the queue.
task -> micro
= Run it to the end. Nothing can interrupt it. Then run all microtasks it created.
micro -> render
= When it is time for a new frame, update the screen. Then go back to the queue for the next task.
```

Two rules matter most:

- **Run to completion.** MDN: each job is processed completely before any other job is processed. A
  click that arrives while a task runs waits until that task is done.
- **Rendering happens between tasks.** The screen cannot update in the middle of a task. A task that
  runs for 500 ms freezes the page, visually and for input, for 500 ms.

**Microtasks** are small follow-up jobs, such as the code after an `await` on a resolved promise. MDN
notes that the microtask queue is emptied before the next task is taken, so a long chain of
microtasks blocks just like one long task.

## Long tasks

> **Key idea:** a task over **50 ms** is a **long task**.

web.dev defines any task that takes longer than 50 milliseconds as a **long task**. The part beyond
50 ms is its **blocking time**: a 200 ms task blocks for 150 ms. That is exactly what Total Blocking
Time (lesson 4.1) adds up during the load.

Why 50 ms? It comes from the RAIL model (lesson 1.2): a visible response within 100 ms feels instant.
If no task is longer than 50 ms, a tap waits at most 50 ms for the current task, leaving the other
50 ms to handle it and draw the result.

Common sources of long tasks on a page like the café's:

- a large script being evaluated during the load (lesson 10.2),
- a click handler that does everything at once (chapter 11),
- third-party scripts such as analytics, chat widgets and ads,
- big DOM updates and layouts, such as rendering a long list.

## Finding long tasks

> **Key idea:** look for the **red corners** in the Performance panel.

Open DevTools, choose the **Performance** panel, click **Record**, load or use the page, and stop. The
**Main** track shows every task as a grey bar. web.dev: long tasks are marked with a **red triangle**
in the corner, and the part over 50 ms is striped. Click a task to see which functions ran inside it.

From JavaScript, a `PerformanceObserver` can report them:

```javascript
// console (DevTools)
new PerformanceObserver((list) => {
  for (const task of list.getEntries()) {
    console.log('long task', Math.round(task.duration), 'ms at', Math.round(task.startTime));
  }
}).observe({ type: 'longtask', buffered: true });
```

The `longtask` entry type is supported in Chromium-based browsers only, and it tells you little about
*which* script caused a task. Chrome 123 added the **Long Animation Frames** API (`long-animation-frame`
entries), which reports frames whose rendering was delayed by more than 50 ms, with the scripts that ran
in them. It is the better tool for finding the cause of slow interactions, and the web-vitals library
uses it for INP attribution (lesson 18.1).

> **You might think:** splitting work across several functions makes it faster for the page.
>
> **Actually:** calling more functions **in the same task** changes nothing. Only giving the main
> thread back between pieces, **yielding**, lets other work in (lesson 10.3).

## Common mistakes

- **Looking only at total script time.** Ten 20 ms tasks are harmless; one 200 ms task blocks input.
  Look at the longest tasks.
- **Profiling only on a fast laptop.** Use CPU throttling in the Performance panel; a task that takes
  40 ms on your machine can take several times longer on a cheap phone.
- **Forgetting third-party scripts.** They run on the same main thread as your own code.

## Recap

- The main thread runs JavaScript, style, layout, paint and input handling, one task at a time.
- A task runs to completion; input and rendering wait until it is done.
- Microtasks run after each task, before the next one.
- A task over 50 ms is a long task; the excess is its blocking time.
- Find long tasks in the Performance panel (red corners) or with `longtask` and Long Animation Frames.

**You now know why a busy page can't react.** Next, lesson 10.2 looks at the biggest source of main
thread work: JavaScript itself.
