---
slug: input-delay
title: "Input delay"
topic: interactions
kind: concept
summary: "Why a tap has to wait before its handler runs, the usual causes of that wait, and how to shorten it."
goal: "Explain where input delay comes from, find what the main thread was busy with, and shorten the wait."
requires: [web-workers]
aliases: [anatomy-of-an-interaction, reducing-input-delay]
tags: [inp, input-delay, main-thread]
related: [interaction-to-next-paint, event-handlers-and-presentation-delay, yielding]
---
## Why you need it

> **Key idea:** a tap can be slow **before** any of your code runs.

Lesson 4.4 split every interaction into three parts: **input delay**, **processing duration** and
**presentation delay**. When the café's "Add to order" button feels slow, the natural reflex is to
look at its click handler. But sometimes the handler is fast, and the tap simply waited: the main
thread was busy with something else when it arrived.

That first part, input delay, is the subject of this lesson. Lesson 11.2 covers the other two.

> **Input delay:** the time from the visitor's input until the first event handler for it starts to
> run.

## The three parts, again

> **Key idea:** **waiting**, **working**, **drawing**: fix the one that is long.

```sequence
@steps
actor user: Customer @primary
actor main: Main thread
user -> main: Taps "Add to order"
= The tap is queued as an event task.
note main: Busy with another task @amber
= Input delay: the event waits until the current task finishes.
note main: Click handler runs @blue
= Processing duration: the event handlers run.
note main: Style, layout, paint @green
= Presentation delay: the browser draws the next frame. INP ends here.
```

Because tasks run to completion (lesson 10.1), the event can only start when the main thread is free.
Input delay is therefore never caused by the click handler itself; it is caused by **whatever was
running before it**.

## Where input delay comes from

> **Key idea:** the tap waits for **long tasks** that were already running.

web.dev lists the usual causes:

- **Script evaluation during the load.** Large scripts being run while the page loads create long
  tasks. A visitor who taps early, as people often do, waits for them.
- **Timers.** Work scheduled with `setInterval` or chains of `setTimeout`, such as a carousel that
  rotates every few seconds or analytics that sends a report every 10 seconds, can be running exactly
  when the tap arrives.
- **Third-party scripts.** Chat widgets, ads and tag managers run their own tasks on the same main
  thread.
- **Overlapping interactions.** The visitor types quickly into the café's search box; the handler for
  the previous key press is still running when the next one arrives.

Input delay is unpredictable: the same tap can wait 0 ms or 300 ms depending on what else happened to
be running. That is why field data (lesson 5.3) often shows a worse INP than a lab test where you tap
once at a quiet moment.

## Finding the cause

> **Key idea:** look at the task **before** the interaction.

Record the page in the **Performance** panel, tap the button, and stop. The **Interactions** track
shows the tap with its three parts. If the input delay is long, look at the **Main** track directly
before the interaction starts: the long task there, and the script that ran in it, is the cause.

In the field, the web-vitals library's attribution build reports INP with its three parts and, using
Long Animation Frames, the scripts that ran around it (lesson 18.1). An interaction with a long input
delay and a script from a chat widget points straight at the problem.

## Shortening the wait

> **Key idea:** **no long tasks**, so no tap waits long.

The fixes are the ones from chapter 10, applied to whatever runs around the interaction:

- **Break up long tasks** with yielding (lesson 10.3), especially start-up work. With no task longer
  than 50 ms, a tap waits at most about 50 ms.
- **Run less during the load.** Load scripts with `defer` (lesson 3.3) and load features only when used
  (lesson 12.1). The chat widget can wait until someone opens the chat.
- **Review timers.** web.dev advises avoiding recurring timers that do heavy work; ask whether each
  `setInterval` is needed, and keep each run short.
- **Handle overlapping input.** For a search box, **debounce**: wait until the visitor pauses typing
  before running the search, and cancel an outdated `fetch` with an `AbortController`.
- **Move heavy work to a worker** (lesson 10.4).

```javascript
// search.js
let timer;
searchBox.addEventListener('input', () => {
  clearTimeout(timer);
  timer = setTimeout(() => runSearch(searchBox.value), 200);   // runs once the typing pauses
});
```

> **You might think:** a fast click handler guarantees a fast interaction.
>
> **Actually:** the handler can only start when the main thread is **free**. A 5 ms handler behind a
> 300 ms long task still gives a slow interaction.

## Common mistakes

- **Optimising the click handler when the delay is input delay.** Check which of the three parts is
  long first.
- **Testing only after the page has settled.** Real visitors tap while scripts are still loading.
- **Ignoring third-party scripts.** Their tasks block your visitors' taps just like your own.

## Recap

- Input delay is the time from the input until the first handler starts.
- It is caused by tasks that were already running: start-up scripts, timers, third parties, earlier
  input.
- Find it in the Performance panel by looking at the task just before the interaction.
- Fix it by breaking up long tasks, running less during the load, reviewing timers and debouncing.
- A fast handler doesn't help if the main thread is busy when the tap arrives.

**You now know why a tap waits.** Next, lesson 11.2 speeds up the handler itself and the frame after
it.
