# Web Performance course outline

Generated from `revamp/PLAN.md` §4 by `gen_outline.py`. Status: ⬜ to write, ✅ written and checked.

## Track 1: Foundations (beginner)

### 1. Web performance

_What a fast page means for the people using it, and why it matters._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 1.1 | **Web performance** | `web-performance` | Concept | What "fast" means (loading, rendering, responding); why it matters to people and to the business. | `what-web-performance-means`, `business-and-human-impact` | ✅ |
| 1.2 | **Perceived performance** | `perceived-performance` | Concept | What users actually feel; user-centric metrics; the RAIL model as a way of thinking; measuring real users, not your laptop. | `rail-model`, `optimizing-for-real-users` | ✅ |

### 2. Navigation and the network

_Every step between typing a URL and the first bytes of the page, and how to see them._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 2.1 | **Navigation** | `navigation` | Concept | Every step from typing a URL to the first byte: cache, redirect, DNS, TCP, TLS, request, TTFB (stepped diagram). | `anatomy-of-a-navigation`, `dns-resolution`, `tcp-and-tls-handshakes`, `ttfb-and-first-byte` | ✅ |
| 2.2 | **The network waterfall** | `network-waterfall` | How-to | Recording the café page in the Network panel, reading the columns and the waterfall, spotting chains and slow requests. | `secondary-resources-waterfall`, `reading-the-waterfall`, `network-panel-columns`, `recording-network-traces`, `spotting-loading-bottlenecks` | ✅ |

### 3. The critical rendering path

_How HTML, CSS and scripts become pixels, and what holds the first paint back._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 3.1 | **DOM, CSSOM and the render tree** | `dom-cssom-render-tree` | Concept | How HTML and CSS become pixels: parse, style, layout, paint, composite. | `dom-construction`, `render-tree-layout-paint`, `critical-path-metrics` | ✅ |
| 3.2 | **Render-blocking CSS** | `render-blocking-css` | How-to | Why CSS blocks the first paint, finding blockers, `media` on stylesheets, inlining critical CSS and loading the rest later. | `cssom-and-render-blocking-css`, `identifying-render-blockers`, `media-queries-for-stylesheets`, `inlining-critical-css`, `async-non-critical-css` | ✅ |
| 3.3 | **Script loading** | `script-loading` | Concept | Parser-blocking scripts; `defer`, `async` and `type="module"`, with a timeline of each. | `parser-blocking-javascript`, `defer-and-async-scripts` | ✅ |

### 4. Core Web Vitals

_The three numbers Google uses to judge loading, stability and responsiveness._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 4.1 | **Core Web Vitals** | `core-web-vitals` | Concept | The three vitals, "good / needs improvement / poor" thresholds, the 75th percentile, supporting metrics (FCP, TTFB, TBT). | `core-web-vitals-overview`, `diagnostic-web-vitals` | ✅ |
| 4.2 | **Largest Contentful Paint (LCP)** | `largest-contentful-paint` | Concept | What counts as the LCP element, when it is recorded, what makes it slow. | `largest-contentful-paint-metric` | ✅ |
| 4.3 | **Cumulative Layout Shift (CLS)** | `cumulative-layout-shift` | Concept | What a layout shift is, how shifts are scored and grouped, which shifts don't count. | `cumulative-layout-shift-metric` | ✅ |
| 4.4 | **Interaction to Next Paint (INP)** | `interaction-to-next-paint` | Concept | What an interaction is, why INP replaced FID, which interaction is reported. | `interaction-to-next-paint-metric` | ✅ |

### 5. Measurement

_Measuring a page in the lab with Lighthouse and in the field with real-user data._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 5.1 | **Lab data and Lighthouse** | `lab-data-and-lighthouse` | How-to | What lab data is; running Lighthouse on the café page; opportunities vs diagnostics. | `lab-data-characteristics`, `running-lighthouse`, `opportunities-vs-diagnostics` | ✅ |
| 5.2 | **The Lighthouse performance score** | `lighthouse-performance-score` | Concept | How the score is built from weighted metrics, and why a score is not the goal. | `lighthouse-score-weights`, `lighthouse-score-traps` | ✅ |
| 5.3 | **Field data** | `field-data` | Concept | Real-user data, CrUX, PageSpeed Insights, and why lab and field numbers differ. | `field-data-and-rum`, `chrome-ux-report-crux`, `pagespeed-insights-analysis`, `why-lab-and-field-differ` | ✅ |
| 5.4 | **Project: a first audit** | `project-first-audit` | Project | Measure the café page in lab and field terms and write down its three biggest problems. | — | ✅ |

## Track 2: Optimizing (intermediate)

### 6. LCP optimization

_Making the biggest thing on the screen appear sooner._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 6.1 | **The four phases of LCP** | `lcp-phases` | Concept | TTFB, load delay, load time, render delay; finding the LCP element; text LCP. | `identifying-the-lcp-element`, `the-four-phases-of-lcp`, `optimizing-text-lcp` | ✅ |
| 6.2 | **LCP resource priority** | `lcp-resource-priority` | How-to | Making the hero image start early: discoverable in HTML, `fetchpriority="high"`, preload when needed, never lazy-loading it. | `prioritizing-the-lcp-resource`, `fetchpriority-attribute`, `never-lazy-load-lcp` | ✅ |

### 7. Images

_Picking the right image format and size for every screen._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 7.1 | **Image formats and compression** | `image-formats` | Concept | JPEG, PNG, WebP, AVIF, SVG; quality settings; decoding cost. | `modern-image-formats`, `image-decoding-and-compression` | ✅ |
| 7.2 | **Responsive images** | `responsive-images` | How-to | `srcset`, `sizes`, `<picture>` for art direction, and native lazy loading for images below the fold. | `responsive-images-srcset-sizes`, `the-picture-element-art-direction`, `native-lazy-loading` | ✅ |

### 8. Web fonts

_Loading web fonts quickly without making text jump._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 8.1 | **Font loading** | `font-loading` | How-to | How a browser finds and loads a font, `font-display`, WOFF2, subsetting, preloading the one font that matters. | `font-display-strategies`, `shipping-woff2`, `font-subsetting`, `preloading-critical-fonts` | ✅ |
| 8.2 | **Fallback fonts** | `fallback-fonts` | Fix it | Why swapping fonts shifts text, and metric overrides (`size-adjust`, `ascent-override` ...) that stop it. | `font-fallback-metric-overrides`, `preventing-font-layout-shifts` | ✅ |

### 9. Layout stability

_Stopping content from moving while people read and tap._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 9.1 | **Layout shifts** | `layout-shifts` | Fix it | Finding what moved and why; `width`/`height` and `aspect-ratio` on images and embeds. | `anatomy-of-a-layout-shift`, `setting-explicit-image-dimensions` | ✅ |
| 9.2 | **Dynamic content and animations** | `dynamic-content-and-animations` | How-to | Reserving space for the late opening-hours banner and ads; animating with `transform`/`opacity` instead of layout properties. | `reserving-space-for-dynamic-content`, `shift-free-css-animations` | ✅ |

### 10. The main thread

_The single thread that runs your JavaScript, and how to keep it free._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 10.1 | **The event loop and long tasks** | `event-loop-and-long-tasks` | Concept | One main thread, tasks, the 50 ms long task; finding them in the Performance panel. | `the-single-threaded-event-loop`, `identifying-long-tasks` | ✅ |
| 10.2 | **The cost of JavaScript** | `javascript-cost` | Concept | Download, parse, compile, execute; why the same bytes of JS cost more than an image. | `the-javascript-cost-model` | ✅ |
| 10.3 | **Yielding** | `yielding` | How-to | Breaking up long tasks: `setTimeout`, `scheduler.yield()`, and what each does to task order. | `yielding-to-the-main-thread`, `scheduling-with-scheduler-yield` | ✅ |
| 10.4 | **Web workers** | `web-workers` | How-to | Moving heavy work off the main thread; what a worker can and cannot touch. | `offloading-to-web-workers` | ✅ |

### 11. Interaction responsiveness

_Making clicks and taps show a result quickly._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 11.1 | **Input delay** | `input-delay` | Concept | The three parts of an interaction (input delay, processing, presentation); why the page is busy when the user clicks. | `anatomy-of-an-interaction`, `reducing-input-delay` | ✅ |
| 11.2 | **Event handlers and presentation delay** | `event-handlers-and-presentation-delay` | Fix it | Making the "Add to order" click fast: do the visible update first, defer the rest, avoid layout thrashing, keep the DOM small. | `optimizing-event-handlers`, `minimizing-presentation-delay`, `avoiding-layout-thrashing` | ✅ |

### 12. JavaScript bundles

_Sending less JavaScript, and only when it is needed._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 12.1 | **Code splitting** | `code-splitting` | How-to | `import()` and loading code only when a feature is used. | `code-splitting-with-dynamic-import` | ✅ |
| 12.2 | **Bundle size** | `bundle-size` | How-to | Tree shaking, minification, auditing dependencies, dropping legacy polyfills. | `tree-shaking-dead-code`, `build-time-minification`, `auditing-bundle-dependencies`, `removing-legacy-polyfills` | ✅ |
| 12.3 | **Project: a faster café page** | `project-faster-cafe-page` | Project | Apply chapters 6–12 to the café page, then measure again and compare with lesson 5.4. | `fixing-core-vitals-in-practice`, `fixing-the-critical-path-in-practice` | ✅ |

## Track 3: Delivery and scale (advanced)

### 13. HTTP caching

_Letting the browser reuse files instead of downloading them again._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 13.1 | **Cache-Control** | `cache-control` | Concept | How the browser cache decides; `max-age`, `no-cache` vs `no-store`, `private`/`public`. | `cache-control-fundamentals`, `no-cache-versus-no-store` | ✅ |
| 13.2 | **Revalidation** | `revalidation` | Concept | `ETag`, `Last-Modified`, `304 Not Modified`, `stale-while-revalidate`. | `validation-with-etags` | ✅ |
| 13.3 | **Caching strategy** | `caching-strategy` | How-to | Fingerprinted files cached for a year with `immutable`; short or no caching for HTML. | `the-immutable-cache-pattern`, `html-caching-rules` | ✅ |

### 14. Content delivery

_Compression, modern HTTP and CDNs: getting bytes to people faster._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 14.1 | **Compression** | `compression` | How-to | gzip vs Brotli (and zstd if supported by then), static vs on-the-fly, what not to compress. | `gzip-versus-brotli`, `static-versus-dynamic-compression`, `what-not-to-compress` | ✅ |
| 14.2 | **HTTP/2 and HTTP/3** | `http2-and-http3` | Concept | Why HTTP/1.1 tricks (bundling, domain sharding) are no longer needed; multiplexing; QUIC. | `http1-limitations-and-workarounds`, `http2-multiplexing`, `http3-and-quic` | ✅ |
| 14.3 | **CDNs** | `cdns` | Concept | Edge servers, cache keys, what a CDN can and cannot cache. | `cdn-edge-caching` | ✅ |

### 15. Resource hints

_Telling the browser early what it will need soon._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 15.1 | **Preconnect and preload** | `preconnect-and-preload` | How-to | `dns-prefetch`, `preconnect`, `preload`; the cost of hinting too much. | `connection-hints-dns-and-preconnect`, `preloading-critical-assets`, `priority-budget-and-over-hinting` | ✅ |
| 15.2 | **Prefetch and speculation rules** | `prefetch-and-speculation-rules` | How-to | Getting the next page ready: `prefetch`, Speculation Rules (prefetch / prerender), when not to. | — | ✅ |

### 16. Service workers

_A script between the page and the network that can cache and serve files._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 16.1 | **The service worker lifecycle** | `service-worker-lifecycle` | Concept | What a service worker is; register, install, activate, fetch (stepped diagram); updates. | `service-worker-architecture` | ✅ |
| 16.2 | **The Cache API and caching strategies** | `cache-api-and-caching-strategies` | How-to | Cache-first, network-first, stale-while-revalidate; versioning and cleaning old caches. | `the-cache-api`, `runtime-caching-strategies`, `cache-versioning-and-cleanup` | ✅ |

### 17. Rendering architectures

_Where the HTML is built, and what that does to speed._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 17.1 | **CSR, SSR and SSG** | `csr-ssr-ssg` | Concept | Where the HTML is built and what that does to LCP and INP. | `client-side-rendering`, `server-side-rendering`, `static-site-generation` | ✅ |
| 17.2 | **Hydration** | `hydration` | Concept | What hydration costs; streaming SSR and islands as ways to pay less. | `the-hydration-cost`, `streaming-ssr-and-islands` | ✅ |
| 17.3 | **Choosing a rendering strategy** | `choosing-a-rendering-strategy` | Concept | A decision guide by type of page. | — | ✅ |

### 18. Real user monitoring

_Collecting performance data from real visitors and finding out why it is slow._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 18.1 | **The web-vitals library** | `web-vitals-library` | How-to | Collecting LCP, CLS and INP from real visitors, with attribution data that says *why*. | `rum-with-web-vitals-library`, `debugging-with-attribution-data` | ✅ |
| 18.2 | **Field data segments** | `field-data-segments` | Concept | Splitting data by device, connection, country, page type; reading percentiles. | `segmenting-field-data` | ✅ |

### 19. Performance budgets

_Limits that keep a fast site fast as it grows._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 19.1 | **Performance budgets** | `performance-budgets` | Concept | Kinds of budget (metrics, sizes, counts) and realistic targets. | `performance-budget-types`, `setting-realistic-targets` | ✅ |
| 19.2 | **Budgets in CI** | `budgets-in-ci` | How-to | Failing a build on a regression (Lighthouse CI or bundle-size checks); owners and culture. | `enforcing-budgets-in-ci`, `preventing-performance-regressions`, `budget-governance-and-culture` | ✅ |

### 20. Performance audits

_A repeatable way to find, fix and prove performance problems._

| # | Lesson | Slug | Kind | Content | Aliases (old slugs) | Status |
|---|---|---|---|---|---|---|
| 20.1 | **The audit workflow** | `audit-workflow` | How-to | From field data to a ranked list of fixes, triaged by user impact. | `the-audit-workflow-overview`, `triage-by-user-impact` | ✅ |
| 20.2 | **Project: an audit report** | `project-audit-report` | Project | Full audit of the café site, fixes, and proving the gain with before/after numbers. | `verifying-and-measuring-gains` | ✅ |
