---
slug: revalidation
title: "Revalidation"
topic: http-caching
kind: concept
summary: "How the browser checks a stale response with ETag and Last-Modified, gets a small 304 Not Modified, and how stale-while-revalidate hides the wait."
goal: "Explain how ETag, If-None-Match and 304 Not Modified work, and when stale-while-revalidate helps."
requires: [cache-control]
aliases: [validation-with-etags]
api: ["ETag", "If-None-Match", "304"]
tags: [caching, http, etag, revalidation]
related: [cache-control, caching-strategy, cdns]
---
## Why you need it

> **Key idea:** checking "has it changed?" is **much cheaper** than downloading it again.

The café's HTML is sent with `Cache-Control: no-cache` (lesson 13.1): the browser keeps it but must
check with the server before each use. If the menu page hasn't changed since yesterday, downloading
all of it again would be a waste. Instead, the browser asks a short question, and the server gives a
short answer. That question-and-answer is called **revalidation**.

> **Revalidation:** asking the server whether a stored response is still valid, so it can be reused
> without downloading it again.

## ETag and If-None-Match

> **Key idea:** the server labels each version; the browser **sends the label back**.

When the server sends a response, it can add an **ETag**: an identifier for that exact version of the
file, often a hash of its content.

```text
HTTP/1.1 200 OK
Cache-Control: no-cache
ETag: "9b694a8aa60bd6c5"
```

The next time the browser needs the page, it sends the stored ETag in an `If-None-Match` header. If
the server's current version still has the same ETag, it answers **304 Not Modified**:

```sequence
@steps
actor browser: Browser @primary
actor server: Café server @green
browser -> server: GET / with If-None-Match: "9b694a8aa60bd6c5"
= The browser has a stored copy and asks whether it is still the current version.
note server: Same ETag? @amber
= The server compares the label with the current version's.
server --> browser: 304 Not Modified (no body)
= Nothing changed: the answer is a few headers, and the browser uses its stored copy.
```

MDN: a 304 response must not contain a body. It carries the same headers a 200 would have had, such
as `Cache-Control` and `ETag`, and the browser marks its stored copy as fresh again.

On the café test server, `curl` with the stored ETag got exactly that:

```bash
# terminal
curl -s -D - -o /dev/null -H 'If-None-Match: "9b694a8aa60bd6c5"' http://localhost:4223/
```

```text
HTTP/1.1 304 Not Modified
ETag: "9b694a8aa60bd6c5"
```

In Chrome, the second visit to the page recorded a transfer of about 300 bytes (the headers) instead of
639 bytes for the full page. For a large HTML page the saving is much bigger; the round trip itself
remains.

## Last-Modified

> **Key idea:** a **date** works as a label too, but less precisely.

The older mechanism uses dates. The server sends `Last-Modified: <date>`, and the browser asks with
`If-Modified-Since: <date>`; if the file hasn't changed since, the answer is again 304. MDN notes that
the HTTP standard prefers servers to send both an ETag and Last-Modified, and that if a request has
both checks, `If-None-Match` wins.

ETags can be **strong** or **weak**. A weak ETag starts with `W/` and means "equivalent", not
"byte-for-byte identical", for example when only the compression differs. Most servers and frameworks
generate ETags automatically, so you rarely write them by hand.

## stale-while-revalidate

> **Key idea:** use the stale copy **now**, check **in the background**.

Revalidation still costs a round trip before the response can be used. For responses where being a
little out of date is acceptable, `stale-while-revalidate` removes that wait:

```text
Cache-Control: max-age=60, stale-while-revalidate=3600
```

For the first 60 seconds the café's menu data is fresh and used directly. After that, for up to an
hour, the browser may **use the stale copy immediately** and revalidate it in the background, so the
next request gets the updated version. After the hour it must revalidate first, as usual.

It suits data that changes but where a slightly old value does no harm, such as today's specials or
an avatar picture. It does not suit prices at checkout. The same name is also used for a service
worker caching strategy (lesson 16.2).

> **You might think:** a 304 means no network request was made.
>
> **Actually:** the request still **goes to the server** and waits for the answer. Only the body is
> saved. A fresh response with a long `max-age` avoids the request entirely.

## Common mistakes

- **Expecting revalidation to be free.** It saves bytes, not the round trip.
- **Different ETags on different servers.** If each server behind a load balancer computes its own ETag
  differently, the same file looks "changed" every time.
- **`stale-while-revalidate` on data that must be exact.** The visitor sees the old value at least once.

## Recap

- Revalidation asks the server whether a stored response is still valid.
- The server labels a version with `ETag`; the browser sends it back in `If-None-Match`.
- An unchanged response gets `304 Not Modified`, with headers but no body.
- `Last-Modified` and `If-Modified-Since` do the same with dates; `If-None-Match` takes precedence.
- `stale-while-revalidate` uses a stale copy at once and revalidates in the background.

**You now know what happens when a stored copy is stale.** Next, lesson 13.3 combines both ideas into a
caching strategy for the whole café site.
