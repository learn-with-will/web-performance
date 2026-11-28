---
slug: javascript-cost
title: "The cost of JavaScript"
topic: main-thread
kind: concept
summary: "What a browser does with every script it loads: download, parse, compile and execute, and why the same bytes of JavaScript cost more than an image."
goal: "Explain where the cost of JavaScript comes from and why it is higher on slow phones, and name ways to pay less."
requires: [event-loop-and-long-tasks]
aliases: [the-javascript-cost-model]
tags: [javascript, main-thread, parse, execution]
related: [event-loop-and-long-tasks, code-splitting, bundle-size]
---
## Why you need it

> **Key idea:** a script is not done when it has **downloaded**; the work has just started.

The café site uses a JavaScript framework, a carousel library, an analytics script and a chat widget.
Together they are a few hundred kilobytes, about the size of the hero photo after lesson 7.1. It is
tempting to think of them the same way: bytes to download. They are not. After the download, an image
is decoded once and drawn. A script has to be turned into something the processor can run, and then it
**runs**, on the main thread, while nothing else can.

## Four costs

> **Key idea:** **download**, **parse**, **compile**, **execute**.

Every script goes through four steps:

| Step | What happens | Where |
|---|---|---|
| Download | The bytes travel over the network | Network |
| Parse | The text is read and turned into a structure the engine understands | Partly off the main thread |
| Compile | That structure is turned into code the engine can run | Partly off the main thread |
| Execute | The code runs: defines functions, builds the page, attaches handlers | Main thread |

The V8 team (the JavaScript engine in Chrome) wrote in 2019 that the dominant costs of scripts are now
**download** and **execution**. Parsing and compiling used to be a large part, but V8 learned to do
much of it on background threads while the script is still downloading. Execution cannot move: your
code has to run on the main thread.

> **Parse and compile:** turning JavaScript source text into something the engine can run. Modern
> engines do much of this in the background, but not all of it.

## Why JavaScript costs more than an image

> **Key idea:** an image is **drawn**; a script **runs**.

Compare 170 KB of JPEG with 170 KB of compressed JavaScript:

- The JPEG is decoded, usually off the main thread, and drawn. Its cost is mostly the download.
- The JavaScript can be several times larger once decompressed, must be parsed and compiled, and then
  every line that runs at startup takes main thread time, creating tasks that block input (lesson
  10.1).

A web.dev article on tree shaking makes the point: compression helps the download, but the browser
still has to process the full decompressed code. And JavaScript often runs again: every click handler,
every timer, every re-render.

## Slow phones pay most

> **Key idea:** the same script takes **several times longer** on a cheap phone.

Download time depends on the network; execution time depends on the **processor**. In V8's 2019
article, executing Reddit's JavaScript took about 3 to 4 times as long on a Moto G4 as on a Pixel 3,
and over 6 times as long on a low-end Alcatel 1X. Phones have improved since, but the gap between the
fastest and the cheapest devices remains.

That is why a page that feels instant on a developer laptop can have a poor INP in the field
(lesson 5.3). The JavaScript is the same; the processor is not.

## Paying less

> **Key idea:** **less** code, run **later**, in **smaller** pieces.

The rest of Track 2 covers the main ways to reduce the cost:

- **Send less.** Remove unused code and dependencies, and don't ship code for old browsers you don't
  support (lesson 12.2).
- **Load later.** Load code only when a feature is used, such as the chat widget when someone opens
  it (lesson 12.1), and load scripts with `defer` (lesson 3.3).
- **Run in smaller pieces.** Break long tasks up so input can get in between (lesson 10.3).
- **Run somewhere else.** Move heavy work that doesn't touch the page to a web worker (lesson 10.4).

V8's article also gave a rule of thumb: if a bundle exceeds about **50–100 KB**, split it, so the
parts can download, parse and cache separately. Treat it as a guide, not a hard limit.

> **You might think:** compression makes JavaScript cheap.
>
> **Actually:** compression only shrinks the **download**. Parsing, compiling and running work on the
> full code.

## Measuring it

> **Key idea:** the **Performance** panel shows how long scripts **run**.

Record a page load in the Performance panel with CPU throttling on (for example, 4× slowdown). In the
**Bottom-Up** tab, group by URL to see which scripts took the most main-thread time; long yellow
(scripting) blocks in the Main track are script execution. Lighthouse's **Diagnostics** list JavaScript
execution time per script too, and its total feeds into TBT (lesson 5.2).

## Common mistakes

- **Judging scripts only by file size.** A small script can run for a long time, and a large one can
  be mostly unused.
- **Testing without CPU throttling.** Your laptop hides execution cost that phones pay in full.
- **Adding "just one more" library.** Every dependency adds download, parse and execution, on every
  page that loads it.

## Recap

- Every script is downloaded, parsed, compiled and executed.
- Modern engines parse and compile much of it in the background; execution stays on the main thread.
- The same bytes of JavaScript cost more than an image, because the code runs.
- Execution takes several times longer on cheap phones than on fast ones.
- Send less, load later, run in smaller pieces, or move work to a worker.

**You now know what JavaScript really costs.** Next, lesson 10.3 breaks long tasks into small ones.
