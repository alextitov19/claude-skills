# Frontend catalog

Client-visible additions for React + TypeScript (Next, Tailwind, shadcn/ui, TanStack Query) and
Expo. Versions verified 2026-08-26.

Effort bands throughout: **trivial** (<30min) · **small** (1–2h) · **medium** (half day) ·
**large** (1+ day).

## Contents

- Check these before estimating
- The five, if you can only do five
- Empty, loading, and error states
- Microcopy
- Forms
- Tables and lists
- Search
- Keyboard
- First run
- Feedback
- Polish
- Mobile
- Looks cheap, isn't

## Check these before estimating

⚠️ **TanStack Table v9 shipped 2026-08-04** (`@tanstack/react-table@9.2.3`) with a different API:
`useTable` not `useReactTable`, a **required** `features` option built with `tableFeatures({...})`,
and row models renamed and passed as slots (`createSortedRowModel()`, not `getSortedRowModel()`).
shadcn's data-table docs already target v9. **Every blog post, Stack Overflow answer, and model
recollection is v8** — so "add sorting to the table," quoted from memory, will be wrong. Either pin
v8 (8.21.3) knowingly or budget the learning curve.

⚠️ **React `<ViewTransition>` is still Canary/Experimental** — not in stable 19.2.8. Don't plan
transitions around it; use CSS or `motion`.

**shadcn's registry now ships `empty`, `spinner`, `skeleton`, `field`, `kbd`, `input-group`, and
`button-group`** as first-class items, most with `base` / `aria` / `radix` variants. Several things
below are now zero-dependency copy-ins rather than things you build.

## The five, if you can only do five

1. **The empty / loading / error state pass.** Nothing moves the "is this finished?" read further.
   The components are free, it touches every screen, and **a fresh client account lands on an empty
   state as its very first impression.** ~half a day, most of it copywriting.
2. **The microcopy pass, including page titles, favicon, and the 404/500 pages.** Two to four hours,
   no dependency, no technical risk, **zero maintenance**. ⚠️ **This is the entire surface a
   non-technical stakeholder can evaluate** — when the client's CEO opens the app, it is 100% of
   what they're judging.
3. **URL-synced filters, tabs, and pagination**, plus "Showing 1–25 of 1,284" and the
   no-results-vs-no-data distinction. Small with `nuqs`, and it changes how the app is _used_ rather
   than how it looks. Clients describe this back to you as a feature they love without being able to
   say why.
4. **Form behaviour one-liners** — `onTouched` validation, preserve input on error, disable while
   submitting, autofocus, `autoComplete` tokens. An hour or two, and forms are where clients
   actually spend their time.
5. **Undo-instead-of-confirm, plus proper toasts.** Removes a confirmation modal from every
   destructive flow and converts "I'm afraid to click things" into "I'll explore." Fifth only
   because it needs a backend column; on value alone it would rank higher.

**Deliberately excluded:** dark mode (cost is entirely contingent — see the 5x list), the command
palette (demos brilliantly, used rarely), and virtualization (a performance fix wearing a polish
costume — that's `optimization`'s job).

## Empty, loading, and error states

**Skeletons matching the real layout** · small first time per screen family, trivial after · shadcn
`skeleton`; Next's `loading.tsx` gives the route-level version free. ⚠️ **Two traps:** a skeleton
drawn from imagination rather than measured off the real DOM produces a jump _worse_ than a spinner;
and one that renders for 80ms flashes and makes the app feel slower — gate it behind ~200–300ms.

**Skeleton vs spinner:** skeleton when you know the shape of what's coming, spinner when you only
know something is happening.

**Error boundaries that look designed** · small · `react-error-boundary@6.1.3` for components,
`error.tsx` + `global-error.tsx` for routes. ⚠️ **`error.tsx` does not catch errors thrown by the
layout at its own level** — you need it in the parent segment plus `global-error.tsx` for the root.
Teams ship one file and believe they're covered. Boundaries also don't catch async or event-handler
errors, so TanStack Query failures need `throwOnError` or their own UI.

**Real empty states** · shadcn `empty` · a good one is: icon, one line of what lives here, one line
of why it's useful, the primary action. ⚠️ **The trap is the count.** A mid-size app has 15–40 empty
states — every list, tab, filter, search, nested panel. **Budget by count, not by concept**; "do the
empty states" is a half-day of grinding.

## Microcopy

Trivial individually, **medium as a pass**, zero dependency, zero maintenance.

- **Errors that name the next action.** "We couldn't save your changes — check your connection and
  try again" beats "Request failed." ⚠️ The half-day goes into a mapping layer at the API boundary,
  because raw server strings and DB constraint names leak otherwise.
- **Destructive confirmations that name the object and the consequence**, with the verb on the
  button — `Delete invoice`, never `OK`.
- **Button labels are verbs.** Never `Submit`.
- ⚠️ **One glossary, settled in writing before the pass.** The client calls them Jobs, the schema
  calls them tasks, the UI says both. Settle it once or you do the pass twice.

## Forms

`react-hook-form@7.86.0` + `zod@4.4.3` + `@hookform/resolvers@5.9.1`. shadcn's `field` primitives
give consistent markup with the a11y wiring done.

- ⚠️ **`mode: 'onTouched'`, `reValidateMode: 'onChange'`** · trivial, one line, **the highest-value
  change in this section.** Validating from the first keystroke means the app shouts "invalid email"
  while you're typing the third character — the most viscerally annoying thing software does.
- **Preserve input on server error** · trivial · don't `reset()` in a `finally`. Losing a filled form
  is the complaint clients remember.
- **Disable and spinner on submit** · trivial · its absence is the number one "is it broken?" report.
- **Autofocus the first field** · trivial · ⚠️ on mobile it opens the keyboard and scroll-jumps, and
  inside a dialog it fights the library's focus management — use `onOpenAutoFocus`.
- **`autoComplete` tokens** (`one-time-code`, `street-address`, `new-password`) · trivial · makes iOS
  autofill and password managers work, which users notice immediately.
- **Autosave drafts** · small · ⚠️ PII in localStorage, and stale drafts resurrecting after a
  successful submit — clear on success and key by record id.

## Tables and lists

**Read the v9 note above before estimating anything here.**

- **Sticky header** · trivial · ⚠️ `overflow` on any ancestor silently kills it, and
  `border-collapse: collapse` drops the header's bottom border while scrolling — use `separate`.
- ⚠️ **URL-synced filters, tabs, pagination, date range** · small · `nuqs@2.10.1` · **the highest
  value-per-hour item in this section** — it means a client can paste a filtered link into Slack.
  Note that reading `searchParams` opts a Next route out of static rendering.
- **CSV export** · trivial client-side via `papaparse@5.7.0` · ⚠️ **three traps that will each become
  a bug report:** Excel needs a UTF-8 BOM or client names render as mojibake · **CSV injection** — a
  cell starting `=`, `+`, `-`, or `@` executes in Excel, so prefix with `'` · and "export" almost
  always means the whole filtered set, not the current page, which is a streaming backend endpoint.
- ⚠️ **"No results" vs "No data yet" — there are actually three states.** No data + can create →
  onboarding CTA. No data + no permission → **don't show a CTA they can't use.** Filtered to nothing
  → "No results for 'foo'" **plus a Clear filters button.** The third is the one that gets missed,
  and it's the one that makes users think the app is broken.
- **"Showing 1–25 of 1,284"** · trivial · disproportionately reassuring; its absence makes people
  doubt the data.
- **Bulk selection** · small for checkboxes, ⚠️ **medium-to-backend for the real thing** — see the 5x
  list.

## Search

- **Client-side fuzzy** · trivial-to-small · `fuse.js@7.5.0`, ceiling a few thousand in-memory rows ·
  ⚠️ **Fuse's default `threshold` of 0.6 is far too loose and clients read the junk matches as
  "search is broken."** Set ~0.3, weight your `keys`, `ignoreLocation: true`, and memoize the index.
- **Recent items** · trivial · last 5 viewed in localStorage, shown in the search empty state.
  **The cheapest part and the part people actually use daily.**
- **Highlight the matched substring** · trivial · reads as "real search" rather than "a filter."
- **Command palette** · ⚠️ shell is 1–2h, the useful version is a day — see the 5x list.

## Keyboard

- **Shortcuts** · small · `react-hotkeys-hook@5.3.3` · ⚠️ watch hotkeys firing while the user types
  in an input, and `mod` vs `ctrl` cross-platform.
- ⚠️ **Visible shortcut hints** · trivial · shadcn `kbd`. **A shortcut nobody knows about has zero
  value, so the hint is not decoration — it's the feature.**
- **Escape-to-close, focus trap, focus returned to trigger** · ⚠️ **free on Radix / Base UI / React
  Aria primitives, expensive if someone hand-rolled a modal out of a div.** Check which you have
  before quoting.
- **`:focus-visible` rings** · trivial · stripping outlines with no replacement is the most common
  accessibility regression in agency work.

## First run

- ⚠️ **Seeded demo data** on a fresh account — a sample project or invoice, clearly labelled
  _Sample_, with one-click removal · small-to-medium · **the highest real payoff here**, because the
  client's first login shows a working app instead of ten empty screens, and it's what makes _their_
  demo land. Trap: sample data leaking into reports, exports, and counts.
- **Contextual empty states that teach** — the empty state _is_ the onboarding. Best ratio in the
  section.
- **A setup checklist** of 3–5 items derived from real state, disappearing at 100% · small ·
  ⚠️ compute all checks in one endpoint.
- **First-run defaults** · trivial · org name from the signup email domain, timezone and currency
  from the browser. Feels like the app is paying attention.

⚠️ **Product tours don't work.** Dismissed on sight, break on every DOM change, and cost forever.
The build looks small; the maintenance is the price. Skip unless the client explicitly asks.

## Feedback

- **Toasts** · trivial · `sonner@2.0.8` via shadcn. ⚠️ Toasting things the user can already see is
  noise, and **error toasts that auto-dismiss before they're read** are worse than none — use
  `duration: Infinity` with a close button for errors.
- **Optimistic updates** · small **per mutation** · ⚠️ "add optimistic updates" is not one task, it's
  N tasks, and rolling back a reorder or a paginated cache is far harder than a toggle. **Start with
  toggles, renames, and deletes; stop there.**
- **Undo instead of confirm** · small frontend, half-day with backend · ⚠️ it needs a `deleted_at`
  column and a restore endpoint — **it is not a frontend-only feature**, and faking it with a
  client-side delay breaks in multi-user contexts.
- **Progress for long operations** · small · ⚠️ a bar that sits at 0 then jumps to 100 is worse than
  no bar. An honest step list beats a fake percentage.

## Polish

- ⚠️ **Page title, favicon, OG image** · trivial · **a missing favicon — the Next or Vite default
  logo sitting in the client's browser tab — is the single loudest "unfinished" signal in a
  handover.** Titles like `Invoice #1042 · Acme`.
- **A branded 404 and 500** · trivial · same reason.
- **List add/remove/reorder animation** · trivial · `@formkit/auto-animate@0.10.0`, one ref on the
  parent. **Best perceived-value-per-minute item on the whole list.**
- **`prefers-reduced-motion` guard** · trivial · an accessibility requirement, not a nicety.
- **Intl formatting and relative times** · trivial · ⚠️ **timezones are a data-trust bug** — render a
  UTC timestamp as local without saying which, and once a client catches one wrong date **they stop
  believing all the numbers.**
- **Print styles** · small · clients print invoices and reports far more than developers expect ·
  ⚠️ you need `print-color-adjust: exact` or backgrounds vanish, and a request for print styles is
  often really a request for server-side PDF, which is a different project.
- **Their logo in the sidebar, on login, in emails** · trivial, disproportionately emotional.

**Note on animation libraries:** `tw-animate-css@1.4.0` is the Tailwind-v4 replacement for
`tailwindcss-animate` (v3-era, unpublished since 2024). For real motion, `motion@13.1.1` —
`framer-motion` publishes the identical version under the older name.

## Mobile

- ⚠️ **Haptics** · trivial · `expo-haptics@57.0.2` · **the highest feel-per-minute item on mobile** —
  a client picking up the build says "this feels like a real app" within thirty seconds. **They do
  nothing in the iOS Simulator**, so test on device or you'll ship it broken.
- **`expo-image` with blurhash placeholder and `transition`** · trivial swap · images fading in
  instead of popping is very visible.
- **Pull-to-refresh** · trivial · ⚠️ bind `refreshing` to `isRefetching`, not `isFetching`, or the
  spinner appears on every background refetch.
- **Splash and icon polish** · small · ⚠️ **since SDK 52, Expo Go and dev builds cannot faithfully
  render the splash** — verify on a release build. Android adaptive-icon safe area crops logos, and
  the dark splash is a separate asset people forget.
- **Keyboard handling** · small · `react-native-keyboard-controller@1.22.4` · "the keyboard covers
  the field" is the most common client bug report on RN forms.
- **Offline** · ⚠️ **split this before quoting.** An offline _banner_ is trivial and highly visible.
  Cached _reads_ are small-to-medium and deliver ~80% of the perceived value. Offline _writes_ are a
  project — see the 5x list.
- **Quick actions** · trivial · `expo-quick-actions@6.0.2`. Pure demo candy, but cheap.

## Looks cheap, isn't

⚠️ **The routine 5× misses. Read this before quoting any of them.**

1. **Dark mode as a retrofit.** On a token-based Tailwind-4 app it genuinely is trivial. On one with
   hardcoded colors it's every chart palette, every SVG fill, every third-party embed, every email
   template, every logo with a baked-in white background, plus QA on every screen in both themes.
   **The two cases differ by 20×, not 5× — audit for hardcoded colors before you quote.**
2. **The unsaved-changes guard in Next App Router.** `beforeunload` is ten minutes and covers
   tab-close only. Blocking _in-app_ navigation has **no stable Next API**; every workaround leaks,
   and the back button always breaks. React Router 7's `useBlocker` makes this small — Next does not.
3. **The command palette that actually searches.** Shell: 90 minutes. Debounced multi-entity server
   search, grouped results, per-group loading and empty states, recents, keyboard traversal, routing
   on select: a day — **and it grows with every entity type added afterwards.**
4. **Bulk actions at scale.** Checkboxes are an hour. "Select all 1,284 matching your filter" needs a
   select-by-query API, a partial-failure UI, and often a background job.
5. **Offline support on mobile.** A mutation queue with retry, ordering, conflict resolution, and
   per-record sync state is **multi-week** and touches every screen and endpoint. ⚠️ **The word
   "offline" in a scope document should always be split before anyone signs it.**
6. **Universal / app links.** The Expo code is trivial. Hosting `apple-app-site-association` on the
   _client's_ domain with the right content type, collecting team IDs and SHA-256 fingerprints, and
   waiting on their IT — **that's calendar time, not dev time, and it blocks the release.**
7. **CSV export "properly."** See the traps above, plus the real killer: discovering that "export"
   meant a specific column layout another system ingests.
8. **Skeletons everywhere.** Cheap per component; the pass means measuring every real layout and
   keeping them in sync forever. **A skeleton that no longer matches its component is worse than
   none.**
9. **TanStack Table v9 priced from v8 knowledge.** Not hard, but different enough that copied
   snippets don't compile.

⚠️ **One maintenance note that belongs in every proposal:** every dependency added here is a future
upgrade. `cmdk@1.1.1` hasn't published in a year; `vaul` hasn't shipped since Dec 2024;
`next-themes` since Mar 2025. All fine to use — but **a bonus feature that adds a stale dependency to
a three-year support contract is not free**, and saying so is part of the proposal.
