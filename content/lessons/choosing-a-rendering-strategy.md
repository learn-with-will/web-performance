---
slug: choosing-a-rendering-strategy
title: "Choosing a rendering strategy"
topic: rendering-architectures
kind: concept
summary: "A decision guide for picking static, server or client rendering per kind of page, using the café site as the example."
goal: "Choose a rendering strategy for each kind of page by asking how often it changes, who it is for, and how interactive it is."
requires: [hydration]
tags: [rendering, architecture, decision]
related: [csr-ssr-ssg, hydration, caching-strategy]
---
## Why you need it

> **Key idea:** a site is not **one** kind of page, so it rarely needs **one** strategy.

The café's site has a home page, a menu, a blog with recipes, a page for booking a table, a customer
account with order history, and an admin page for staff. Lessons 17.1 and 17.2 described static, server
and client rendering and the cost of hydration. Choosing one of them for the whole site would make some
pages slower than they need to be. Most modern frameworks let you choose **per route**.

## Three questions

> **Key idea:** ask how often it **changes**, **who** it's for, and how **interactive** it is.

For each kind of page, three questions decide most of the choice:

```tree
Does the page's content change per request or per visitor?
  No: the same for everyone
    [SSG] Static rendering | build once, serve from a CDN @green
  Yes, but the same for everyone at a given moment
    [SSR+cache] Server rendering with a short cache | or regenerate on change @blue
  Yes, it is personal
    Mostly content
      [SSR] Server rendering | private, not cached by a CDN @blue
    An app behind a login
      [CSR] Client rendering | app-like, used after sign-in @amber
```

And across all of them: **how much of the page needs JavaScript to be interactive?** The less, the
less there is to hydrate (lesson 17.2).

## The café, page by page

> **Key idea:** content pages are **static or server-rendered**; app-like pages can be **client-rendered**.

| Page | Choice | Why |
|---|---|---|
| Home, recipe blog | Static | Same for everyone, edited rarely; fastest from a CDN |
| Menu with prices | Static, rebuilt on change, or SSR with a short cache | Changes a few times a day, shared by everyone |
| Book a table | SSR, with availability loaded on the client | Page arrives fast; live data is fetched when needed |
| Account, order history | SSR, marked `private` | Personal, but content should still be in the HTML |
| Staff admin | CSR | App-like, behind a login, used on good devices |

In every case, the interactive parts are as small as possible: the order button and the basket on the
menu page are hydrated, the menu text is not.

## Things that change the answer

> **Key idea:** **SEO**, **devices** and **data speed** all push the choice one way or another.

- **Search and sharing.** Pages that must be found and previewed by search engines and social sites
  should have their content in the HTML: static or server-rendered.
- **Visitors' devices.** If many visitors use cheap phones, every kilobyte of JavaScript costs more
  (lesson 10.2); prefer approaches that ship less.
- **Data speed.** If rendering a page needs a slow database query, SSR without caching makes TTFB slow;
  static rendering or caching the rendered HTML avoids that.
- **Team and tools.** A framework that supports per-route choices and partial hydration makes good
  choices cheaper; a framework that can only do one thing forces compromises.

web.dev's conclusion in its rendering article is to favour server-side or static rendering over full
rehydration, and to **measure** your own bottlenecks.

> **You might think:** there is one best architecture, and you just need to find it.
>
> **Actually:** the best choice is **per page**, and it is the one whose measured LCP and INP are good
> for your visitors, on their devices.

## Common mistakes

- **One strategy for everything.** Client-rendering the blog or statically building the account page
  both cost visitors.
- **Choosing by framework fashion.** Measure LCP, INP and TTFB for your real pages before and after.
- **Forgetting the JavaScript budget.** Any strategy can become slow if the page ships too much script.

## Recap

- Choose per page: how often it changes, who it's for, how interactive it is.
- Shared, rarely changing content: static rendering, served from a CDN.
- Shared but changing content: rebuild on change, or SSR with a short cache.
- Personal content: SSR marked `private`; app-like pages behind a login can be client-rendered.
- Keep the interactive part small, and measure the result.

**You now have a way to choose an architecture.** Next, chapter 18 measures how the choice works out for
real visitors.
