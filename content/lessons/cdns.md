---
slug: cdns
title: "CDNs"
topic: delivery
kind: concept
summary: "How a content delivery network serves files from servers near the visitor: edges and origin, cache hits and misses, cache keys, and what it can cache."
goal: "Explain how a CDN shortens round trips, what decides a cache hit, and which café responses a CDN can and cannot cache."
requires: [http2-and-http3]
aliases: [cdn-edge-caching]
api: ["s-maxage", "Vary"]
tags: [cdn, caching, latency, edge]
related: [navigation, cache-control, compression]
---
## Why you need it

> **Key idea:** you can't make light faster, but you can make the **distance** shorter.

The café's server sits in one data centre. A customer in the same city gets short round trips; a
tourist planning a visit from the other side of the world waits for every DNS lookup, connection,
TLS handshake and request to cross half the planet (lesson 2.1). No amount of code optimisation fixes
that.

A **content delivery network** (CDN) puts copies of your files on many servers around the world, so
each visitor talks to one nearby.

> **CDN:** a group of servers spread over many locations that store copies of a site's files and serve
> them to visitors from a nearby location. MDN's definition is very close to this.

## Edges and origin

> **Key idea:** visitors talk to the **edge**; the edge talks to the **origin** only when it must.

```sequence
@steps
actor visitor: Visitor @primary
actor edge: CDN edge | nearby @blue
actor origin: Origin | café's server @green
visitor -> edge: GET /app.3f9a2c.js
= The visitor's request goes to the nearest CDN location, a short round trip away.
note edge: Not in cache: a miss @amber
= The first request for this file at this location finds nothing stored.
edge -> origin: GET /app.3f9a2c.js
= The edge fetches it from the café's own server, the origin, once.
edge --> visitor: Response, now stored at the edge
= The next visitor near this edge gets it straight from the edge: a hit.
```

- The **origin** is your own server, where the real files live.
- An **edge** (or point of presence, PoP) is a CDN location close to visitors.
- A **cache hit** means the edge had the file; a **cache miss** means it had to fetch it from the
  origin.

web.dev defines the **cache hit ratio** as hits divided by all requests, and calls 90 % a good goal
for most sites. Every miss is a trip to the origin, which is exactly the long round trip the CDN was
meant to avoid.

## What a CDN may cache

> **Key idea:** a CDN follows the same **Cache-Control** headers as the browser.

A CDN is a **shared** cache: one stored copy serves many visitors. So:

- **Fingerprinted static files** (`max-age=31536000, immutable`, lesson 13.3) are perfect: web.dev
  suggests long lifetimes such as 6 months to a year for static content.
- **`s-maxage`** sets a lifetime for shared caches only, so the browser and the CDN can follow
  different rules. Many CDNs also let you set the edge lifetime in their own settings.
- **Dynamic but shared content**, such as today's menu, can be cached briefly at the edge. web.dev
  gives an example of even a few seconds helping a lot under heavy traffic.
- **`private` responses**, such as a signed-in customer's order history, must not be stored by a CDN.

Many CDNs also let you **purge** a file: delete it from all edges at once when it changes. That allows
long edge lifetimes even for content without a fingerprint.

## Cache keys

> **Key idea:** the **cache key** decides which requests count as "the same file".

By default the cache key is the URL. Small differences create separate entries and lower the hit
ratio:

- **Query strings**: `/menu?utm_source=newsletter` and `/menu` are different keys, although the
  content is the same. Most CDNs can ignore marketing parameters.
- **`Vary` headers**: `Vary: Accept-Encoding` (lesson 14.1) is fine; `Vary: User-Agent` or
  `Vary: Cookie` creates an entry per browser version or per visitor and can make a response
  practically uncacheable. web.dev notes that `Vary` is not handled well by many CDNs and advises
  normalising such headers.

## More than a cache

> **Key idea:** the edge is also a good place for **compression** and **modern protocols**.

web.dev's CDN advice includes features most CDNs offer with a setting:

- **Brotli compression** at the edge, with static files compressed at the highest level (lesson 14.1),
- **HTTP/2 and HTTP/3** to visitors even if the origin only speaks HTTP/1.1 (lesson 14.2),
- **TLS 1.3**, which needs one round trip for the handshake instead of two.

Because the visitor's connection ends at a nearby edge, even requests that do go to the origin
benefit: DNS, TCP and TLS happen over a short distance, and the edge can reuse its own open
connection to the origin.

> **You might think:** a CDN makes every page faster.
>
> **Actually:** MDN notes a CDN adds a dependency and can even reduce performance. Responses it
> **can't** cache, such as personal pages, still go to the origin, with one more hop in between.

## Common mistakes

- **Marking everything `private` or `no-store`.** The CDN can't cache anything and just forwards
  requests.
- **Unnecessary `Vary` headers or query strings.** They split the cache and lower the hit ratio.
- **Caching personal pages at the edge.** One visitor's data can be shown to another. Mark them
  `private`.

## Recap

- A CDN serves files from an edge near the visitor, so round trips are short.
- A cache miss sends the edge to the origin; aim for a cache hit ratio around 90 %.
- CDNs follow `Cache-Control`; `s-maxage` sets the lifetime for shared caches; `private` stays out.
- The cache key is usually the URL; query strings and `Vary` can split it.
- CDNs also add compression, HTTP/2 and HTTP/3, and TLS 1.3 close to the visitor.

**The café's files now travel a short distance.** Next, chapter 15 tells the browser early about what
it will need.
