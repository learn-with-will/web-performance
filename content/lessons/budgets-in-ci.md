---
slug: budgets-in-ci
title: "Budgets in CI"
topic: budgets
kind: task
summary: "Check performance budgets automatically on every change: a size check script, size-limit, and Lighthouse CI assertions, plus who owns the result."
goal: "Fail a build that breaks a size budget, add Lighthouse CI assertions, and keep budgets owned and up to date."
requires: [performance-budgets]
aliases: [enforcing-budgets-in-ci, preventing-performance-regressions, budget-governance-and-culture]
api: ["size-limit", "lhci autorun", "lighthouserc.js"]
tags: [budgets, ci, lighthouse-ci, regressions]
related: [performance-budgets, bundle-size, lab-data-and-lighthouse]
---
## Why you need it

> **Key idea:** a budget checked **by a person** is checked **sometimes**; one checked by CI is checked
> **every time**.

Lesson 19.1 set the café's budgets. Now they need to be enforced where changes happen: in **CI**
(continuous integration), the automated checks that run on every pull request before it can be merged.
A change that breaks a budget then fails like a broken test, while the author still remembers what they
changed.

## Try it

The simplest possible size check is a small script. This one compresses each listed file with Brotli
(as a server would, lesson 14.1) and compares it with its budget:

```json
// budget.json
{
  "dist/app.js": 10,
  "dist/vendor.js": 50
}
```

```javascript
// check-budget.mjs
import { readFileSync } from 'node:fs';
import { brotliCompressSync } from 'node:zlib';

const budget = JSON.parse(readFileSync('budget.json', 'utf8'));
let failed = false;

for (const [file, limitKb] of Object.entries(budget)) {
  const kb = brotliCompressSync(readFileSync(file)).length / 1024;
  const ok = kb <= limitKb;
  console.log(`${ok ? 'ok  ' : 'FAIL'} ${file}: ${kb.toFixed(1)} KB (budget ${limitKb} KB)`);
  if (!ok) failed = true;
}

process.exit(failed ? 1 : 0);
```

Run with a deliberately oversized `vendor.js`, it printed:

```text
ok   dist/app.js: 0.1 KB (budget 10 KB)
FAIL dist/vendor.js: 59.7 KB (budget 50 KB)
```

and exited with code 1. A non-zero exit code is what makes a CI step fail, so adding
`node check-budget.mjs` after the build step is enough to block an oversized bundle.

## size-limit

> **Key idea:** **size-limit** is a ready-made version of that check.

The **size-limit** tool does the same with more options. Its README describes a configuration in
`package.json`:

```json
// package.json (part)
{
  "scripts": { "size": "npm run build && size-limit" },
  "size-limit": [
    { "path": "dist/app-*.js", "limit": "100 kB" }
  ]
}
```

It measures compressed size (Brotli by default), can also estimate the time to run the code on a slow
device, and its GitHub Action comments the size change on each pull request. Its README suggests setting
the limit about 25 % above the current size.

## Lighthouse CI

> **Key idea:** **Lighthouse CI** runs Lighthouse on every change and **asserts** on the result.

Size budgets catch growth in files; Lighthouse CI catches problems in the loaded page. It runs Lighthouse
several times on your built pages (three by default) and checks the results against **assertions**:

```javascript
// lighthouserc.js
module.exports = {
  ci: {
    collect: { staticDistDir: './dist' },   // serves dist/ and tests its HTML pages
    assert: {
      assertions: {
        'categories:performance': ['error', { minScore: 0.9 }],
        'largest-contentful-paint': ['warn', { maxNumericValue: 2500 }],
        'cumulative-layout-shift': ['error', { maxNumericValue: 0.1 }],
      },
    },
  },
};
```

In CI, `npm install -g @lhci/cli` and `lhci autorun` collect, assert and upload in one step. `error`
fails the build; `warn` only reports. Because Lighthouse results vary between runs (lesson 5.2), several
runs and slightly generous limits avoid failures caused by noise.

## Owning the budgets

> **Key idea:** a failing check needs **an owner** and a **process**.

Tools only say "over budget". The team needs to agree what happens next:

- **Who decides** when a budget may be raised: often the person responsible for the page, with a
  written reason.
- **Where budgets live**: in the repository, next to the code, so changing them shows up in review.
- **When to review them**: tighten them after an optimisation, so the gain is locked in.
- **Field data still decides.** CI checks the lab; keep watching RUM (lesson 18.1) for what CI can't see,
  such as slow interactions and real devices.

> **You might think:** once CI checks budgets, the site can't get slower.
>
> **Actually:** CI sees only what it measures. Third-party scripts added through a tag manager, slow
> servers and real visitors' devices can still make the field worse. Keep RUM running.

## Common mistakes

- **Budgets that only warn.** Warnings get ignored; make the important ones fail the build.
- **Measuring uncompressed sizes.** Visitors download compressed bytes; budget what they get.
- **A single Lighthouse run with a tight limit.** Normal variation fails the build; use several runs.
- **Raising a budget without a reason.** Record why in the change, so it can be revisited.

## Recap

- CI checks run on every change, so budgets are enforced while the change is fresh.
- A small script that compresses files and exits with code 1 is enough for size budgets.
- size-limit offers the same with configuration in `package.json` and pull request comments.
- Lighthouse CI runs Lighthouse several times and checks assertions such as `minScore` and
  `maxNumericValue`.
- Budgets need an owner, a place in the repository, and field data to confirm them.

**The café's speed is now protected on every change.** Next, chapter 20 brings everything together in a
full performance audit.
