# Stack: React web

One default per job. Deviating is allowed but must be a stated decision, not drift.
Versions verified 2026-08-26 against npm and vendor docs. Re-check with context7 before
pinning in a new repo.

## Contents

- Foundation
- Framework decision
- Chat and AI interfaces
- Data and state
- UI and interaction
- Content and media
- Agency reuse: presets and registries
- Traps

## Foundation

| Layer        | Default                               | Notes                                                              |
| ------------ | ------------------------------------- | ------------------------------------------------------------------ |
| Primitives   | **shadcn/ui (CLI v4) on Base UI**     | You own the source — that's what stops every client looking alike. |
| Styling      | **Tailwind v4.3**, CSS-first `@theme` | No `tailwind.config.js`. Tokens are CSS custom properties.         |
| Language     | TypeScript, strict                    |                                                                    |
| Server state | TanStack Query v5                     | House standard. See the deprecation note below.                    |
| Validation   | **Zod 4.4**                           | Zod 3 is officially EOL.                                           |
| API types    | `openapi-typescript` from the Go spec | See `~/.claude/templates/react/README.md`.                         |

Install `@base-ui/react` — **not** `@base-ui-components/react`, which is a dead package
name frozen at an RC that will never be fixed. Any tutorial or model output using the old
scope installs the wrong thing. Base UI hit 1.0 in Dec 2025 and became shadcn's default in
July 2026; it comes from the people who built Radix, Floating UI, and MUI.

**Radix is not abandoned** — 69 releases since Feb 2026. Leave existing Radix apps alone;
migrating a working app is unbillable churn. Opt a new project into Radix deliberately with
`shadcn init -b radix`.

Other primitives: **React Aria Components** only when a contract carries a hard WCAG/VPAT
clause, or for genuinely hard widgets (async combobox with i18n, date pickers). **Ark UI**
only for Vue/Solid parity. **Avoid Headless UI** for new work.

### Building a custom interactive component

**Native semantics before ARIA**, always. When a pattern is genuinely custom, copy the
behavior of Base UI, React Aria, or Radix — **not the W3C APG example**. The APG demonstrates
what ARIA _can_ do in an idealized context; it is not tested against real screen readers and
mobile the way those libraries are. The three patterns most often cargo-culted from it into
broken UIs: `role="menu"` for site nav, `role="tab"` for anything that isn't a real tabbed
panel, and the APG combobox keyboard model.

## Framework decision

Do not default to Next.js. Decide by surface:

| Surface                                             | Pick                                   | Why                                                                                                                                                                             |
| --------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Authenticated dashboard / internal tool on a Go API | **Vite + React SPA + TanStack Router** | Server Components buy nothing here — no SEO, no first-paint win — and the typed OpenAPI client already solves data fetching. Static assets to a CDN, no Node runtime to deploy. |
| Marketing, docs, e-commerce, anything SEO           | **Next.js 16, App Router**             | Cache Components + PPR: a static shell with dynamic holes streamed in. Turbopack is the default bundler.                                                                        |
| Existing Remix / CRA migration                      | **React Router v8**                    | The continuity path.                                                                                                                                                            |
| Client wants full-stack typed everything            | TanStack Start                         | Good typed routing, but 1.0 landed early 2026 — not for a fixed-bid deliverable.                                                                                                |

**React Router v6 and Remix v2 are End of Life**, no security patches. Raise this on any
legacy engagement; it's client-facing risk, not just tech debt.

**React 19 patterns** that replace older code: `useActionState` + form Actions,
`useOptimistic`, `use()`, `ref` as a plain prop. **React Compiler** is GA but ships off in
Next 16 — turn it on, pair with `eslint-plugin-react-hooks` v7 (it absorbed the compiler
lint rules, making `eslint --format json` the cheapest perf signal available), measure the
build, and only delete manual memoization after profiling.

**`<ViewTransition>` is Canary-only** and pins you to a canary build. Never in a fixed-bid
deliverable.

## Chat and AI interfaces

**This is a four-layer stack, not one library.** Use the same one on every project so chat
surfaces are interchangeable between clients.

| Layer                       | Default                                                                                                                                                                                                                                                                                                           |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Transport, streaming, tools | **AI SDK 7** (`ai`, `@ai-sdk/react`, Apache-2.0). Adds `ToolLoopAgent` with typed tool contexts, **tool-call approvals for human-in-the-loop**, and durable `WorkflowAgent` execution that survives restarts. Vercel maintains v5 and v6 dist-tags, so upgrades aren't forced; `npx @ai-sdk/codemod v7` migrates. |
| Markdown and code blocks    | **Streamdown** — the piece everyone skips and the highest-leverage single addition. It parses **incomplete** markdown, so a streaming response doesn't flicker between broken states. Ships Shiki highlighting with copy/download, KaTeX, Mermaid, and origin-blocking for images.                                |
| Chat shell                  | **shadcn/ui chat components** (June 2026): `MessageScroller`, `Message`, `Bubble`, `Attachment`. Ships for both Radix and Base UI. `MessageScroller` solves anchored turns, streamed replies, and thread restoration — the scroll problem that eats a week if you roll your own.                                  |
| AI-specific chrome          | **AI Elements** via the registry: reasoning blocks, tool-call display, citations, suggestions, branches, prompt input.                                                                                                                                                                                            |

**Treat AI Elements as a component quarry, not a dependency.** Its npm package has been
quiet since March 2026, but the components are copy-in registry source you own outright, so
the staleness barely matters. Vercel's own position: the shadcn chat components don't
replace AI Elements.

**Runner-up: assistant-ui**, when the client wants thread management, a history sidebar, and
generative UI batteries-included, or when the backend is LangGraph/AG-UI rather than yours.
Fastest path to a finished-feeling assistant panel. The caveat is a maintenance one specific
to agency work: it is a _runtime dependency_ still pre-1.0 after two years, across fourteen
breaking minor lines. Components you own beat a 0.x dep you'll be asked to patch in 2028.
Its Cloud tier only buys persistence — with a Go backend you already have a database, so
persist threads yourself rather than putting a cloud dependency in a client deliverable.

**CopilotKit** only when the agent backend is Python and speaks AG-UI. **Stream Chat** only
for human-to-human messaging (presence, moderation, read receipts) — it's proprietary and
metered, and it's the wrong tool for an AI assistant. **`@llamaindex/chat-ui` is a year
stale — don't.** **`react-markdown` was never built for streaming**; Streamdown ships a
migration guide from it.

**What makes a chat UI feel finished** — check these before calling one done:

- Streaming tokens render incrementally without layout shift; the scroll container sticks to
  the bottom only when the user was already at the bottom.
- Markdown and code blocks render with syntax highlighting and a copy button.
- Tool calls and results are visible, collapsible, and clearly not user content.
- Stop and regenerate controls; errors recover in place rather than killing the thread.
- Message list virtualized past ~50 messages (TanStack Virtual's `anchorTo: 'end'` +
  `followOnAppend` gives native sticky-to-bottom, with `scrollToEnd()` for jump-to-latest).
- Composer: Enter sends, Shift+Enter newlines, paste of images and files handled, send stays
  enabled until the request starts.
- Empty state teaches what the assistant can do. Never a blank panel.

## Data and state

| Job            | Default                                      | Notes                                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Data tables    | **TanStack Table v9**                        | Stable Aug 2026. Rewritten on TanStack Store with opt-in `tableFeatures()`; ~90% memory cut (100k×8 rows: 272 MB → 27 MB). v8 is frozen. AG Grid Enterprise only for pivot / master-detail / Excel export. **MUI Community DataGrid caps pagination at 100 rows/page** — that's the real MIT ceiling.                                                                                                                    |
| Forms          | **react-hook-form + `zodResolver`**          | 7 open issues on 60M weekly downloads — the best triage signal in the ecosystem, though bus factor 1. **Don't wait for v8** (prerelease since 2022, no ETA). Write v8-ward: avoid the `watch` callback, prefer `replace()` over `setValue` on field arrays. `@hookform/resolvers` is still required.                                                                                                                     |
| Validation     | **Zod 4.4**                                  | 14.7x faster string parse and **100x fewer tsc instantiations** — the sleeper win on large schema files. Migrate file-by-file via the `zod/v3` and `zod/v4` subpaths. Standard Schema now has an `openapi-3.0` target, useful for round-tripping Go specs.                                                                                                                                                               |
| Server state   | **TanStack Query v5**                        | ⚠️ **`fetchQuery`, `prefetchQuery`, and `ensureQueryData` are deprecated** and slated for removal — use `queryClient.query()` / `.infiniteQuery()`. Every SSR tutorial online is already stale. Codify the `queryOptions()` factory, `staleTime: 'static'`, variables-based optimistic updates (the team prefers these over `onMutate`/rollback), and all 8 eslint-plugin-query rules. There is no React v6 in progress. |
| Client state   | **Zustand — only when the rule below fires** | **v5 trap: a selector returning a new reference causes infinite render loops.** `useShallow` is the fix; make it a review checklist item.                                                                                                                                                                                                                                                                                |
| Virtualization | **TanStack Virtual**                         | Mandatory over ~50 rows. `measureElement` needs `data-index` on the measured node, and a wrapper with `margin` measures wrong — use `gap`/`padding`.                                                                                                                                                                                                                                                                     |

**Client-state decision ladder — stop at the first line that fits:**

1. URL behind it → TanStack Query, never a store.
2. Form state → react-hook-form.
3. One component → `useState`.
4. Subtree changing rarely (theme, locale, user) → Context.
5. Shared across unrelated subtrees **and** changes often → Zustand.
6. Dense derived-atom graph → Jotai.
7. Illegal state transitions → XState 5 (not 6, it's an authoring rewrite).
8. Existing Redux → RTK. Never start new.

**Shipping a CRUD app with zero client-state libraries is the correct and common outcome.**
And never copy server data into a client store — two sources of truth is the single most
common production bug in this stack.

## UI and interaction

| Job                 | Default                                         | Notes                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Animation           | **Motion**                                      | Package is `motion`, import `motion/react`. Motion 13 dropped `@emotion/is-prop-valid`, which breaks styled-components/Emotion users. Core stays MIT.                                                                                                                                                                                                                                       |
| Toasts              | **Sonner**                                      | On a Base UI project, shadcn's toast now wraps Base UI's own — prefer that over adding a dep. react-hot-toast has gone quiet.                                                                                                                                                                                                                                                               |
| Command palette     | **Base UI Combobox/Autocomplete**               | ⚠️ **Not cmdk.** No release in 17 months, repo transferred, and it still depends on Radix Dialog — so shipping shadcn's Command on a Base UI project **silently drags Radix back into the bundle**. Audit with `npm ls @radix-ui/react-dialog`.                                                                                                                                             |
| Dialogs / drawers   | **Base UI Dialog + Drawer**                     | ⚠️ **Vaul is effectively done** (last published Dec 2024). shadcn's Drawer already switched to Base UI.                                                                                                                                                                                                                                                                                     |
| Tooltips / popovers | **Base UI** (wraps Floating UI)                 | CSS anchor positioning is Baseline 2026 but gives you position only — not focus management, dismissal, or ARIA.                                                                                                                                                                                                                                                                             |
| Drag & drop         | **pragmatic-drag-and-drop**                     | ⚠️ **Flipped from dnd-kit.** dnd-kit core and sortable last published Dec 2024, the React rewrite is 0.5.0 with no stability commitment, and the maintainer's "is core still production-ready?" thread has sat unanswered since Nov 2025. Pragmatic is Atlassian-maintained and current. **Exception:** sortable lists need more assembly in pragmatic — reach for dnd-kit there knowingly. |
| Charts              | **shadcn/ui charts on Recharts**                | Tokenized `--chart-1..5` palette, dark mode, you own the code. ⚠️ **Recharts' perf trap is structural** — one DOM node per mark, so 20k scatter points is 60k DOM nodes. Fine to ~5–10k; always `dot={false}` and bring your own downsampling. Use ECharts directly above that.                                                                                                             |
| Icons               | **Lucide**, or **Phosphor** to not look default | ⚠️ **Lucide left 0.x — it's 1.x now**, so any `^0.5xx.0` range will never resolve to current. Lucide is best-maintained _and_ the strongest "AI built this" tell; Phosphor's six weights are the cheapest way to look intentional. Avoid Radix Icons and Heroicons (stale, read as stock Tailwind).                                                                                         |

## Content and media

| Job         | Default                                                           | Notes                                                                                                                                                                                                                                                                                                                                                    |
| ----------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rich text   | **Tiptap**                                                        | The rug-pull reputation is out of date: core is MIT and ten formerly-Pro extensions were re-licensed **back** to MIT. The paywall moved to the hosted Platform, which an admin-panel WYSIWYG needs none of. Collaboration is MIT too — self-host Hocuspocus + Yjs next to the Go API. Note `@udecode/plate` is deprecated; the package is now `platejs`. |
| File upload | **react-dropzone + presigned S3 from Go**                         | It's a dropzone, not an uploader, and that's correct: Go issues a presigned PUT, the browser talks straight to S3/R2/GCS. Uppy only for resumable/tus, webcam/Drive sources, or >5GB. **Avoid uploadthing** — stale, single-vendor storage, and its router assumes a backend that isn't Go.                                                              |
| Date/time   | **date-fns + `@date-fns/tz`**                                     | **Temporal is ES2026 and unflagged in Node 26, but Safari still hasn't shipped it (~69%)** — not a browser-bundle decision yet; fine server-side. Pickers: react-day-picker (what shadcn's Calendar wraps, free with the design system). ⚠️ **MUI X date/time _range_ pickers are Pro-only** — easy to import casually.                                  |
| Maps        | **MapLibre GL JS** via `react-map-gl/maplibre`                    | Community-governed, no vendor account; pair with Protomaps/Stadia/MapTiler or self-hosted PMTiles. **Mapbox GL JS v2+ is proprietary and bills per map load.** ⚠️ **`react-leaflet` is Hippocratic-2.1, not OSI-approved** — many enterprise OSS policies auto-reject it.                                                                                |
| PDF         | View **react-pdf**; **generate server-side in Go**                | ⚠️ `@react-pdf-viewer` is archived and was never free. `pdf-lib` hasn't shipped since 2021 — use the `@cantoo/pdf-lib` fork. Annotations/forms/e-sign at scale means a paid SDK; price it into the SOW.                                                                                                                                                  |
| Export      | **CSV first, always** (papaparse)                                 | If real .xlsx is required, generate in Go (excelize) or use `write-excel-file` in the browser. See the `xlsx` trap below.                                                                                                                                                                                                                                |
| Auth UI     | **Your own forms** — RHF + zod + shadcn, httpOnly cookie sessions | When Go owns identity there is no auth UI library to buy; it's five forms, and every hosted SDK fights your session model. better-auth is production-ready but is a TypeScript auth _server_ — only with a Node BFF, never two sources of truth alongside Go. `@supabase/auth-ui-react` is dead.                                                         |
| Payments    | **Stripe Checkout Sessions, `ui_mode: 'embedded'`**               | Stripe consolidated in 2026: Checkout Sessions is now the single API with three UI modes, and raw PaymentIntents is the opt-out rather than the default. Embedded keeps the user on the client's domain while Stripe absorbs PCI scope. Confirm server-side in Go; the webhook is the source of truth. Pairs with the `stripe-best-practices` skill.     |
| i18n        | Vite SPA → **react-i18next**. Next App Router → **next-intl**     | Split by framework. next-intl resolves in Server Components with no hydration cost; react-i18next there means fighting RSC.                                                                                                                                                                                                                              |
| Email       | **react-email**, sent from Go                                     | Render to HTML at build time and commit it. Don't stand up a Node service just to send email. Keep the send behind a Go interface so Resend→SES is a one-file change.                                                                                                                                                                                    |

## Agency reuse: presets and registries

What makes the stack compound across clients instead of restarting each time.

- **Presets** pack a whole design system config — colors, theme, fonts, radius, icon library
  — into one shareable string. One preset per client.
- **Namespaced registries** let `@agency/<component>` resolve to a private registry, so
  shared components are installed rather than copy-pasted.
- The reusable per-client artifact is a **preset string + a `DESIGN.md`**, versioned
  together. Build that pair once per client and reuse it on every surface.

Useful flags: `--dry-run`, `--diff`, `--view`. `shadcn add <component> --diff` is the closest
thing to a "has someone forked the design system?" check.

## Traps

**Supply chain**

- ⚠️ **`echarts-for-react@3.0.7` — check lockfiles now.** Published during the May 2026 AntV
  compromise, carrying a malicious `optionalDependencies` pointer and a token-harvesting
  preinstall hook. The sibling bad versions were unpublished; **3.0.7 is still live**, and
  **no GHSA advisory exists, so `npm audit` will not catch it.** Use `echarts` directly
  regardless — the wrapper is barely maintained and types `EChartsOption` as `any`.
- ⚠️ **`npm i xlsx` installs a known-vulnerable, unpatchable package** frozen since 2022 with
  an open CVE. SheetJS left npm and ships fixes only from its own CDN. Fails client security
  review.

**Licensing**

- **`react-leaflet`** — Hippocratic-2.1, not OSI-approved. Ban it; use MapLibre.
- **BlockNote's `@blocknote/xl-*`** — `GPL-3.0 OR PROPRIETARY`. Core is MPL and safe, but one
  `xl-ai` import either GPLs the client's product or requires a paid licence scoped to one
  application. The easiest accidental license breach on this list.
- **`@virtuoso.dev/message-list`** — commercial, with a trial that expires _silently_. Works
  locally, stops rendering in production a month later. `react-virtuoso` itself is MIT and fine.
- **GSAP** — free but not OSI, and it forbids use inside any no-code visual animation builder
  that competes with Webflow. If the deliverable is a page-builder, that's a legal blocker.
- **Seat-based creep to put in the SOW or not import:** Tiptap dev seats, MUI X Pro,
  Clerk add-ons. **Don't quote a client a flat AG Grid per-dev price for a product they
  sub-license onward** — the deployment-licence question is genuinely unresolved publicly;
  get it in writing.

**Zombies that look alive**

- **Tremor** was acquired by Vercel and its paid blocks released free — then abandoned in
  place. Still declares React 18 only, pins Recharts v2, no deprecation banner, 1.5M
  downloads a month. **Harvest the CSS, not the dependency.**
- Stale but first in search results, and heavily represented in model training data: cmdk,
  Vaul, dnd-kit core, `@llamaindex/chat-ui`, react-markdown, react-hot-toast, Radix Icons,
  Heroicons, uploadthing, pdf-lib, exceljs, react-dnd, react-beautiful-dnd.
- **react-chartjs-2 registers charts in dev but not in production builds** — an app that
  crashes only in prod, open and unanswered since April 2026.

**Tailwind v4 migration edges**

- `bg-gradient-to-*` → `bg-linear-to-*`.
- ⚠️ **shadcn CSS variables silently stop working without an `@theme inline` block** — the
  variable exists, Tailwind just doesn't know it's a color.
- Content detection doesn't cross package boundaries in a monorepo; needs explicit `@source`.
- v3 plugins using `addUtilities()` / `theme()` need rewriting. The upgrade tool covers ~80%.

**Generic by default**

shadcn defaults + Lucide + `zinc`/`indigo` + `rounded-lg` **reads as generated on sight.**
The cheapest genuine differentiators are the icon set, a real type pairing, and radius and
spacing that aren't the scaffold default. Chart tells worth overriding: Nivo's peach/coral
palette with hardcoded dark-mode-blind fills, and ECharts still shipping a CJK font default.
Chart.js's JS-config model **cannot respond to a CSS theme switch at all.**

**Don't wait for the majors:** react-hook-form v8, TanStack Form v2, Jotai v3, XState v6 are
all alpha or beta.
