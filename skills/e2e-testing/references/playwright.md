# Playwright

The web toolkit. Verified against Playwright 1.62.1.

⚠️ **There is no global `playwright-cli` binary** — it does not exist and never has, so any tooling
that shells out to it is broken. The distinction matters when repairing such tooling: the **bundled
`npx playwright cli` subcommand does exist** and works, so the fix is a command prefix, not a
rewrite. Nothing below depends on it.

## Contents

- The config, and why it diverges from every tutorial
- Locators
- Waiting
- Auth
- Test data
- Reading artifacts back
- Network interception
- MCP or a spec
- Deprecated surface

## The config, and why it diverges from every tutorial

```ts
import { defineConfig, devices } from "@playwright/test";

const BASE_URL = process.env.BASE_URL;
if (!BASE_URL) throw new Error("BASE_URL is required.");
if (/localhost|127\.0\.0\.1/.test(BASE_URL))
  throw new Error("Refusing to run against localhost.");

process.env.RUN_ID ??= `e2e-${Date.now().toString(36)}`; // resolve HERE — see Test data

export default defineConfig({
  testDir: "./tests",
  fullyParallel: false, // shared deployed env — must serialize
  workers: 1,
  retries: 1,
  reporter: [["list"], ["html", { open: "never" }]],
  use: {
    baseURL: BASE_URL,
    trace: "retain-on-failure",
    screenshot: "only-on-failure",
    video: "off",
    timezoneId: "America/Chicago",
    locale: "en-US",
  },
  projects: [
    { name: "setup", testMatch: /.*\.setup\.ts/ },
    {
      name: "chromium",
      use: { ...devices["Desktop Chrome"], storageState: ".auth/user.json" },
      dependencies: ["setup"],
      testIgnore: /.*\.setup\.ts/,
    },
  ],
});
```

Every Playwright tutorial argues the opposite of three of those lines, so the reasons matter:

**`workers: 1`** — a measured result on a real suite was 37 pass / 18 fail parallel versus 54
pass / 13 fail serial. That is not a flaky-test problem, it's a **shared-mutable-state** problem:
parallel workers hitting one deployed environment contend over the same rows, flags, and user.
Serializing removes the contention rather than papering over it. **Cross-worker isolation is the one
thing Playwright's parallelism model cannot give you when the state lives outside the browser.**

**chromium-only** — a cross-browser matrix buys rendering-engine coverage. Against a shared
environment it mostly triples write contention and run time, and four browsers at `workers: 1` is a
very long serial run. Add firefox/webkit later as a separate **read-only** project if engine
coverage is genuinely wanted.

**`video: 'off'`** — video is the weakest artifact per byte, and `trace` strictly dominates it. The
trace already carries a DOM snapshot at every action, the network log, the console, and the call
log, and it's inspectable as **text**. See below.

⚠️ **No `webServer` block, deliberately.** Its presence is an invitation to point the suite at
localhost; omitting it makes `BASE_URL` the only way to run.

**`retries: 1`** absorbs genuine network noise against a deployed target while still letting a real
failure fail. Pair with `--fail-on-flaky-tests` when you want retries to surface instability rather
than hide it. `retryStrategy: 'isolated'` (1.62) runs retries at the end in one worker, which helps
tell a real failure apart from contamination.

## Locators

**DEFAULT:** `getByRole(role, { name })` → `getByLabel` / `getByPlaceholder` / `getByText` →
`getByTestId` → CSS never.

**Why role-first, stated properly:** the role plus accessible-name pair is the only selector
anchored to something a user can perceive. A redesign that changes it is a redesign that broke
assistive technology, so the test _should_ fail. That's also the argument against `data-testid` as
a default — a testid survives redesigns by being invisible to users, which means **it also survives
redesigns that break them.** It pins nothing real.

⚠️ **The actual cause of locator rot is scope, not syntax.** Playwright's own code generator, given
two identical Delete buttons, emits `getByRole('button', { name: 'Delete' }).first()` — role-based
and still fragile, because `.first()` is positional and silently retargets when order changes.

**Narrow the container; never index.**

```ts
page.locator("#login").getByRole("button"); // scoped
page.getByRole("list").getByRole("listitem"); // chained
page.getByRole("listitem").filter({ hasText: "Alpha" }); // filtered
```

**Strictness is a feature.** Two matches throws rather than silently picking one, and the error
names both candidates. Read that as a diagnosis, not a prescription — reach for `.first()` or
`.nth()` only on genuinely homogeneous lists.

**When to deviate:** canvas and WebGL, third-party iframes, unlabeled icon buttons you can't edit.
And if you're about to add a testid, **add an `aria-label` instead** — it fixes the test and an
accessibility bug in one move.

## Waiting

⚠️ **Never `waitForTimeout`.** Playwright's own docs say "never wait for timeout in production."
Timeouts are the largest measured flake class anywhere — 70% of flaky failures in one industrial
study.

**Web-first assertions retry the whole check.** That's the mechanism:

```ts
await expect(page.getByRole("status")).toHaveText("Saved"); // retries
expect(await page.getByRole("row").count()).toBe(3); // ❌ samples once, races the render
```

**What auto-waiting covers:** attached, visible, stable, enabled, receives-events — before every
action.

**What it does not cover**, and this list is the useful part:

- **Animations.** "Stable" means the bounding box stopped moving between frames. An element can be
  stable and still mid-fade.
- **Network races.** The element exists with **stale content**. `toBeVisible()` passes and the data
  is wrong. **Assert on content, not presence.**
- **The wrong element.** Auto-wait faithfully waits for whatever you asked for, including `.first()`
  on a reordered list.
- ⚠️ **Element handles go stale silently.** Detach a node and insert a clone, and the handle's
  `textContent()` still returns the old value — no error, just wrong data. A locator re-resolves
  correctly. This is the real argument against `ElementHandle`: it fails _quietly_.

**Escape hatches:** `expect.poll` and `expect.toPass` for non-DOM conditions (a queue drained, a row
landed in the database) — not for DOM state, which already retries. `expect.soft` collects multiple
failures and continues.

**Time control**, with the gotcha that catches people:

```ts
await page.clock.setFixedTime(new Date('2026-01-15T09:41:00Z')); // frozen
await page.clock.install({ time: ... }); await page.clock.fastForward(1000); // skip ahead
```

⚠️ `install()` sets the start time and **the clock keeps ticking** — an assertion on an exact
timestamp fails by the milliseconds the page took to load. Use `setFixedTime()` when you need it
frozen.

**Never:** `waitForNavigation` (deprecated, "inherently racy" — use `waitForURL`) or `networkidle`
(Playwright's bundled guidance says "never use networkidle"; it's unreachable on any app with
polling or analytics).

## Auth

**DEFAULT: one `setup` project that logs in through the real form and writes `storageState`,
declared as a dependency of the main project.**

```ts
// tests/auth.setup.ts
import { test as setup, expect } from "@playwright/test";

setup("authenticate", async ({ page }) => {
  await page.goto("/");
  await page
    .getByRole("textbox", { name: "Email" })
    .fill(process.env.TEST_EMAIL!);
  await page.getByRole("button", { name: "Sign in" }).click();
  await expect(page.getByRole("heading", { name: "Dashboard" })).toBeVisible(); // assert, don't assume
  await page.context().storageState({ path: ".auth/user.json" });
});
```

Multi-role means one setup test and one file per role, plus one project per role. Add
`storageState({ indexedDB: true })` if the session lives there.

⚠️ **Gitignore `.auth/`.** Playwright's guidance is blunt: never commit storage state containing
auth tokens. An `.env.example` should carry variable names only — keep it that way.

**Drive the form, don't inject a token** — by default. Setup is the one place login itself gets
covered, it runs once, and a broken login fails loudly _there_ instead of confusingly everywhere.
Inject only when login is a third-party IdP you don't control, when you need many roles cheaply, or
when the thing under test is orthogonal to auth. The cost of injection is **drift**: a hand-minted
token diverges from what real login issues, in claims, refresh cookies, and side effects like "last
login."

Where the platform can mint a real session, that's better than either. The strongest implementation
worth copying shells out to the platform CLI and notes why it's safe: _"No password is set or
changed anywhere; the sessions are ordinary 30-day rows."_

⚠️ **Token expiry mid-run is the case people get wrong, and `workers: 1` makes it sharper** — a
serial suite runs long, and `storageState` is a dead snapshot captured once. A 15-minute JWT is
expired well before a 40-minute run ends. In preference order: mint a long-lived token for the test
account, re-run setup per shard, or handle 401 centrally in a fixture that re-authenticates. **Do
not absorb it with `retries`** — retrying an expired token just relocates the failure.

**Give cross-tenant proof its own role** — a fixture that exists solely to prove isolation:

```ts
// Admin of a DIFFERENT tenant. Proves the capability scoping: holding a capability
// within your own tenant must not grant it over another tenant's rows.
otherTenantAdmin: 'admin@other-tenant.test',
```

## Test data

`workers: 1` removes worker-vs-worker contention but **not run-vs-run contention** — two overlapping
runs, or a previous run that died mid-test.

**Every test creates its own data, namespaced per run, cleaned up in fixture teardown** — because
**fixture teardown runs even when the test fails**, which trailing statements do not.

```ts
export const test = base.extend<{ created: string[] }>({
  created: async ({}, use) => {
    const ids: string[] = [];
    await use(ids); // teardown below runs on pass AND fail
    for (const id of ids) await api.delete(id);
  },
});
```

⚠️ **Resolve `RUN_ID` in `playwright.config.ts`, not in a fixture module.** A fixture module is
re-evaluated per worker process, so a module-level `Date.now()` yields a **different run id per
worker** the moment anyone raises `workers` or adds sharding — and it looks fine until it doesn't,
because workers starting in the same millisecond agree by luck. Resolving it in config costs nothing
and removes the trap.

The rest of the model — dedicated tenant, sweeper, read-only versus mutating split — is in
`strategy.md`. One addition: **gate mutating flows behind a project or tag** so a stray `--grep`
can't fire them at production.

## Reading artifacts back

This is the step that separates a real pass from a green tick, and Playwright 1.59+ made it entirely
text-based — no browser, no GUI, no human.

⚠️ **`error-context.md` is written automatically on every failure** and is barely documented. Read
it first:

```bash
cat test-results/<test>/error-context.md
```

It opens with instructions addressed to a model, then carries the error, the **full call log**, an
**aria snapshot of the page at the moment of failure**, and the source. It frequently ends the
investigation on its own — a call log reading `14 × locator resolved to <div id="clock">…</div>`
proves the locator was fine and the value was wrong, which is a different bug entirely.

**Then the headless trace inspector**, which replaces `show-trace` for agent work:

```bash
npx playwright trace open test-results/<test>/trace.zip
npx playwright trace actions --errors-only    # which action failed
npx playwright trace action 10                # its params and call log
npx playwright trace snapshot 10              # the DOM at that moment, as an aria tree
npx playwright trace requests --failed
npx playwright trace console --errors-only
npx playwright trace close
```

`trace snapshot` replays the frozen page and even accepts
`-- eval "el => el.getAttribute('data-testid')" e5` to query it. Microsoft ships this as an agent
skill — `npx playwright trace install-skill` writes it into `.claude/skills/`, and it's worth
reading before authoring anything similar.

**Confirm a fix with `--last-failed`**, and confirm a _flake_ fix with `--repeat-each 3`.

⚠️ **Never trust the exit code alone.** `--reporter=json` yields
`stats: {expected, unexpected, flaky, skipped}` plus per-result status, errors, stdout, and
attachments — far more reliable than scraping stdout.

`--ui` and `--debug` are interactive and block. They're human tools.

## Network interception

**DEFAULT: hit the real backend.** Intercept only to remove instability you don't own, or to reach
states you can't otherwise produce.

```ts
await page.route("**/analytics/**", (r) => r.abort()); // third-party noise
await page.route("**/api/items", (r) => r.abort("internetdisconnected")); // offline state
await page.route("**/api/items", (r) => r.fulfill({ json: { items: [] } })); // empty state
```

**Bad target: the API under test.** Stubbing it converts an E2E test into a fixture test that passes
while production is down.

Two traps:

- ⚠️ **`route.fetch()` does not reject on 4xx/5xx.** A 404 is a resolved response, so a `.catch()`
  fallback never fires. Check `res.status()` explicitly.
- ⚠️ **Since 1.57 Chromium routes service-worker requests**, which silently changes interception in
  existing suites. Opt out with `serviceWorkers: 'block'`.

Also: 1.52 dropped `?` and `[]` from glob route patterns — use a regex.

## MCP or a spec

The Playwright MCP drives the **accessibility tree, not pixels**. The agent receives
`- button "Sign in" [ref=e8]` and acts on `e8` — it never guesses coordinates, works without vision,
costs a fraction of a screenshot in tokens, and its output translates directly into role-based
locators.

**Use MCP when the target is a question about the current state of a running app**: does this flow
work right now, why is this page broken, what does the DOM look like at this step, is this deploy
healthy. Exploration, diagnosis, one-off verification — anything you'll do once.

**Write a spec when the answer must hold again later.** Driving a browser interactively produces
_knowledge_; a spec file produces a _regression guarantee_.

**The productive pattern is both, in order:** explore with MCP, harvest the role locators and the
**real expected values from the live page**, then write the spec and run it once to confirm.
⚠️ **Never author expected values from memory** — read them off the app.

**MCP's limits, stated plainly:** it's a live browser session, so there's no test isolation, no
fixtures, no `storageState` reuse, no retries, no trace artifacts, no parallelism. It can tell you a
flow worked once just now. It cannot tell you a test is _stable_. And it drives one session, so
it's the wrong tool for any question about the suite as a whole.

## Deprecated surface

**Deprecated:** `page.type` (→ `fill` / `pressSequentially`), `waitForNavigation` (→ `waitForURL`),
`setHTTPCredentials`.

**Discouraged, which is where the real footguns live:** all of `ElementHandle`, `page.$` / `$$` /
`$eval`, `waitForSelector`, `waitForTimeout`, every Page-level action (`page.click` → use locators),
and `describe.serial` / `.parallel` (→ `describe.configure`).

**Removed:** `page.accessibility` (1.57 — use axe), `_react` / `_vue` and `:light` selectors,
`launch({ devtools })` (1.58), `videosPath` / `videoSize` (1.60).

Two corrections to common belief: **`page.waitForLoadState()` is not deprecated** — it carries no
marker at all. And **`page.perform` / `--run-agents` is a stub**: the CLI advertises the flag, but
the method exists in neither type definition and has no implementation. Don't build on it.

**Component testing:** the `@playwright/experimental-ct-*` packages are superseded in 1.62 by a
stories/gallery model on plain `@playwright/test`. Don't reach for the old packages.
