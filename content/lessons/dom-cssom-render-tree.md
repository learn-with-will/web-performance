---
slug: dom-cssom-render-tree
title: "DOM, CSSOM and the render tree"
topic: rendering-path
kind: concept
summary: "How the browser turns HTML and CSS into pixels: DOM, CSSOM, style, layout, paint and compositing."
goal: "Describe each step from HTML and CSS to pixels, and explain why CSS holds back the first paint."
requires: [network-waterfall]
aliases: [dom-construction, render-tree-layout-paint, critical-path-metrics]
tags: [rendering, dom, cssom, layout, paint]
related: [render-blocking-css, script-loading, core-web-vitals]
---
## Why you need it

> **Key idea:** downloaded bytes are not pixels; the browser still has **work** to do.

In the waterfall from lesson 2.2, `styles.css` finished downloading at about 940 ms. Yet the
café page did not appear the moment the HTML arrived at about 330 ms. Between "the bytes are here"
and "the visitor sees something" the browser runs a series of steps, and some of them have to wait
for others.

That series of steps is called the **critical rendering path**. Knowing it tells you *why* certain
files hold back the first paint, which is what the rest of this chapter fixes.

> **Critical rendering path:** the steps the browser takes to turn HTML, CSS and JavaScript into
> pixels on the screen.

## The DOM

> **Key idea:** the DOM is built **bit by bit**, while the HTML is still arriving.

The browser reads the HTML from top to bottom and turns every tag into an object in a tree, the
**DOM** (Document Object Model). The `<html>` element is the root; `<head>` and `<body>` are its
children; the café's `<header>` and `<section class="menu">` hang under `<body>`.

```html
<!-- index.html -->
<body>
  <header class="hero">
    <h1>Corner Café</h1>
  </header>
  <section class="menu">
    <h2>Menu</h2>
    <p>Espresso, latte, croissant, banana bread.</p>
  </section>
</body>
```

MDN describes DOM construction as **incremental**: the browser does not wait for the whole file.
It adds nodes as the HTML streams in, and as soon as it meets a `<link rel="stylesheet">` or an
`<img>`, it can start downloading that file.

## The CSSOM

> **Key idea:** the CSSOM is built **all at once**, because a later rule can change an earlier one.

CSS goes through the same process and becomes a second tree, the **CSSOM** (CSS Object Model): every
rule with its selector and its properties.

There is one big difference. The browser cannot use *part* of a stylesheet. A rule at the end of
`styles.css` may override a rule at the start, so a half-read stylesheet could give the wrong colours
and sizes. MDN states it plainly: the DOM is built incrementally, the CSSOM is not.

That is why CSS is **render-blocking**: the browser blocks rendering until it has received and
processed all the CSS the page needs. Drawing the page early with half the styles would show the
visitor something wrong, and then change it.

## From trees to pixels

> **Key idea:** **style**, **layout**, **paint**, **composite**: each step needs the one before.

Once both trees are ready, the browser turns them into pixels. Step through the stages:

```flow
@steps
dom: DOM | from the HTML
cssom: CSSOM | from the CSS
style: Style | which rules apply to which node @primary
layout: Layout | size and position of every box @blue
paint: Paint | boxes become pixels @green
composite: Composite | layers stacked on screen @amber
dom -> style
= The DOM says what is on the page.
cssom -> style
= The CSSOM says how it should look. Style combines the two into the render tree.
style -> layout
= Layout works out where each visible box goes and how big it is.
layout -> paint
= Paint fills in the pixels: text, colours, borders, images.
paint -> composite
= Composite puts layers that were painted separately together, in the right order.
```

- **Style** matches every DOM node with the CSS rules that apply to it. The result is the **render
  tree**: only what will be shown. A `<head>`, or anything with `display: none`, is left out.
- **Layout** computes the exact size and position of every box, based on the viewport (the visible
  area of the screen). On a phone and a laptop the same page gets a different layout.
- **Paint** turns each box into actual pixels.
- **Composite** is needed when parts of the page are painted on separate layers, for example an
  element that is being animated; it stacks them in the right order.

These steps do not run only once. When JavaScript changes the page, or the window changes size, the
browser runs some of them again. Chapter 9 and chapter 11 come back to that, because doing layout too
often is a common cause of slow pages.

## The first paint

> **Key idea:** the first paint waits for the **DOM so far** and **all** render-blocking CSS.

The moment the browser first draws any text or image is measured by **First Contentful Paint
(FCP)**, one of the supporting metrics in chapter 4. On the café page, FCP cannot happen before
`styles.css` has arrived, however early the HTML came.

So the critical rendering path gives you three ways to make the first paint earlier:

1. **Fewer render-blocking files**: every stylesheet in the `<head>` must arrive first.
2. **Smaller render-blocking files**: less CSS to download and process.
3. **Fewer round trips** before they arrive: no chains of one CSS file importing another.

Lesson 3.2 applies these to CSS, and lesson 3.3 shows how scripts fit into the same path.

> **You might think:** the browser waits for the whole page before showing anything.
>
> **Actually:** it can paint as soon as it has **some** DOM and **all** the render-blocking CSS.
> Images and most scripts can arrive later.

## Common mistakes

- **Thinking a small HTML file means a fast first paint.** The first paint also waits for every
  render-blocking stylesheet.
- **Assuming the steps run once.** Changes made later by JavaScript can trigger style, layout and
  paint again.
- **Confusing the DOM with the HTML file.** The DOM is the live tree the browser builds, and scripts
  can change it after the HTML has been read.

## Recap

- The critical rendering path turns HTML, CSS and JavaScript into pixels.
- The DOM is built incrementally; the CSSOM is built only from complete CSS.
- CSS is render-blocking, so the first paint waits for every stylesheet the page needs.
- After the trees come style (the render tree), layout, paint and composite.
- First Contentful Paint marks the first time text or an image is drawn.

**You now know how bytes become pixels.** Next, lesson 3.2 finds the stylesheets that hold the café
page back, and moves them out of the way.
