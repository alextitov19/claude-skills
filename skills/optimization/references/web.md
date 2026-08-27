# Web performance

React, Next.js, TanStack Query. Verified 2026-08-26 against Next 16.3.3, React 19.2,
`@tanstack/react-query` 5.102.6, `babel-plugin-react-compiler` 1.0.0, `web-vitals` 6.2.1.

**This is typically the weakest-instrumented area.** Across a 500-file sample of `package.json`s there was
exactly **one** bundle analyzer and **zero** performance budgets, Lighthouse configs, or `web-vitals`
installs. The one time frontend perf bit hard it was catastrophic and obvious — an FCP of 11
seconds, fixed reactively with `next/dynamic` on a chart library. Everything below is aimed at
finding those before they get that bad.

## Contents

- The metrics, and why they mostly don't apply to you
- Measuring, most trustworthy first
- Attributing a bad INP to actual code
- Bundle size
- React render performance
- Data fetching
- Images and fonts
- What NOT to optimize
- The three changes that fix most slowness

## The metrics, and why they mostly don't apply to you

Core Web Vitals are unchanged — three metrics, assessed at **p75**:

| Metric  | Good     | Poor     |
| ------- | -------- | -------- |
| **LCP** | ≤ 2.5 s  | > 4 s    |
| **INP** | ≤ 200 ms | > 500 ms |
| **CLS** | ≤ 0.1    | > 0.25   |

INP replaced FID in March 2024; FID is retired, though several tools still report it. There is no
fourth Core Web Vital.

⚠️ **For an app behind a login, CrUX field data will be thin or absent** — it samples opted-in
Chrome users on public URLs with sufficient traffic. A dashboard used by 200 people at three client
companies produces none, and PageSpeed Insights will silently fall back to a synthetic Lighthouse
run against your login screen. **Your own RUM is the only field data you will ever have.**

So measure four things CWV doesn't cover:

1. **Interaction latency on the top five actions** — save, filter, search, open modal, submit. Mark
   with `performance.mark`/`measure`, report p75. INP tells you the _worst_ interaction; this tells
   you whether the ones that matter are slow.
2. **Time-to-usable-data per route** — route change until the primary query has resolved and
   rendered. This is the number clients actually complain about and no standard metric captures it.
3. **API latency split server vs network** — via `Server-Timing` headers, which land in
   `PerformanceResourceTiming`.
4. **Long Animation Frames** with `blockingDuration` — the raw material for INP attribution.

**New and relevant:** soft navigations shipped unflagged in **Chrome 151**, so SPA route changes now
get their own LCP/CLS/INP. Use `web-vitals` v6 with `{ reportSoftNavs: true }` rather than
hand-rolling it. Note it isn't in CrUX yet — this is for your own RUM only.

## Measuring, most trustworthy first

**1. Your own RUM — ground truth.**

```ts
import { onLCP, onINP, onCLS, onTTFB } from "web-vitals/attribution";

const report = (metric) =>
  navigator.sendBeacon(
    "/api/vitals",
    JSON.stringify({
      name: metric.name,
      value: metric.value,
      rating: metric.rating,
      navigationURL: metric.navigationURL, // v6: correct URL for soft navs
      attribution: metric.attribution,
    }),
  );

onLCP(report, { reportSoftNavs: true });
onINP(report, { reportSoftNavs: true });
onCLS(report, { reportSoftNavs: true });
onTTFB(report);
```

**Use the attribution build.** It costs ~1.5 KB brotli over the standard one. Without it you get a
number; with it you get a cause. That is the entire difference between a metric and a fix.

**2. Vercel Speed Insights — worth the $10/project, with two caveats.** Genuine RUM, per-route p75,
geographic breakdown. But ⚠️ **its Real Experience Score still includes FID** and uses Lighthouse 10
scoring — read the individual INP/LCP/CLS numbers and ignore the headline score. And ⚠️ **data is
collected on hard navigations only**, which for a Next.js app means roughly the first page view of a
session. For an app where users click around for an hour after one load, that's a thin sample.

**3. Chrome DevTools Performance panel — the only place you fix INP.** Live Metrics shows your local
numbers beside CrUX field data, so you can see when your machine is lying to you. The Interactions
track draws each interaction with whiskers for input delay / processing / presentation, and flags
anything over 200 ms.

**React 19.2 emits its own Chrome trace tracks** — a Scheduler track (what React is working on, at
which priority, when it's blocked) and a Components track (which subtree is rendering or running
effects, with durations). This closes the old gap where the flame chart showed anonymous
`performWorkOnRoot` frames. On by default in dev on 19.2+.

**4. Lighthouse — use the diagnostics, never the score.** The performance score weights haven't
changed since Lighthouse 10: **TBT 30%**, LCP 25%, CLS 25%, FCP 10%, Speed Index 10%.

⚠️ **INP is not in the Lighthouse score at all.** TBT is the responsiveness proxy, and TBT is
measured on a cold synthetic load _with no user_. Your real problem — a 400 ms filter re-render on a
2,000-row table after ten minutes in the app — is structurally invisible to it. **Never give a
client a Lighthouse score as a goal.** Give them p75 LCP/INP/CLS from RUM.

## Attributing a bad INP to actual code

The highest-value workflow in this file. Three layers, in order.

**Layer 1 — which phase dominates?** INP splits into three, and the attribution build gives you all
three plus `interactionTarget` (a CSS selector):

- **Input delay** — the main thread was already busy when the user clicked. ⚠️ The culprit is
  _unrelated_ code: a third-party script, a hydration burst, a big JSON parse, an interval. **Fix
  that, not the handler.** Touching the handler here is the classic wasted day.
- **Processing** — your handler, state update, or render is slow. The React case.
- **Presentation delay** — your callback was fast but the resulting render is expensive: huge DOM,
  layout thrashing, a giant list reconciling.

**Layer 2 — LoAF names the function.** Every script contributing >5 ms to a long frame appears in
`entry.scripts[]` with `sourceURL`, `sourceFunctionName`, and `sourceCharPosition` — with source
maps, a line number. Plus `forcedStyleAndLayoutDuration`, which is layout thrashing measured
directly.

```js
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.blockingDuration > 0) {
      for (const s of entry.scripts) {
        console.log(
          s.sourceURL,
          s.sourceFunctionName,
          s.sourceCharPosition,
          s.duration,
        );
      }
    }
  }
}).observe({ type: "long-animation-frame", buffered: true });
```

`web-vitals` already correlates LoAF with the interaction and exposes **`longestScript`** — usually
the answer outright. ⚠️ **Chrome/Edge 123+ only.** Fine for diagnosis; it means a Safari-specific
problem is invisible.

**Layer 3 — reproduce with 4–6× CPU throttling** (unthrottled on an M-series Mac, nothing is slow),
then read the React Scheduler and Components tracks in the same trace.

⚠️ **Skipping straight to DevTools is how people spend a day optimizing an interaction no user ever
touches.** RUM says which interaction; LoAF says which function; DevTools says why.

## Bundle size

**See what's actually in there.** For Next 16.1+: `npx next experimental-analyze --output`. It's
wired into Turbopack's module graph so clicking a module shows its **full import chain** — which
answers "why is this in my client bundle?", the question the old analyzer never could.
`@next/bundle-analyzer` remains the fallback; `source-map-explorer` against the deployed `.js` +
`.map` is the tiebreaker because it measures what actually shipped.

**The usual offenders**, all of which show up repeatedly in real projects:

| Offender                                       | Fix                                                                                                                                                          |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Chart libraries (`recharts` — 8 projects here) | `next/dynamic` with `ssr: false`. Almost never above the fold.                                                                                               |
| `xlsx` / `exceljs` (~500 KB+)                  | **Dynamic `import()` inside the click handler.** Often cuts 300 KB alone.                                                                                    |
| `jspdf` + `html2canvas`                        | Same — import on use.                                                                                                                                        |
| Full `lodash` (still in 3 projects)            | Native first (`structuredClone`, `Object.groupBy`), then `lodash-es` per-method. `import _ from 'lodash'` ships everything and does not tree-shake.          |
| Barrel-imported icon libraries                 | Named imports + `optimizePackageImports`.                                                                                                                    |
| `moment`                                       | `date-fns` or `dayjs`. ⚠️ **Not `Temporal` yet** — MDN says it "does not work in some of the most widely-used browsers," and the polyfill defeats the point. |
| Syntax highlighters, markdown, PDF renderers   | Move to a **Server Component**.                                                                                                                              |

**The Server Component trick is underused.** A `'use client'` component using `prism-react-renderer`
ships the entire tokenizer to produce a static `<code>` block; the same thing in a Server Component
with `shiki` ships **zero bytes**. Any library whose job is data → markup, with no browser API and no
interaction, belongs on the server.

**What breaks tree-shaking:** a missing `sideEffects: false` in the dependency · CommonJS (needs
static ESM) · **barrel files, including your own** `components/index.ts` · `import * as X`.

**A budget worth adopting**, since there currently isn't one anywhere:

- **< 200 KB gzipped** first-load JS for the shell and login route.
- **< 350 KB gzipped** for the heaviest authenticated route.
- **Hard fail above 500 KB.**
- ⚠️ **Track the delta, not just the ceiling.** A PR adding > 30 KB gzipped should say why. The real
  failure mode is 5 KB per PR over eight months, which no absolute ceiling catches until it's too
  late. Next prints first-load JS per route at build time, so this is free to check.

**Don't dynamic-import something that renders immediately above the fold** — you've converted a
bundle cost into a waterfall (chunk request, _then_ data request), which is worse.

## React render performance

⚠️ **The React Compiler is stable — this changes the default advice.** v1.0 shipped October 2025,
and in Next 16 `reactCompiler` is a **top-level, non-experimental** config key:

```ts
// next.config.ts
const nextConfig: NextConfig = { reactCompiler: true };
```

React's docs are direct: _"When you enable React Compiler, you typically don't need `React.memo`
anymore"_, and its automatic memoization _"will be as precise, or moreso, than what you may have
written."_ `useMemo`/`useCallback` remain as escape hatches for precise control.

**DEFAULT: turn it on and stop hand-memoizing.** On an older codebase, adopt incrementally with
`compilationMode: 'annotation'` plus `'use memo'` per file, and run the compiler's ESLint rule first
— the violation count is an honest estimate of the Rules-of-React debt.

**This is not hypothetical.** One real project carried **1,486** `useMemo`/`useCallback`/
`React.memo` call sites. That is not optimization, it's scar tissue from fighting re-renders by
hand — and it's exactly what the compiler removes the need for.

**`React.memo` does nothing** when props are new objects or inline functions each render — React's
docs call it _"completely useless"_ in that case. `<Memoized onClick={() => x()} config={{a:1}} />`
is memo with the benefit removed.

**Prefer reducing prop churn over memoizing:**

1. **Accept JSX as `children`** so React knows that subtree needn't re-render when the wrapper's
   state changes. The single most underused technique in React.
2. **Keep state local** — don't lift it higher than needed.
3. **Avoid unnecessary Effects.** React's docs: _"most performance problems come from Effect
   chains."_

**Profiler workflow:** turn on "Record why each component rendered" (without it you learn what was
slow, not why it ran) · use "Highlight updates" during normal use first, since a screen that flashes
entirely on each keystroke tells you in five seconds what a profile takes ten minutes to show · read
the **ranked** chart before the flame chart · ⚠️ **profile a production build**, throttled — dev-mode
React is 2–5× slower for reasons that don't exist in production, and profiling it produces
confident, wrong conclusions.

**Virtualization threshold is DOM nodes, not rows** — roughly **1,500–2,000 elements in one scroll
container**. A 500-row table of plain cells: don't. A 200-row table where each row has an avatar,
three badges, a dropdown and a tooltip: that's ~5,000 nodes, do. Anything that grows unbounded from
user data: virtualize from day one, because "we only have 80 records" describes the demo data, not
the client's tenant. Use `@tanstack/react-virtual`. ⚠️ It breaks Ctrl+F, native print, and sticky
headers, and you own `aria-rowcount` yourself — if the list is bounded at 300 rows, **paginate
instead**.

**Context re-render storms:** every consumer re-renders when the provider's `value` _identity_
changes, regardless of which field it reads. Split contexts **by change frequency, not by domain**
(`user`/`permissions` separate from `sidebarOpen`), split state from dispatch (dispatch is stable, so
dispatch-only consumers never re-render), and **keep server data out of context** — it belongs in
TanStack Query, which already has per-component subscription granularity.

## Data fetching

⚠️ **`staleTime` defaults to 0, and this is the single most impactful misconfiguration in the
stack.** It means every mount of every query refetches, plus every window focus, plus every
reconnect. On a dashboard where the user alt-tabs to Slack forty times an hour, that's forty refetch
storms. It is _the_ reason TanStack Query apps feel like they're constantly reloading.

TanStack Query is in ~15 projects here, so this applies almost everywhere:

```ts
new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60_000,
      gcTime: 5 * 60_000,
      refetchOnWindowFocus: false,
      retry: 2,
    },
  },
});
```

Then per query by volatility: reference data (countries, plan tiers) `Infinity` · permissions and
org settings `30 * 60_000` · lists the user edits `60_000` · dashboard aggregates `5 * 60_000` ·
genuinely live data `0` plus socket invalidation.

**`refetchOnWindowFocus: false` is a deliberate deviation** from the library default. That default
suits consumer apps where staleness is invisible; in a client-facing business app it produces
spinners over data the user was just reading, and your mutations already invalidate the right keys.
Keep it `true` on the few queries where freshness genuinely matters.

**`gcTime` must be ≥ `staleTime`** or the cache never helped. Raise `gcTime` when users bounce
between two routes — it makes the return trip instant with no request at all.

**Pagination: `keepPreviousData` is now a function**, not a boolean:

```tsx
const { data, isPlaceholderData } = useQuery({
  queryKey: ["projects", page],
  queryFn: () => fetchProjects(page),
  placeholderData: keepPreviousData,
});
```

Without it, each page change unmounts the table, collapses the container, and remounts — a visible
flash, a CLS contribution, and a lost scroll position.

**Waterfalls, and how to spot them.** Open the Network tab, filter to fetch/XHR, and **look for a
staircase**. Thirty seconds of that finds problems no amount of React profiling will. The five
kinds: a dependent query with `enabled` (fix: one endpoint returning the joined shape) · a nested
component fetching only after the parent renders (fix: hoist the query to the parent — the child
still calls `useQuery` with the same key and gets a cache hit, no prop drilling) · separate
`useSuspenseQuery` calls, which serialize (fix: `useSuspenseQueries`) · a code-split chunk that must
download before its query starts · SSR hydration.

**Prefetch on hover, not on mount** — `queryClient.prefetchQuery` in `onMouseEnter` buys 200–300 ms
free and costs nothing when the user doesn't click.

**Server Components help** when the work is library-heavy and produces static markup, when data is
needed for first paint with no interactivity, or when you're removing a client round trip. **They add
complexity without payoff** when data is user-specific and mutates constantly, when the component is
interactive anyway, or when you need optimistic updates, polling, or socket invalidation. Don't try
to make RSC replace TanStack Query — the projects that go badly are the ones that pick one.

## Images and fonts

**Three Next 16 changes that will bite:**

- ⚠️ **`priority` is deprecated in favour of `preload`.** But Next's own guidance is to prefer
  `loading="eager"` or `fetchPriority="high"` in most cases, and use `preload` only when the image is
  unambiguously _the_ LCP element.
- ⚠️ **`qualities` is now an enforced allowlist defaulting to `[75]`.** A `quality={90}` prop
  silently coerces to 75 unless you add it to the config.
- ⚠️ **`formats` defaults to WebP only** — AVIF is opt-in. Enabling both roughly doubles optimized
  image storage, since each is cached separately.

**`sizes` is the most-skipped prop and it costs real bytes.** Without it the browser assumes `100vw`
and downloads a viewport-width image for a 40px avatar. It also changes `srcset` generation. Set it
on anything not full-bleed.

**Layout shift comes from missing dimensions**: `width`/`height` are the _intrinsic_ size, used
solely to reserve the box before bytes arrive. They do not set rendered size — CSS does. Omit them
and the box is 0-height until load, then jumps.

**Fonts: `next/font` already self-hosts.** Files are downloaded at build time and served with your
static assets — _"no requests are sent to Google by the browser"_ — so you get the catalogue with
self-hosting's performance and privacy properties, which matters for EU clients. `display` already
defaults to `swap`, and **`adjustFontFallback` defaults to true**, computing a size-adjusted fallback
that is why `next/font` produces near-zero font CLS where a hand-rolled `@font-face` produces a
visible reflow. Use variable fonts, and ⚠️ **load each font once in a shared module** — every call to
the loader creates a separate hosted instance, so calling `Inter()` in three files ships three
copies.

## What NOT to optimize

1. **Anything you haven't measured.** If you can't name the p75 before and after, you're rearranging.
2. **`useMemo`/`useCallback` by reflex.** With the compiler on they do nothing it wasn't already
   doing better, and each costs a dependency array to keep correct.
3. **`React.memo` on components with new-object props.** Docs: "completely useless." The most common
   wasted optimization in React, and it feels productive.
4. **Re-renders that aren't slow.** 60 renders per second is fine at 0.2 ms each. React re-renders
   are cheap; **DOM mutation and layout** are expensive. Chasing render counts without checking
   commit duration is a popular way to spend a week for 0 ms.
5. **The Lighthouse score.** 78 → 94 by deferring a script nobody was blocked on changes nothing.
6. **Micro-optimizing JS.** `for` vs `.map`, `??` vs `||`. Noise at any scale you will operate at,
   next to the 400 KB chart library imported at the top of the file.
7. **Shaving 3 KB while a query waterfalls.** Bundle cost is paid once per session; a waterfall is
   paid every navigation.
8. ⚠️ **Optimizing the frontend before checking the backend.** Half of "the React app is slow" is a
   900 ms endpoint. **Check `Server-Timing` before opening the Profiler.** This is the most common
   misdiagnosis in the category.
9. **A screen nobody uses.** Ask which screen is slow. It's almost always one, and usually the one
   with the big table.

## The three changes that fix most slowness

**1. Set `staleTime` and turn off `refetchOnWindowFocus`.** Ten lines, zero risk, no refactor. Makes
repeat navigation feel instant and cuts backend load by a large multiple. Do it first on every
project.

**2. Kill the top three bundle offenders.** Run the analyzer, handle the top three — it is nearly
always a chart library, an export library, and a barrel import. `next/dynamic` for interaction-gated,
Server Component for data-to-markup, `optimizePackageImports` for barrels. Routinely removes 200–400
KB gzipped in an afternoon.

**3. Turn on the React Compiler.** Fixes the whole "this re-renders too much" category without
auditing a single dependency array, and removes the ongoing manual-memoization tax from every future
PR.

**The honourable mention that is often the actual answer:** before any of the above, open the Network
tab, look for a staircase, and check `Server-Timing`. If one endpoint takes 900 ms, none of the three
will make the app feel fast.
