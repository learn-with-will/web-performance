---
slug: http2-and-http3
title: "HTTP/2 and HTTP/3"
topic: delivery
kind: concept
summary: "Why HTTP/1.1 needed tricks like domain sharding, how HTTP/2 multiplexes many requests on one connection, and what HTTP/3 and QUIC add."
goal: "Explain how HTTP/1.1, HTTP/2 and HTTP/3 carry many requests, which old tricks to drop, and how to see the protocol in use."
requires: [compression]
aliases: [http1-limitations-and-workarounds, http2-multiplexing, http3-and-quic]
api: ["nextHopProtocol", "103 Early Hints"]
tags: [http2, http3, quic, protocols]
related: [navigation, cdns, preconnect-and-preload]
---
## Why you need it

> **Key idea:** a page needs **dozens** of requests; how they share the network matters.

The café page loads HTML, CSS, a few scripts, a font and several images. Each is a request. How fast
they arrive depends not only on their size but on how the protocol, the rules of HTTP, lets them share
connections. Old advice for speeding up sites was written for HTTP/1.1, and some of it now makes
things worse.

## HTTP/1.1: one at a time

> **Key idea:** on HTTP/1.1, each connection carries **one response at a time**.

In HTTP/1.1, a connection sends a request and waits for the whole response before the next one can use
it. MDN: responses must be returned in the order the requests were received, so a slow response holds
up everything behind it. This is called **head-of-line blocking**.

To load several files at once, browsers open several connections to the same server. MDN says six
parallel connections per domain is now common. A page with 40 files on one server therefore waits in
a queue: only six download at a time. You saw this in lesson 2.2 as **Queueing** in the Network panel.

Developers invented workarounds:

- **Domain sharding**: spreading files across `static1.example`, `static2.example`... to get six
  connections per domain.
- **Concatenation and sprites**: combining many files or icons into one, to need fewer requests.

## HTTP/2: many streams, one connection

> **Key idea:** HTTP/2 **multiplexes**: many requests and responses share one connection at once.

HTTP/2 keeps the meaning of HTTP (methods, headers, status codes) but changes how it travels. MDN:
requests and responses can be interleaved over a single TCP connection. Each request is a **stream**,
split into small frames, and frames from different streams are mixed on the wire.

So the 40 café files can all be requested at once on one connection, and a slow response no longer
holds up the others at the HTTP level. HTTP/2 also compresses headers (HPACK), which matters because
every request repeats similar headers such as cookies.

That changes the old advice:

- **Domain sharding hurts.** MDN calls it a deprecated technique that is even detrimental to
  performance: every extra domain costs its own DNS, connection and TLS (lesson 2.1), and splits the
  traffic that HTTP/2 could share.
- **Concatenation is less needed**, but web.dev notes larger files still compress better, so moderate
  bundling remains useful (lesson 12.1 discussed chunk sizes).

**Server push**, an HTTP/2 feature for sending files before the browser asked, has been removed:
Chrome disabled it in version 106, and MDN says it has been removed from most major browser engines.
Use `rel="preload"` (lesson 15.1) and **103 Early Hints** instead: a server can send a quick `103`
response with `Link` headers pointing at critical files while it is still building the page, so the
browser can start fetching them early.

## HTTP/3: QUIC over UDP

> **Key idea:** HTTP/3 removes the **last** head-of-line blocking, the one inside TCP.

HTTP/2 still runs on TCP, which delivers bytes strictly in order. If one network packet is lost, TCP
holds back everything after it until it is resent, for all streams. On a phone with a weak signal,
packets are lost often.

HTTP/3 runs on **QUIC**, a transport built on UDP. MDN: QUIC has per-stream loss recovery, so a lost
packet affects only the stream it belongs to. QUIC also builds TLS 1.3 into its own handshake, so a new
connection is ready after one round trip, and web.dev notes that resuming a connection to a known
server can need none.

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Responses per connection | One at a time | Many at once | Many at once |
| Runs on | TCP | TCP | QUIC (UDP) |
| Lost packet blocks | That connection | All streams | Only its stream |

## Seeing the protocol

> **Key idea:** **nextHopProtocol** tells you what each request used.

In the Network panel, add the **Protocol** column: `http/1.1`, `h2` or `h3`. From JavaScript:

```javascript
// console (DevTools)
for (const r of performance.getEntriesByType('resource')) {
  console.log(r.nextHopProtocol, r.name);
}
```

The café test server is a plain Node `http` server, so its pages report `http/1.1` (lesson 2.1 showed
this for the navigation). Production sites usually get HTTP/2 and HTTP/3 from their CDN or web server
without code changes (lesson 14.3).

> **You might think:** HTTP/2 means you can split everything into hundreds of tiny files.
>
> **Actually:** each request still has overhead, and small files compress worse. HTTP/2 removes the
> need for **tricks**, not the value of sensible bundles.

## Common mistakes

- **Keeping domain sharding after moving to HTTP/2.** It now adds connections and slows things down.
- **Relying on server push.** Browsers no longer support it; use preload or 103 Early Hints.
- **Assuming the protocol from the server software.** Check the Protocol column; a proxy or CDN in
  between decides what the browser actually gets.

## Recap

- HTTP/1.1 sends one response at a time per connection; browsers open about six per domain.
- HTTP/2 multiplexes many streams over one connection and compresses headers.
- Domain sharding now hurts; concatenation is less needed but moderate bundles still compress better.
- HTTP/3 runs on QUIC over UDP, so a lost packet blocks only its own stream.
- Server push is gone; use preload and 103 Early Hints.

**You now know how requests share the network.** Next, lesson 14.3 brings the server closer to the
visitor with a CDN.
