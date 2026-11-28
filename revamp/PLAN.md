# Web Performance course: revamp plan

Draft, 2026-11-28. Goal: rebuild the Web Performance course in the same **guided** format as the
Angular revamp (live since 2026-11-27): an ordered path in tracks and chapters, chapters and lessons
named by nouns, longer lessons that are easy to read, and nothing invented.

Nothing has been changed yet. This file is the only new file.

---

## 1. Where the course is today

| | Today | After the revamp |
|---|---|---|
| Format | `bites` on the shared course shell (commit `fbeabab`) | `guided` (same shell, `format: "guided"`, `tracks`) |
| Structure | 12 topics, no tracks | 3 tracks, 20 chapters |
| Lessons | 115 bites, about 360–570 words each (58k words) | 51 lessons, about 900–1200 words each |
| Lesson frame | *In one line / The idea / See it / Go deeper* | *Why you need it* → noun sections → *Common mistakes* → *Recap* |
| Quiz | 160 questions | about 120–130, 2–3 per lesson, each one checked again |
| Glossary | none | `content/glossary.json`, about 40–50 terms |
| Examples | a different abstract example in every bite | one running example: the café's website (see §3) |

**Problems found (same kind as Angular had):**

- **Wording.** For example `anatomy-of-a-navigation` opens with "initiates a complex, multi-stage
  networking journey" and uses RTT, HSTS and TLS without saying what they are. Lessons sound like
  reference notes, not like a teacher.
- **Topic split.** Measuring is in two places (*Measurement & Lab Tooling* has 12 bites, *Budgets,
  Monitoring & Auditing* has 14). Preload shows up in three bites in three topics
  (`preloading-critical-assets`, `preloading-critical-fonts`, `prioritizing-the-lcp-resource`).
  *Resource Hints & Service Workers* mixes two unrelated things. Lighthouse has 3 bites, budgets 4.
- **Order.** The Core Web Vitals are defined in topic 4, but `critical-path-metrics` (topic 3)
  already relies on them. Tools to measure come after the metrics they measure, but before you can
  try anything.
- **Bite size.** 115 bites of ~470 words: every idea is cut short, then repeated in a neighbour
  bite. 5 bites are separate *pitfall* bites, which belong in *Common mistakes*.
- **Diagrams.** Mostly ASCII art in ```text blocks. The shell can now do stepped diagrams and
  images.

---

## 2. Rules for every lesson (copied from the Angular revamp)

- **Chapter and lesson titles are nouns** (*Render-blocking CSS*, *Cache-Control*), never commands
  or "Pitfall: ..." titles.
- **One lesson covers one small topic in full.** Old bites are merged into it; each new lesson
  lists the old slugs it replaces in `aliases`, so every old link and every learner's progress keeps
  working.
- **Length:** 900–1200 words (6–8 minutes). If a topic needs more, split it; never pad.
- **Frame:** *Why you need it* (a real problem on the café site) → sections named by nouns, each
  starting with `> **Key idea:** ... **one bold word** ...` → *Common mistakes* (1–5) → *Recap*
  (3–6 points) → closing line "**You now know ...** Next, ...".
- **Plain language:** every term is explained in normal words the first time it appears; no lesson
  uses a term that a later lesson teaches. `> **You might think:** / > **Actually:**` for common myths.
- **Visuals only where they help:** stepped diagrams (`@steps`, at most 3 actors) for sequences such
  as a navigation, the event loop or a service worker lifecycle; DevTools screenshots only when the
  lesson is about reading that tool.
- **Code blocks** start with the file path (`<!-- index.html -->`, `/* styles.css */`,
  `// sw.js`) so the shell shows a file tab.
- **Nothing invented** (see §5): every number, threshold, browser-support claim and code snippet is
  checked before it goes into a lesson.

---

## 3. The running example: the café's website

One small, everyday site carries every lesson: **the home page of a neighbourhood café** (a big hero
photo, the café's logo font, a menu list, an opening-hours banner that loads late, an "Add to order"
button, a few scripts). It naturally has the problems the course teaches: a slow hero image (LCP),
a banner that pushes content down (CLS), a heavy click handler (INP), render-blocking CSS, a
third-party widget, poor caching.

It fits with the Angular course, which also uses a café, so learners who take both feel at home.

A real copy of this page is built in the session scratchpad (not shipped) and used to check every
technique: "before" and "after" versions are measured, so lessons show real behaviour, not guesses.

---

## 4. Outline: 3 tracks, 20 chapters, 51 lessons

Kinds are the Angular course's kinds: Concept, How-to, Project, Fix it.

### Track 1: Foundations (beginner)
*How a page loads, what "fast" means, and how to measure it.*

#### 1. Web performance
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 1.1 | **Web performance** | Concept | What "fast" means (loading, rendering, responding); why it matters to people and to the business. | `what-web-performance-means`, `business-and-human-impact` |
| 1.2 | **Perceived performance** | Concept | What users actually feel; user-centric metrics; the RAIL model as a way of thinking; measuring real users, not your laptop. | `perceived-performance`, `rail-model`, `optimizing-for-real-users` |

#### 2. Navigation and the network
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 2.1 | **Navigation** | Concept | Every step from typing a URL to the first byte: cache, redirect, DNS, TCP, TLS, request, TTFB (stepped diagram). | `anatomy-of-a-navigation`, `dns-resolution`, `tcp-and-tls-handshakes`, `ttfb-and-first-byte` |
| 2.2 | **The network waterfall** | How-to | Recording the café page in the Network panel, reading the columns and the waterfall, spotting chains and slow requests. | `secondary-resources-waterfall`, `reading-the-waterfall`, `network-panel-columns`, `recording-network-traces`, `spotting-loading-bottlenecks` |

#### 3. The critical rendering path
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 3.1 | **DOM, CSSOM and the render tree** | Concept | How HTML and CSS become pixels: parse, style, layout, paint, composite. | `dom-construction`, `render-tree-layout-paint`, `critical-path-metrics` |
| 3.2 | **Render-blocking CSS** | How-to | Why CSS blocks the first paint, finding blockers, `media` on stylesheets, inlining critical CSS and loading the rest later. | `cssom-and-render-blocking-css`, `identifying-render-blockers`, `media-queries-for-stylesheets`, `inlining-critical-css`, `async-non-critical-css` |
| 3.3 | **Script loading** | Concept | Parser-blocking scripts; `defer`, `async` and `type="module"`, with a timeline of each. | `parser-blocking-javascript`, `defer-and-async-scripts` |

#### 4. Core Web Vitals
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 4.1 | **Core Web Vitals** | Concept | The three vitals, "good / needs improvement / poor" thresholds, the 75th percentile, supporting metrics (FCP, TTFB, TBT). | `core-web-vitals-overview`, `diagnostic-web-vitals` |
| 4.2 | **Largest Contentful Paint (LCP)** | Concept | What counts as the LCP element, when it is recorded, what makes it slow. | `largest-contentful-paint-metric` |
| 4.3 | **Cumulative Layout Shift (CLS)** | Concept | What a layout shift is, how shifts are scored and grouped, which shifts don't count. | `cumulative-layout-shift-metric` |
| 4.4 | **Interaction to Next Paint (INP)** | Concept | What an interaction is, why INP replaced FID, which interaction is reported. | `interaction-to-next-paint-metric` |

#### 5. Measurement
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 5.1 | **Lab data and Lighthouse** | How-to | What lab data is; running Lighthouse on the café page; opportunities vs diagnostics. | `lab-data-characteristics`, `running-lighthouse`, `opportunities-vs-diagnostics` |
| 5.2 | **The Lighthouse performance score** | Concept | How the score is built from weighted metrics, and why a score is not the goal. | `lighthouse-score-weights`, `lighthouse-score-traps` |
| 5.3 | **Field data** | Concept | Real-user data, CrUX, PageSpeed Insights, and why lab and field numbers differ. | `field-data-and-rum`, `chrome-ux-report-crux`, `pagespeed-insights-analysis`, `why-lab-and-field-differ` |
| 5.4 | **Project: a first audit** | Project | Measure the café page in lab and field terms and write down its three biggest problems. | *(new)* |

### Track 2: Optimizing (intermediate)
*Fix the three vitals on the café page, one cause at a time.*

#### 6. LCP optimization
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 6.1 | **The four phases of LCP** | Concept | TTFB, load delay, load time, render delay; finding the LCP element; text LCP. | `identifying-the-lcp-element`, `the-four-phases-of-lcp`, `optimizing-text-lcp` |
| 6.2 | **LCP resource priority** | How-to | Making the hero image start early: discoverable in HTML, `fetchpriority="high"`, preload when needed, never lazy-loading it. | `prioritizing-the-lcp-resource`, `fetchpriority-attribute`, `never-lazy-load-lcp` |

#### 7. Images
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 7.1 | **Image formats and compression** | Concept | JPEG, PNG, WebP, AVIF, SVG; quality settings; decoding cost. | `modern-image-formats`, `image-decoding-and-compression` |
| 7.2 | **Responsive images** | How-to | `srcset`, `sizes`, `<picture>` for art direction, and native lazy loading for images below the fold. | `responsive-images-srcset-sizes`, `the-picture-element-art-direction`, `native-lazy-loading` |

#### 8. Web fonts
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 8.1 | **Font loading** | How-to | How a browser finds and loads a font, `font-display`, WOFF2, subsetting, preloading the one font that matters. | `font-display-strategies`, `shipping-woff2`, `font-subsetting`, `preloading-critical-fonts` |
| 8.2 | **Fallback fonts** | Fix it | Why swapping fonts shifts text, and metric overrides (`size-adjust`, `ascent-override` ...) that stop it. | `font-fallback-metric-overrides`, `preventing-font-layout-shifts` |

#### 9. Layout stability
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 9.1 | **Layout shifts** | Fix it | Finding what moved and why; `width`/`height` and `aspect-ratio` on images and embeds. | `anatomy-of-a-layout-shift`, `setting-explicit-image-dimensions` |
| 9.2 | **Dynamic content and animations** | How-to | Reserving space for the late opening-hours banner and ads; animating with `transform`/`opacity` instead of layout properties. | `reserving-space-for-dynamic-content`, `shift-free-css-animations` |

#### 10. The main thread
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 10.1 | **The event loop and long tasks** | Concept | One main thread, tasks, the 50 ms long task; finding them in the Performance panel. | `the-single-threaded-event-loop`, `identifying-long-tasks` |
| 10.2 | **The cost of JavaScript** | Concept | Download, parse, compile, execute; why the same bytes of JS cost more than an image. | `the-javascript-cost-model` |
| 10.3 | **Yielding** | How-to | Breaking up long tasks: `setTimeout`, `scheduler.yield()`, and what each does to task order. | `yielding-to-the-main-thread`, `scheduling-with-scheduler-yield` |
| 10.4 | **Web workers** | How-to | Moving heavy work off the main thread; what a worker can and cannot touch. | `offloading-to-web-workers` |

#### 11. Interaction responsiveness
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 11.1 | **Input delay** | Concept | The three parts of an interaction (input delay, processing, presentation); why the page is busy when the user clicks. | `anatomy-of-an-interaction`, `reducing-input-delay` |
| 11.2 | **Event handlers and presentation delay** | Fix it | Making the "Add to order" click fast: do the visible update first, defer the rest, avoid layout thrashing, keep the DOM small. | `optimizing-event-handlers`, `minimizing-presentation-delay`, `avoiding-layout-thrashing` |

#### 12. JavaScript bundles
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 12.1 | **Code splitting** | How-to | `import()` and loading code only when a feature is used. | `code-splitting-with-dynamic-import` |
| 12.2 | **Bundle size** | How-to | Tree shaking, minification, auditing dependencies, dropping legacy polyfills. | `tree-shaking-dead-code`, `build-time-minification`, `auditing-bundle-dependencies`, `removing-legacy-polyfills` |
| 12.3 | **Project: a faster café page** | Project | Apply chapters 6–12 to the café page, then measure again and compare with lesson 5.4. | `fixing-core-vitals-in-practice`, `fixing-the-critical-path-in-practice` |

### Track 3: Delivery and scale (advanced)
*Caching, delivery, architecture and keeping a site fast over time. Chapters can be taken in any order.*

#### 13. HTTP caching
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 13.1 | **Cache-Control** | Concept | How the browser cache decides; `max-age`, `no-cache` vs `no-store`, `private`/`public`. | `cache-control-fundamentals`, `no-cache-versus-no-store` |
| 13.2 | **Revalidation** | Concept | `ETag`, `Last-Modified`, `304 Not Modified`, `stale-while-revalidate`. | `validation-with-etags` |
| 13.3 | **Caching strategy** | How-to | Fingerprinted files cached for a year with `immutable`; short or no caching for HTML. | `the-immutable-cache-pattern`, `html-caching-rules` |

#### 14. Content delivery
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 14.1 | **Compression** | How-to | gzip vs Brotli (and zstd if supported by then), static vs on-the-fly, what not to compress. | `gzip-versus-brotli`, `static-versus-dynamic-compression`, `what-not-to-compress` |
| 14.2 | **HTTP/2 and HTTP/3** | Concept | Why HTTP/1.1 tricks (bundling, domain sharding) are no longer needed; multiplexing; QUIC. | `http1-limitations-and-workarounds`, `http2-multiplexing`, `http3-and-quic` |
| 14.3 | **CDNs** | Concept | Edge servers, cache keys, what a CDN can and cannot cache. | `cdn-edge-caching` |

#### 15. Resource hints
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 15.1 | **Preconnect and preload** | How-to | `dns-prefetch`, `preconnect`, `preload`; the cost of hinting too much. | `connection-hints-dns-and-preconnect`, `preloading-critical-assets`, `priority-budget-and-over-hinting` |
| 15.2 | **Prefetch and speculation rules** | How-to | Getting the next page ready: `prefetch`, Speculation Rules (prefetch / prerender), when not to. | `prefetch-and-speculation-rules` |

#### 16. Service workers
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 16.1 | **The service worker lifecycle** | Concept | What a service worker is; register, install, activate, fetch (stepped diagram); updates. | `service-worker-architecture`, `service-worker-lifecycle` |
| 16.2 | **The Cache API and caching strategies** | How-to | Cache-first, network-first, stale-while-revalidate; versioning and cleaning old caches. | `the-cache-api`, `runtime-caching-strategies`, `cache-versioning-and-cleanup` |

#### 17. Rendering architectures
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 17.1 | **CSR, SSR and SSG** | Concept | Where the HTML is built and what that does to LCP and INP. | `client-side-rendering`, `server-side-rendering`, `static-site-generation` |
| 17.2 | **Hydration** | Concept | What hydration costs; streaming SSR and islands as ways to pay less. | `the-hydration-cost`, `streaming-ssr-and-islands` |
| 17.3 | **Choosing a rendering strategy** | Concept | A decision guide by type of page. | `choosing-a-rendering-strategy` |

#### 18. Real user monitoring
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 18.1 | **The web-vitals library** | How-to | Collecting LCP, CLS and INP from real visitors, with attribution data that says *why*. | `rum-with-web-vitals-library`, `debugging-with-attribution-data` |
| 18.2 | **Field data segments** | Concept | Splitting data by device, connection, country, page type; reading percentiles. | `segmenting-field-data` |

#### 19. Performance budgets
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 19.1 | **Performance budgets** | Concept | Kinds of budget (metrics, sizes, counts) and realistic targets. | `performance-budget-types`, `setting-realistic-targets` |
| 19.2 | **Budgets in CI** | How-to | Failing a build on a regression (Lighthouse CI or bundle-size checks); owners and culture. | `enforcing-budgets-in-ci`, `preventing-performance-regressions`, `budget-governance-and-culture` |

#### 20. Performance audits
| # | Lesson | Kind | Content | Absorbs |
|---|---|---|---|---|
| 20.1 | **The audit workflow** | How-to | From field data to a ranked list of fixes, triaged by user impact. | `the-audit-workflow-overview`, `triage-by-user-impact` |
| 20.2 | **Project: an audit report** | Project | Full audit of the café site, fixes, and proving the gain with before/after numbers. | `verifying-and-measuring-gains` |

**Totals:** Track 1 = 15 lessons, Track 2 = 17, Track 3 = 19 → **51 lessons** (about 6 hours).
All 115 old slugs are absorbed exactly once (checked with a script). One lesson is new
(5.4, a first-audit project); everything else merges existing bites.

---

## 5. How facts and code are checked (the "no-hallucination" contract)

Web performance has no compiler, so "the code runs" means **the technique is applied to the café
page and measured**:

- **Sources:** only primary ones: web.dev, developer.chrome.com, MDN, the HTML / CSS / HTTP specs
  (RFC 9110, RFC 9111 for caching), W3C Web Performance specs, the Lighthouse and web-vitals
  repositories for the current versions.
- **Facts to re-check because they change** (the current bites were written in 2026-09 by a cloud
  agent and were never checked): vital thresholds; Lighthouse version and score weights; INP
  definition details; `scheduler.yield()` and Speculation Rules browser support (Baseline status);
  `fetchpriority`; web-vitals library API of the current major version; CrUX/PSI details; zstd
  support. Any claim that cannot be checked is left out.
- **Code:** each HTML/CSS/JS snippet runs on the local café page in the built-in browser; caching
  and compression headers are checked with a small local Node server and `curl -I`; the service
  worker code runs on `localhost`; metrics are read with `PerformanceObserver` / the web-vitals
  library, and Lighthouse runs with `npx lighthouse` if Chrome can be launched here (if it can't,
  as with Cypress during the Angular revamp, the lesson shows the steps without claiming results).
- **No made-up numbers:** a "this saved 800 ms" figure only appears if it was measured on the café
  page or comes from a cited source.
- Each lesson passes `npm run validate -- ../web-performance-revamp --strict` and is checked at
  375 px width.

---

## 6. Steps (⏸ = stop for your review)

| Step | What | Result |
|---|---|---|
| 0 | Worktree `web-performance-revamp`, branch `revamp/topics` from `main` (`fbeabab`); live course untouched. Move this plan into it. | Clean working copy |
| 1 ⏸ | Turn §4 into `content/topics.json` + `revamp/OUTLINE.md`; set `format: "guided"`, `tracks`, `kinds` in `course.json`. | You approve the outline |
| 2 ⏸ | Build the café page in the scratchpad; write **2 sample lessons**: 2.1 *Navigation* (a concept with a stepped diagram) and 6.2 *LCP resource priority* (a how-to with measured before/after). | You approve tone, length, visuals |
| 3 | Write Track 1 (chapters 1–5), with quiz and glossary terms per chapter; commit per chapter. | 15 lessons |
| 4 ⏸ | Short check-in after Track 1. | Feedback applied |
| 5 | Write Track 2 (chapters 6–12), then Track 3 (chapters 13–20), commit per chapter. | 36 more lessons |
| 6 | Remove the old bite files, quiz remap (2–3 per lesson), `glossary.json`, home copy in `course.json` (badge, headline, featured lesson and code, quiz preview; drop "five-minute bites"). | `validate --strict` passes |
| 7 ⏸ | Full check: every page at 375 px, old-slug redirects (spot-check 10), progress migration via `aliases`. | Ready to publish |
| 8 ⏸ | Publish: push to `origin/main` (deploy workflow), check live; update the portal card (lesson count, hours); remove the scratch café page and any launch entries. | Live |

No course-shell changes are expected: the guided format, tracks, glossary, stepped diagrams, file
tabs and myth/fact quotes already exist on shell `main`. If something turns out to be missing, it
goes to the shell on its own branch first.

---

## 7. Decisions for you

1. **Outline:** 20 chapters / 51 lessons as above, or merge further (fewer, longer lessons)?
2. **Running example:** the café website (matches Angular), or something else (e.g. an online shop)?
3. **Track 3 order:** fixed order, or "pick what you need" like Angular's *Professional* track?
4. **Lighthouse locally:** OK to run `npx lighthouse` (downloads the Lighthouse package into the
   npm cache) for verification?
