# Finding

Tooling, ranked by signal-to-noise. **Every number here was measured on a real repo**, not estimated — reproduce them on yours before
trusting them.

## Contents

- Two rules that decide everything
- Go
- TypeScript, React, Expo
- Python
- Unused dependencies
- Duplication
- The sequence

## Two rules that decide everything

⚠️ **1. A tool that reports 400 findings is misconfigured, not informative.**

Every high-count result measured here traced to a fixable invocation: 110 deadcode findings → a
missing `-test` flag · 313 knip findings → the wrong mode plus un-ignored barrels · 88 jscpd clones →
the default threshold · 625 vulture findings → the wrong tool for the framework.

**On seeing a large number, fix the invocation. Don't start triaging.**

⚠️ **2. Confidence is not safety.**

vulture's `--min-confidence 100` output on a Django repo was **0 of 12 safe to delete.** The tool was
telling the truth about what it measured — _this name is not referenced_ — and that measurement is
**orthogonal to whether removing it breaks the program.** For a framework-supplied argument the two
are opposites: the name is unreferenced _because_ the framework passes it.

**Nothing needs installing.** `deadcode`, `staticcheck`, `golangci-lint`, `govulncheck`, and `ruff`
are present; `knip` and `jscpd` run fine through `npx`.

## Go

⚠️ **`deadcode -test` is an 85% noise reduction, and almost every write-up omits the flag.**

| Invocation                 | Findings on a 590-file repo |
| -------------------------- | --------------------------- |
| `deadcode ./...`           | 110                         |
| **`deadcode -test ./...`** | **17**                      |

The 93 it removes are almost all in-memory test doubles — one `MemStore` alone contributed 18
methods. **Without `-test` the report is dominated by fakes.**

**What it handles soundly:** interface dispatch, function values, and **reflection** — it does whole-
program Rapid Type Analysis from `main`, which is a much stronger question than a linter asks.

⚠️ **Three real limits:**

- **`//go:linkname` is explicitly unsupported** and will produce spurious findings. Rare outside
  runtime-adjacent code.
- **It only starts from `main` packages.** ⚠️ **On a shared library with no `main`, every exported
  function looks dead.** It's a tool for services, not libraries.
- **Results are valid for one GOOS/GOARCH/tags combination.** Run per configuration and intersect.

**sqlc is a non-problem, measured.** A repo with **222 generated `*Queries` methods** produced
**2 findings** even with `-generated` forced on. Two reasons: sqlc emits the `DO NOT EDIT` marker, so
the files are excluded by default; and with `emit_interface` on, RTA resolves calls through the
`Querier` interface correctly.

⚠️ **Never delete inside a generated directory.** The two findings there were a nullable enum wrapper
nothing scans — which is a hint that a _column_ may be unused. **A finding in generated code is an
input to a schema or config change, never an edit.**

**`unused` and `deadcode` ask different questions and will not agree.** On the same repo at the same
moment: `golangci-lint -E unused` found **0**, `staticcheck U1000` found **2**, `deadcode -test`
found **17**. `unused` asks "is this _unexported_ identifier referenced within its own package" — no
call graph, and it can never flag an exported function.

> **`unused` belongs in `.golangci.yml` as a permanent gate. `deadcode` is a periodic sweep run by
> hand — never in CI.**

⚠️ **golangci-lint removed its own `deadcode` linter in v1.49.** Any documentation referencing it
predates 2022.

**`deadcode -whylive=<pkg>.<Func> ./...` prints the actual call path from `main`** — that's the
verification tool, and it's what replaces grep.

## TypeScript, React, Expo

⚠️ **Three of the commonly-recommended tools are formally dead**, verified against the registries:

| Tool       | State                                          |
| ---------- | ---------------------------------------------- |
| **knip**   | **6.32.3, published today.** 12k stars, active |
| ts-prune   | Repo **archived**, last publish 2021           |
| depcheck   | Repo **archived**, frozen with 116 open issues |
| unimported | **npm-deprecated**                             |

**knip understands the app router completely.** Run with **no config at all** against a Next 16 app
of 293 files: **zero route files flagged.** Not one `page.tsx`, `layout.tsx`, `route.ts`,
`middleware.ts`, or `instrumentation.ts`. It ships **185 plugins**, registers the full Next
file-convention glob set, parses `next.config` for a custom `pageExtensions`, and resolves whether
the router lives at `app/` or `src/app/`.

**Expo Router is handled too** — it checks `main === 'expo-router/entry'`, reads the router root out
of `app.json`, and a separate **Metro plugin knows the `.ios` / `.android` / `.native` / `.web`
extension variants**, so `Component.ios.tsx` is not reported dead when only `Component.tsx` is
imported.

⚠️ **`--production` is a trap: it _increases_ findings.** Measured on an Expo app, **281 → 313**,
because it drops test files from the entry set and all your tooling becomes "unused."

> **Run both modes and take the intersection.** On that app it collapsed 281 raw findings to **4
> unambiguously dead files.** That conversion ratio is what to aim for.

**The false-positive profile, hand-verified across ten dependency findings: 7 genuine, 2 false, 1
arguable.**

- ⚠️ **Always hand-check `@types/*` findings.** They're consumed implicitly by the compiler and never
  imported, so the heuristic is fragile — two of the two false positives were `@types/` packages.
- ⚠️ **Anything under `public/` or `static/` reached by a URL string is invisible to every tool
  here.** A service worker registered as `'/sw.js'` will always look dead.
- **Barrel files are double-counted** — knip flags both the re-export and the original declaration.
  Correct, but it inflates the headline. Delete both together.
- **shadcn components are vendored-complete by design**, so most "unused exports" in `components/ui/`
  are its full API surface. ⚠️ **Ignoring that one directory converted roughly a third of all findings
  from noise to silence.** It's the single highest-value config line.

⚠️ **Check stderr before trusting an Expo run.** knip errored loading `app.config.ts` (it needed env
vars) and silently fell back to static globs — routes stayed safe, but the custom-root resolution
didn't happen.

**Native module registration is invisible to everything.** knip covers the JS-side declaration in
`react-native.config.js` and `app.json`; nothing crosses into `MainApplication.kt` or an
`AppDelegate.mm`.

**`noUnusedLocals` is a gate, not a tool.** It's file-local, so it can never see that an exported
symbol has no importers. Turn it on everywhere, keep it at zero, and don't count it as part of a
sweep.

## Python

⚠️ **Don't install vulture. Measured precision on a Django repo: 0 of 12.**

At `--min-confidence 60` it reported **625** findings. At **100** — the setting where it is _most
certain_ — it reported 12, and **every one was a framework contract**:

- `sender` in a `@receiver(post_save)` handler — **Django passes it**
- `hint` in a Sentry `before_send=lambda event, hint:` — **the SDK passes it**
- `@patch`-injected mock arguments — **positional and mandatory**
- pytest fixtures used for side effects

**Deleting any of them breaks the code.** Building a whitelist means enumerating Django's entire
implicit contract, and every new serializer method re-breaks it.

**ruff already has the only Python rules worth running.** `F401,F811,F841,F842` measured **0** on a
repo that already selects `F` — which is the correct steady state, and means these belong in CI
rather than in a sweep.

⚠️ **Never enable the `ARG` family on Django or DRF** — it produced **520 findings**, all framework
signatures: `has_add_permission(self, request)`, `has_permission(self, request, view)`.

**`RUF100` is the quiet win** — 47 stale `# noqa` comments, all auto-fixable, each one a suppression
that outlived its warning.

**deptry crashed** with an uncaught `ValueError` when run from outside the project venv. Even
working, ⚠️ **Django's string references in `settings.py` defeat it** — it will flag
`django-cors-headers`, `storages`, and `celery` as unused because they're only ever named as strings.

**`pip-audit` is a vulnerability scanner, not a cleanup tool.** It belongs in the security pass.

## Unused dependencies

⚠️ **The answer differs by ecosystem for a structural reason: an unused dependency is
manifest-versus-code drift, and it only exists where the manifest is hand-maintained.**

**Go: solved by construction.** The compiler enforces the import graph and `go mod tidy` reconciles
`go.mod` to it. `go mod tidy -diff` is a non-destructive check. **There is nothing to find.** The
residual question is _justification_ — `go mod why -m <module>` for the import path, `govulncheck`
for whether a CVE is actually reachable.

**npm: the real problem, and knip is the real answer.** `package.json` is hand-edited, so it drifts
the moment anyone removes an import without removing the dependency. On one Next app knip found 8
unused and 2 unlisted — including **`@vitest/coverage-v8` used in the config but missing from
`package.json`**, working today only through hoisting. That's a latent CI break, and the single most
valuable finding of the run.

⚠️ **On Expo this is worth more than elsewhere:** six unused _native_ dependencies, each costing EAS
build time and binary size on every build.

**Python: nothing works well enough. Say so rather than shipping a tool that produces a
settings-shaped false-positive list.**

## Duplication

**Both tools are fine; the defaults are not.** This category has one tuning knob and it works.

**`dupl` on Go — the default of 150 is well-chosen.** Measured: threshold 200 → 0 findings, **150 →
4**, 100 → 31, 60 → 50. The 4 were two genuine pairs, one a real 99-line refactor. **Generated code
never appeared**, because golangci-lint skips it — so the worry about drowning in sqlc output doesn't
materialise.

**`jscpd` on TypeScript — the default of 50 is the ignore-me setting.** Measured: **50 → 88 clones**,
**100 → 9**, 200 → 3. **At `--min-tokens 100` all nine were real** — a duplicated auth form between
login and forgot-password, a 41-line repeat inside one component. (That the component was 2,900 lines
long is itself the finding.)

**Scope it to `src/`** or jscpd will analyse `node_modules` and coverage output. **Treat the output as
a refactor backlog, never as something to fix mechanically, and never gate CI on it.**

## The sequence

**Phase 0 — baseline.** ⚠️ **If the build or tests are already red, stop.** Every later verification
depends on green. Fixing the build _is_ the cleanup task.

**Phase 1 — gates, not discoveries.** `go mod tidy -diff` · `ruff check . --select RUF100 --fix` ·
`tsc --noEmit --noUnusedLocals` · `golangci-lint run ./...`. Non-zero here is your first commit.

**Phase 2 — the sweep.**

```bash
deadcode ./...       > /tmp/dc-all.txt
deadcode -test ./... > /tmp/dc-test.txt     # ← work this one
diff /tmp/dc-all.txt /tmp/dc-test.txt       # ← reachable-from-tests-only bucket

npx knip@6 --reporter json > /tmp/knip-all.json
npx knip@6 --production --reporter json > /tmp/knip-prod.json   # intersect
```

⚠️ **Work knip's categories in this order — dependencies, unlisted, files, exports.** That's
descending value-per-finding and ascending noise.

**Phase 3 — duplication as a backlog.** `golangci-lint -E dupl` and `jscpd src --min-tokens 100`.
Read, note two or three, don't fix them in this pass.

**Phase 4 — commit in ascending risk:** removed dependencies (mechanical, compiler-verified) →
deleted files (largest diff, lowest risk) → deleted exports and functions (needs the string-reference
grep) → anything requiring judgment, separately, with the reasoning in the message.

**What to expect:** on a maintained repo, phases 0–1 are clean and phase 2 yields **5–20 real
findings**. ⚠️ **If phase 2 produces hundreds, the tool is misconfigured** — a missing plugin, an
Expo config that won't load, deadcode pointed at a library. **Fix the configuration, not the code.**
