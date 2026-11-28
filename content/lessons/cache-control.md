---
slug: cache-control
title: "Cache-Control"
topic: http-caching
kind: concept
summary: "How the browser decides whether it can reuse a stored response: fresh and stale, max-age, no-cache versus no-store, private and public."
goal: "Read and write Cache-Control headers, and explain when the browser reuses a stored response without asking the server."
requires: [project-faster-cafe-page]
aliases: [cache-control-fundamentals, no-cache-versus-no-store]
api: ["Cache-Control", "max-age", "no-cache"]
tags: [caching, http, cache-control]
related: [revalidation, caching-strategy, cdns]
---
## Why you need it

> **Key idea:** the fastest request is the one that is **never sent**.

Lesson 2.1 showed how much waiting a single request involves: DNS, connection, TLS, the request, the
server's work. A returning café customer's browser already has the stylesheet, the script and the
photo from last week. If it may reuse them, they cost nothing: no network at all.

Whether it may reuse them is decided by one response header, `Cache-Control`. Without it the browser
has to guess, and guesses either waste bandwidth or show stale content.

> **HTTP cache:** the browser's store of earlier responses, keyed by URL, which it can reuse instead of
> downloading again.

## Fresh and stale

> **Key idea:** a stored response is **fresh** for a while, then **stale**.

MDN describes two states for a stored response:

- **Fresh**: the browser may use it directly, without contacting the server.
- **Stale**: the browser must first check with the server whether it is still valid (lesson 13.2).

How long a response stays fresh is its **freshness lifetime**, set by the server:

```text
Cache-Control: max-age=3600
```

`max-age` is in seconds: this response stays fresh for an hour after it was generated. RFC 9111, the
HTTP caching standard, defines the check: a response is fresh while its freshness lifetime is greater
than its current age. If a shared cache such as a CDN has already held it for a while, it sends an
`Age` header, and the browser subtracts that.

Without `Cache-Control` (or the older `Expires` header), the browser uses a **heuristic**. RFC 9111
suggests a fraction of the time since the file was last modified; it gives 10 % as a typical value.
How long that really is depends on the browser. MDN's advice is simple: basically all responses should
state `Cache-Control` explicitly.

## The main directives

> **Key idea:** `no-cache` means **check first**; `no-store` means **don't keep**.

| Directive | Meaning |
|---|---|
| `max-age=N` | Fresh for N seconds after it was generated |
| `no-cache` | May be stored, but must be checked with the server before every reuse |
| `no-store` | Must not be stored at all |
| `private` | Only the user's own browser may store it, not a shared cache such as a CDN |
| `public` | Shared caches may store it too |
| `s-maxage=N` | Like `max-age`, but only for shared caches; browsers ignore it |
| `must-revalidate` | Once stale, never use it without checking first |
| `immutable` | It will not change while fresh, so don't even check on reload |

Two of these are confused all the time:

- **`no-cache`** does **not** mean "don't cache". The response is stored; the browser just has to ask
  the server before using it. If nothing changed, the server answers with a tiny "not modified"
  (lesson 13.2). That is ideal for HTML that must always be current.
- **`no-store`** really means "don't keep it". Every visit downloads it again. Use it for responses that
  must never sit on a device, such as a bank statement, not for ordinary pages.

`private` is for responses meant for one person, such as a page showing a signed-in customer's order
history. MDN notes that a cookie alone does not make a response private; say so with `private`.

> **You might think:** `no-cache` turns caching off.
>
> **Actually:** it keeps the copy and asks before each use. Use **`no-store`** to turn storing off.

## The café's headers

> **Key idea:** every kind of file gets the header that fits **how often it changes**.

The café test server sends three different headers, checked with `curl`:

```bash
# terminal
curl -s -D - -o /dev/null http://localhost:4223/menu.json
```

```text
/               Cache-Control: no-cache
/app.3f9a2c.js  Cache-Control: max-age=31536000, immutable
/menu.json      Cache-Control: max-age=60
```

- The **HTML** must be current, so it is stored but checked every time (`no-cache`).
- The **script** has a fingerprint in its name (`3f9a2c`); a new version gets a new name, so this one
  can be kept for a year (lesson 13.3).
- The **menu data** may be a minute old, so the browser reuses it for 60 seconds.

On a second visit in Chrome, the script was not requested at all: the browser reported a transfer size
of 0 bytes for it. The HTML was checked with the server and came back as a 304 response of about 300
bytes of headers (lesson 13.2).

## Reload behaves differently

> **Key idea:** a **reload** checks more than a normal visit.

MDN describes what browsers do when someone presses reload: the page is requested with
`Cache-Control: max-age=0`, so stored responses are checked with the server even if they are still
fresh. A **forced** reload (Shift + reload) bypasses the cache and downloads everything. So don't judge
caching only by pressing reload; follow a link back to the page, or open it in a new tab, to see what
a returning visitor gets.

## Common mistakes

- **No `Cache-Control` at all.** The browser guesses with a heuristic, and you can't predict the result.
- **`no-store` on ordinary pages.** Every visit downloads them again for no benefit; it can also keep a
  page out of the back/forward cache.
- **Long `max-age` on a URL whose content changes.** Visitors keep the old version until it expires,
  and you can't reach them to change it.
- **Testing caching with the reload button.** Reload revalidates; it is not what a returning visitor
  experiences.

## Recap

- A stored response is fresh for its freshness lifetime, then stale and must be checked.
- `max-age` sets the lifetime in seconds; without it, browsers guess.
- `no-cache` stores but checks before every reuse; `no-store` doesn't store at all.
- `private` keeps responses out of shared caches; `immutable` skips checks while fresh.
- On the café test server, a fingerprinted script wasn't requested again, and the HTML came back as a
  small 304.

**You can now read and write Cache-Control.** Next, lesson 13.2 shows what happens when a stored
response is stale: revalidation.
