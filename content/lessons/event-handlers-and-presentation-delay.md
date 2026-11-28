---
slug: event-handlers-and-presentation-delay
title: "Event handlers and presentation delay"
topic: interactions
kind: troubleshoot
summary: "Make the café's Add to order button react fast: show the visible change first, defer the rest, avoid layout thrashing, keep the DOM small."
goal: "Speed up a slow click by doing the visible update first, deferring other work, and avoiding forced layouts."
requires: [input-delay]
aliases: [optimizing-event-handlers, minimizing-presentation-delay, avoiding-layout-thrashing]
api: ["requestAnimationFrame", "offsetWidth", "content-visibility"]
tags: [inp, event-handlers, layout-thrashing, dom-size]
related: [input-delay, yielding, interaction-to-next-paint]
---
## What you see

A customer taps "Add to order". The basket counter doesn't change for almost half a second. In the
Performance panel, the interaction shows a short input delay, but a long **processing duration** (the
click handler) followed by a long **presentation delay** (style, layout and paint of the next frame).

The handler looks innocent:

```javascript
// order.js (before)
addButton.addEventListener('click', () => {
  order.add(drink);                   // update the data
  basketCount.textContent = order.count;
  saveOrderToStorage(order);          // write to localStorage
  sendAnalytics('add_to_order');      // build and send an event
  recalculateRecommendations(order);  // "you might also like"
  resizeMenuItems();                  // adjust each item's width
});
```

## Why it happens

**Everything runs before the next frame.** The browser can only paint after the click task finishes
(lesson 10.1). The visible change, the new basket count, is set in the second line, but the visitor
sees it only after saving, analytics, recommendations and the menu resize have all finished.

**The layout is forced again and again.** `resizeMenuItems` looks like this:

```javascript
// menu.js (before)
function resizeMenuItems() {
  for (const item of menuItems) {
    item.style.width = (menu.offsetWidth / 2) + 'px';   // read, then write, every time
  }
}
```

Reading `offsetWidth` asks for a layout value. After the previous loop step changed a style, the
browser must recalculate layout right now to answer correctly. web.dev calls this a **forced
synchronous layout**, and doing it in a loop **layout thrashing**. On the café test page, with 300
menu items, this loop took about **60–72 ms**; reading the width once before the loop and then only
writing took about **1.2–1.8 ms**.

**A large DOM makes every frame costly.** The more elements a page has, the more work style, layout
and paint are after any change. A menu that renders every item, every variant and every hidden detail
pays for all of them on every tap. This is a large part of presentation delay.

## How to fix it

**1. Do the visible update first, then yield.** web.dev's pattern: update what the visitor sees,
then move the rest of the work to after the next frame:

```javascript
// order.js (after)
addButton.addEventListener('click', () => {
  order.add(drink);
  basketCount.textContent = order.count;     // the visible change

  requestAnimationFrame(() => {              // just before the next frame...
    setTimeout(() => {                       // ...queue a task that runs after it
      saveOrderToStorage(order);
      sendAnalytics('add_to_order');
      recalculateRecommendations(order);
    }, 0);
  });
});
```

`requestAnimationFrame` runs its callback just before the next frame is painted; the `setTimeout`
inside it queues a task that runs **after** that frame. web.dev admits the combination is a bit
unusual, but it works in all browsers. The frame with the new basket count is painted right after the
short click task, so the interaction ends there. With `scheduler.yield()` (lesson 10.3) you can write
`await yieldToMain()` after the visible change instead.

**2. Read layout once, then write.** Batch all reads before all writes:

```javascript
// menu.js (after)
function resizeMenuItems() {
  const width = menu.offsetWidth / 2;        // one read
  for (const item of menuItems) {
    item.style.width = width + 'px';         // writes only
  }
}
```

Properties such as `offsetWidth`, `offsetHeight`, `getBoundingClientRect()` and `scrollTop` all need
an up-to-date layout. The DevTools Performance panel flags forced layouts in its **Forced reflow**
insight. Better still, ask whether the resize is needed at all; often CSS can do it without
JavaScript.

**3. Keep the DOM small.** Render what is visible and add the rest when needed: show the menu's
details when a drink is opened, not hidden in every item. For long pages, CSS `content-visibility:
auto` lets the browser skip rendering work for sections far off-screen. web.dev suggests counting the
elements in the console with `querySelectorAll('*').length`.

**Check the fix** in the Performance panel: record, tap, and compare the interaction's processing
duration and presentation delay before and after. The basket count should now appear in the first
frame after the tap.

> **You might think:** the fastest handler does nothing but call `preventDefault()`.
>
> **Actually:** the goal is not an empty handler but a **fast first frame**: show the result first,
> and do the invisible work after.

## Recap

- A frame can only be painted after the click task ends, so every line in the handler delays it.
- Do the visible update first, then defer the rest with `requestAnimationFrame` plus `setTimeout`, or
  `yieldToMain()`.
- Reading a layout value after a style change forces layout; in a loop it thrashes.
- On the café test page, the thrashing loop took about 60–72 ms; batched reads and writes about 1.5 ms.
- A small DOM keeps style, layout and paint cheap for every interaction.

**The "Add to order" button now responds in one frame.** Next, chapter 12 makes the JavaScript the
page loads smaller.
