# Verifying

Proving something is unreachable before removing it. **This is where cleanup goes wrong, and the
failure is expensive.**

## Contents

- Check the detector first
- Dormant or dead
- Two worked examples
- The exclusions that make a scan meaningful
- False positives by language
- Tracing inward
- What compilation does and doesn't prove

## Check the detector first

⚠️ **A broken detector reports everything as dead, and that reads as a jackpot.**

A real instance: an orphan scan returned **"36 of 36 components
orphaned"** in one repo. The real number was **1**. A shell quoting bug meant the search never
executed at all, and every file came back unmatched — which is indistinguishable from every file
being unused.

> **Before believing any scan, verify it against something you know is used.** Point it at your app's
> entry point, or a component you can see on screen. If the tool calls _that_ dead, the tool is
> broken, not the code.

**A 100% hit rate is never a jackpot. It's a bug.**

## Dormant or dead

⚠️ **The single most useful test, and it's cheap:**

> **An unreferenced thing is _dormant_ if its dependencies are live. It's _dead_ if its dependencies
> are also unreferenced.**

Dormant means finished work that was never wired up — deleting it throws away working software. Dead
means a superseded generation whose whole cluster went cold together.

**So don't just ask "does anything import this." Ask "what does this import, and is that alive?"**

## Two worked examples

**Dormant — the case that proves the rule.** A React app had a "coming soon" banner sitting on top of
`components/PlaidLink.tsx`: a complete implementation with link flow, connection list, re-auth
prompts and last-sync labelling, served by a live `server/routes/plaid.ts` with real credentials and
**verified working against Plaid's sandbox.** Six separate screens told the user the feature didn't
exist. **The only thing missing was one line of JSX.**

Its imports pointed at **live server routes**. That's the tell — and deleting it would have thrown
away finished, working software.

**Dead — the same surface signal, opposite verdict.** In a React Native app, twelve orphaned
components clustered in `components/dashboard/` and `forecast/`. They all imported from
`@/data/mockDashboard`, `@/data/mockForecast`, `@/data/mockCategories` — **mock fixtures**, not live
routes. They were the mock-era generation, superseded by a real `api/dashboard.ts` and
`hooks/api/useDashboard.ts`.

⚠️ **But they still weren't independently deletable.** The shipped screen ran
`const forecastPeriods = useReal ? (periodsQ.data ?? []) : mockForecastPeriods;` — a live/mock toggle
mid-migration. **Deleting the components alone breaks the fallback branch.** They go only when
`useReal` is forced true and the mock data files go with them.

That's the half-finished-migration category: the answer is **"finish it or revert it,"** not "delete
something."

## The exclusions that make a scan meaningful

⚠️ **Without these, results are noise.** In one repo, **17 of 20 reported orphans were the same test
file duplicated across agent scratch directories.**

Exclude, always:

```
.claude/worktrees/    .superpowers/    .worktrees/    *-wt/    node_modules/
```

**Agent worktrees are checkouts of code that already exists in main.** A scan that counts them is
counting the same file five times and calling four of them dead.

## False positives by language

⚠️ **React Native platform extensions.** `PushRegistration.web.tsx` and `PlaidLinkButton.web.tsx`
look unreferenced because **Metro resolves `X.web.tsx` from `import X from './X'`** — the reference
never names the file. **Deleting them breaks web builds only**, so it passes every check you'd
normally run.

**Never delete on an unreferenced-file signal alone:** `*.web.tsx` · `*.native.tsx` · `*.ios.tsx` ·
`*.android.tsx`.

**Anything reached by string rather than by import** is invisible to every static tool: route files
and file-based routing · Django URLs, settings, and migrations · reflection · config keys · database
column names · template names · dynamic `import()` with a computed path · Storybook stories · test
fixtures loaded by glob.

**Generated code.** sqlc emits a function per query and most go unused by design. That is not dead
code; it's the generator's output. **Exclude generated files or the report is worthless.**

## Tracing inward

⚠️ **Impact analysis traces outward from a change to find what to test** — the way `e2e-testing`
scopes a run. **Cleanup runs the same machinery backwards** — inward to a candidate, to prove
nothing reaches it.

**Two hops, because the caller you miss is always in the second one.** That's exactly how a "safe"
deletion breaks a build a week later.

⚠️ **The dangerous failure is not the one you'd expect.** The obvious worry is a tool saying "unused"
when it isn't. **The subtler and more damaging failure is grep giving you false confidence in the
other direction** — talking you out of a correct finding.

**A measured case.** `deadcode` flagged two methods:

```
internal/voice/handler.go:52: unreachable func: Handler.Profile
internal/voice/handler.go:71: unreachable func: Handler.Train
```

Grep, and the routes are right there in the same package:

```
internal/server/server.go:859:  r.Get("/profile", voiceLifecycleHandler.Profile)
internal/server/server.go:864:  Post("/train", voiceLifecycleHandler.Train)
```

**"Clearly live, dismiss the finding."** ⚠️ **That conclusion is wrong.** The registered methods are
on `LifecycleHandler` in `lifecycle_handler.go`. The flagged ones are on a _different type_ — the
superseded implementation nobody deleted. **`deadcode` was right and grep was wrong, because grep
matches names and the question is about types.**

> **Grep is a tool for finding string and reflection references that static analysis cannot see. It
> is not a tool for confirming or refuting a finding.** Used for confirmation it produces false
> negatives — you leave real dead code in place, and you learn to distrust a tool that was correct.

**So prove reachability, don't grep for it.** In Go, `deadcode -whylive=<pkg>.<Func> ./...` prints the
actual call path from `main`. In TypeScript, run knip in both default and `--production` mode and take
the intersection. The language servers are installed and used by no skill — **a find-references
result is a fact; a grep is a guess.**

**Then grep, but only for what static analysis structurally cannot see** — and search the _whole
repo including non-source files_, not just `src/`.

**Then check why it exists**, which is the fence:

```bash
git log -S'SymbolName' --oneline    # was it added deliberately, and does the message say why?
git log --oneline -- path/to/file   # when was it last genuinely touched?
git blame path/to/file              # a bug number or an incident in the message?
```

**A test asserting the behaviour is the strongest evidence it's intended.** A comment explaining a
workaround, a commit message naming a client, or a narrowly-scoped condition — which is what a fix
looks like after the fact — all say the same thing.

⚠️ **If you can't find out why it exists, that's a reason to leave it.**

## What compilation does and doesn't prove

**A deletion that compiles is not a deletion that's safe.**

Compilation proves no _import_ referenced it. It proves nothing about anything reached by a string, a
route, reflection, or a config value — which is precisely the category static tools miss and
therefore precisely the category you're most likely to delete.

**After deleting, run the gate and then exercise the thing.** For anything user-facing that means
actually driving it, the way `e2e-testing` would. **The build passing is the beginning of
verification, not the end of it.**

**One reassurance:** in practice **no revert
ever followed one.** The risk isn't that cleanup breaks things — it's that it never gets its own
slot, so the one time it did get a dedicated branch, it never landed.
