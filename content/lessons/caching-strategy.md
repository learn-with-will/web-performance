---
slug: caching-strategy
title: "Caching strategy"
topic: http-caching
kind: task
summary: "Give fingerprinted files a one-year immutable cache and HTML a no-cache header, so returning visitors download almost nothing and still see changes at once."
goal: "Set up long-term caching for fingerprinted assets and revalidated HTML, and keep the back/forward cache working."
requires: [revalidation]
aliases: [the-immutable-cache-pattern, html-caching-rules]
api: ["immutable", "fingerprinting", "bfcache"]
tags: [caching, fingerprinting, immutable, bfcache]
related: [cache-control, revalidation, code-splitting]
---
## Why you need it

> **Key idea:** you want two opposite things: **cache for ever** and **update at once**.

The café wants returning customers to load the site instantly, which means keeping files in the cache
for as long as possible. It also wants a new menu or a fixed bug to reach everyone right away, which
means not keeping old files at all. With one URL per file, those goals fight.

The standard solution splits files into two groups and treats them very differently.

## Try it

**Step 1. Fingerprint the static files.** Most bundlers can put a hash of a file's content into its
name, so `app.js` is published as `app.3f9a2c.js`. A change to the file gives it a new name. Lesson
12.1 showed esbuild doing this for split chunks; for the main entry files it is usually a setting
such as esbuild's `--entry-names=[name].[hash]` or Vite's default production build.

> **Fingerprinting:** putting a hash of a file's content into its URL, so that a changed file always
> gets a new URL. Also called **cache busting**.

**Step 2. Cache fingerprinted files for a year.** A given URL never changes content, so it can be
kept as long as possible. MDN's recommended header:

```text
Cache-Control: max-age=31536000, immutable
```

31,536,000 seconds is one year. `immutable` says the file will never change while fresh, so the
browser doesn't even revalidate it when the visitor presses reload.

**Step 3. Always revalidate the HTML.** The HTML is the one file with a fixed URL (`/`, `/menu`), and
it is what links to the fingerprinted files. MDN recommends:

```text
Cache-Control: no-cache
```

Each visit checks the HTML with a small request (lesson 13.2). When nothing changed, it is a 304; when
a new release is out, the new HTML arrives with links to the new fingerprinted files.

**Step 4. Check it.** Visit the page, follow a link away, and come back. On the café test server,
Chrome then showed:

```text
index.html         304, about 300 bytes (headers only)
styles.8b1e0d.css  transfer size 0 (from cache, not requested)
app.3f9a2c.js      transfer size 0 (from cache, not requested)
```

The server's log confirmed it: only the HTML was requested on the second visit, with `If-None-Match`.

## How a release works

> **Key idea:** the HTML **points** to the new files; the old ones are simply not used any more.

```flow
@steps
html: index.html | no-cache, revalidated @primary
oldjs: app.3f9a2c.js | cached a year @neutral
newjs: app.7d41b0.js | new release @green
html -> oldjs: before the release
= The HTML links to app.3f9a2c.js, which every returning visitor already has.
html -> newjs: after the release
= The new HTML links to app.7d41b0.js. Visitors get the new HTML through revalidation and download only the changed file.
```

Unchanged files keep their name and stay cached across the release; only what changed is downloaded.
Old files expire from caches on their own. Keep them on the server for a while after a release, in
case a visitor still has an old HTML page open.

## Files that are neither

> **Key idea:** files with **fixed** URLs that change get a **short** max-age.

Some files can't be fingerprinted: `/favicon.ico`, `/robots.txt`, an image referenced from emails, the
café's menu data from an API. Give them a short `max-age` that matches how stale they may be, such as
an hour, or `max-age` plus `stale-while-revalidate` (lesson 13.2). Personal responses, such as a
customer's order history, get `private`, and anything sensitive `no-store`.

## The back/forward cache

> **Key idea:** going **back** can be instant, if the page allows it.

Separate from the HTTP cache, browsers keep a **back/forward cache** (bfcache): a frozen copy of a page
you just left, including its JavaScript state. web.dev: all major browsers have one, and it makes back
and forward navigation essentially instant. It also improves the Core Web Vitals, because such visits
have almost no loading.

Two things commonly keep a page out of it, according to web.dev:

- an **`unload`** event listener: use `pagehide` instead,
- **`Cache-Control: no-store`** on the page: browsers have chosen not to put such pages in the bfcache.
  `no-cache` does not have this effect.

Chrome DevTools can test it: **Application → Back/forward cache → Run test** tells you whether the page
was restored, and if not, why.

> **You might think:** a long cache lifetime means visitors get stuck with old files.
>
> **Actually:** with fingerprinted URLs, a changed file is a **different URL**. Only the HTML needs to
> be checked, and it is, on every visit.

## Common mistakes

- **Long `max-age` on HTML.** Visitors keep an old page that links to old files, and you can't reach
  them.
- **Long `max-age` on files without a fingerprint.** A fix to `styles.css` doesn't reach anyone until
  their copy expires.
- **Deleting old fingerprinted files at release time.** A visitor with the old page open gets errors
  when it loads a split chunk.
- **`no-store` or `unload` on normal pages.** They lose the instant back/forward cache.

## Recap

- Fingerprint static files so that changed content always gets a new URL.
- Send fingerprinted files with `max-age=31536000, immutable`.
- Send HTML with `no-cache`, so every visit revalidates it and picks up new releases.
- On the café test server, a return visit fetched only a 304 for the HTML; CSS and JS came from cache.
- Keep pages bfcache-friendly: no `unload` listeners, no `no-store` unless needed.

**The café's files are now cached the right way.** Next, chapter 14 makes the files that do travel
smaller and faster.
