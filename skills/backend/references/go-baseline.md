# Go baseline: language, stdlib, tooling

Verified 2026-08-26. Go 1.27.0 shipped 2026-08-19; golangci-lint v2.13.1; gosec v2.29.0;
staticcheck 2026.2.

## Contents

- Version policy
- What landed since 1.21 that changes daily code
- The un-learn list
- Error handling
- Tooling
- Modules and supply chain
- Two sharp edges

## Version policy

**Supported: 1.26 and 1.27 only.** Go supports each release until two newer ones exist, so
**1.25 fell out of support on 2026-08-19** and receives no further security patches.

- **Build and test on 1.27.x.** Set `go 1.26.0` in `go.mod` unless a 1.27 feature is needed.
- The **`go` directive is a minimum language version, not the toolchain you use.** Setting it
  to the newest release needlessly locks out consumers and CI images. Go 1.26 changed
  `go mod init` to default to N-1 for exactly this reason.
- What actually matters for security is the **toolchain the build pins** — the `golang:` tag
  in a Dockerfile and the `go-version` in CI. An EOL pin there is a real exposure; an old
  `go` line in `go.mod` is not.
- Manage both with `go get go@1.26.0` and `go get toolchain@go1.27.0`. Never hand-edit.
  Omit `toolchain` when it equals the `go` line. `GOTOOLCHAIN=auto` (the default) fetches a
  newer toolchain if a dependency demands one, choosing the oldest that satisfies.
- Go 1.27 requires macOS 13+.

**Never commit `go.work` to a client repo.** It silently overrides module resolution in CI.
Workspaces are for local multi-module development only.

## What landed since 1.21 that changes daily code

| Version | Worth knowing                                                                                                                                                                           |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.21    | `log/slog`, `min`/`max`/`clear`, `cmp`, `slices`, `maps`                                                                                                                                |
| 1.22    | **Per-iteration loop variables** (kills `x := x` and the goroutine-capture bug) · `math/rand/v2` · range-over-int · **`ServeMux` method + wildcard patterns** (`"POST /users/{id}"`)    |
| 1.23    | range-over-func and the `iter` package · `unique` · `godebug` in go.mod                                                                                                                 |
| 1.24    | **`tool` directive in go.mod** (tools.go is dead) · `os.Root` · `runtime.AddCleanup` · generic type aliases · Swiss-table maps · `testing.B.Loop()`                                     |
| 1.25    | **`testing/synctest` GA** · `sync.WaitGroup.Go()` · `net/http.CrossOriginProtection` (CSRF) · **container-aware `GOMAXPROCS`** · `go.mod` `ignore` directive                            |
| 1.26    | **Green Tea GC by default** (10–40% less GC overhead) · `errors.AsType` · `new(expr)` · **`go fix` modernizers** · `slog.NewMultiHandler` · `os/signal.NotifyContext` with cancel cause |
| 1.27    | Generic methods · **`encoding/json/v2` on by default** · **goroutine-leak profile stable** · `uuid` in stdlib · `httptest.NewTestServer` · `synctest.Sleep` · `strings.CutLast`         |

Highest leverage for backend work: `log/slog`, `testing/synctest`, the `tool` directive,
`errors.Join`/`AsType`, container-aware `GOMAXPROCS`, `go fix`, and the goroutine-leak profile.

**Generics** are still a smell for fake "generic repository" layers, generic constructors a
plain function covers, and anything with one instantiation. They're idiomatic for
container/collection helpers, `errors.AsType`, and constrained numeric math. Generic _methods_
are days old — don't build client code on them yet.

**PGO** is stable and worth roughly 2–7%, but only with a real production CPU profile. Not a
default.

## The un-learn list

Patterns a model will still emit that are wrong in 2026. `go fix ./...` mechanically fixes
many of them — **run it first on any inherited client repo.**

**Language and stdlib**

1. `interface{}` → `any`
2. `ioutil.*` → `io` / `os` equivalents (`io/ioutil` is fully deprecated)
3. `x := x` inside a loop body → delete it. Same for `i := i` before `go func()`.
4. `for i := 0; i < n; i++` with unused `i` → `for range n`
5. Hand-rolled `min`/`max` helpers → builtins
6. `for k := range m { delete(m, k) }` → `clear(m)`
7. `golang.org/x/exp/slices` and `x/exp/maps` → stdlib (the `exptostd` linter catches this)
8. `math/rand` + `rand.Seed(time.Now().UnixNano())` → `math/rand/v2`, no seeding
9. `github.com/google/uuid` → stdlib `uuid` for new code on 1.27
10. `sort.Slice` → `slices.SortFunc` with `cmp.Compare`
11. `strings.Split(s, sep)[0]` → `strings.Cut` / `strings.CutLast`
12. `wg.Add(1); go func(){ defer wg.Done() }()` → `wg.Go(func(){ ... })`
13. `for i := 0; i < b.N; i++` → `for b.Loop()`
14. `runtime.SetFinalizer` → `runtime.AddCleanup`
15. `httputil.ReverseProxy.Director` → `.Rewrite` (Director drops X-Forwarded-For hygiene)
16. Passing a deterministic `rand.Reader` to crypto keygen → **ignored as of 1.26**; tests
    must use `testing/cryptotest.SetGlobalRandom`
17. `crypto/rsa.EncryptPKCS1v15` → OAEP (deprecated as unsafe)
18. `time.Sleep` in concurrency tests → `testing/synctest`
19. logrus/zap by reflex → `log/slog`. zap still wins only on allocation-critical hot paths.
20. **`runtime.GOMAXPROCS(runtime.NumCPU())` in a container → delete it.** 1.25+ reads cgroup
    limits dynamically; setting it manually now makes things worse.
21. gorilla/mux or chi by reflex → `net/http.ServeMux` has method and wildcard patterns.
22. Third-party goroutine-leak detection → the stable `goroutineleak` pprof profile.

**Tooling**

23. `tools.go` with blank imports → `tool` directives in `go.mod` (`go get -tool x`, `go tool x`).
    `go run pkg@version` still works for one-offs but is no longer how you pin a repo's tools.
24. `.golangci.yml` without `version: "2"` → rejected by golangci-lint v2
25. `gosimple` / `stylecheck` / `megacheck` in a linter list → all folded into `staticcheck`
26. Formatters under `linters:` → they moved to the `formatters:` section
27. `enable-all` / `disable-all` → `linters.default: all | none | standard | fast`
28. `github.com/pkg/errors` → stdlib. The repo is in maintenance mode and refuses features.

## Error handling

**The syntax question is closed permanently.** On 2025-06-03 the Go team published _"On | No
syntactic support for error handling"_ and closed every error-syntax proposal — `check`/`handle`,
`try`, and `?`. They acknowledged it remains the top survey complaint and chose the status quo
anyway. Nothing is coming. State it as final; don't hedge.

**Wrapping.** `fmt.Errorf("fetch user %s: %w", id, err)`. One `%w` per layer, lowercase, no
trailing punctuation, and **no "failed to"** — the chain already reads as `a: b: c: root cause`.
Name _which_ thing failed; never restate the callee's name.

**Inspection.** `errors.Is` for sentinels, `errors.AsType[*MyErr](err)` (1.26) over `errors.As`
with a pre-declared variable. Never compare `err.Error()` strings.

**Sentinel vs typed.** Sentinel (`var ErrNotFound = errors.New("not found")`) when the caller
only branches. Typed when the caller needs _data_ out of it — field name, retry-after,
constraint name. **Default to sentinel**; a typed error is a public API surface you maintain.

**`errors.Join`** for genuinely parallel failures: validation results, multi-resource cleanup
in a defer, fan-out. Not for sequential wrapping.

**Stack traces: don't.** A well-wrapped chain names the path. If you truly need frames, take
them from Sentry's SDK or `runtime/debug.Stack()` at the recover site — not by threading a
stack-carrying error type through the codebase.

**Crossing the API boundary.** Errors never cross verbatim. Map at exactly **one** layer, at
the transport edge:

- `errors.Is(err, ErrNotFound)` → 404
- `*ValidationError` → 422 with field details
- everything else → 500 with a generated correlation ID logged next to the full chain

Log the wrapped chain server-side; return a stable machine-readable code and a safe message.
**Never `http.Error(w, err.Error(), 500)`** — it leaks driver messages, query text, and
internal hostnames.

Enforcing linters: `errorlint`, `nilerr`, `nilnesserr`, `errname`.

## Tooling

### golangci-lint v2

v1 is gone. Migrate with `golangci-lint migrate` (writes a backup; does not carry comments).
The **standard set is exactly five**: errcheck, govet, ineffassign, staticcheck, unused.

**Worth enabling:** bodyclose · errorlint · errname · nilerr · nilnesserr · noctx ·
rowserrcheck · sqlclosecheck · unconvert · unparam · wastedassign · predeclared · makezero ·
perfsprint · usestdlibvars · usetesting · copyloopvar · **exptostd** · **modernize** ·
sloglint · testifylint · misspell · gosec · revive. Add `unqueryvet` on SQL-heavy services
(flags `SELECT *`) and `spancheck` when using OpenTelemetry.

**Do not enable on client work** — these generate `//nolint` comments a client dev has to
write: exhaustruct (demands every struct field), varnamelen, ireturn, err113 (bans
`fmt.Errorf` with dynamic values, which is actively wrong), gochecknoglobals, wsl/nlreturn/
whitespace, lll, funlen/gocognit/cyclop (arbitrary thresholds), dupl, godox (blocks TODOs),
noinlineerr (bans the most idiomatic Go form), mnd. `wrapcheck` and `contextcheck` are
judgment calls — high value in principle, high false-positive rate in practice, and
`contextcheck` is the slowest linter in a typical set.

The house config lives at `~/.claude/templates/go/.golangci.yml` and is already valid v2.
Worth adding: `exptostd` and `modernize` (they mechanically enforce the un-learn list above),
`gofumpt` in place of `gofmt` (goimports already implies gofmt, so enabling both is redundant),
and `gosec` exclusion of `G115` (int-conversion overflow — fires on nearly every `int → int32`).

**Staticcheck does not need a separate binary** — golangci-lint bundles it.

### go fix — the modernizer

Repurposed in 1.26. `go fix -diff ./...` to preview, `go fix ./...` to apply. Fixers include
minmax, rangeint, stringscut, newexpr, forvar, any, mapsloop, hostport, inline. **This is the
fastest way to strip outdated patterns from a codebase you just inherited.** It also supports
`//go:fix inline` for deprecating your own internal helpers across a monorepo.

### Security

```bash
govulncheck ./...     # reachability-based: it only reports vulns your code actually calls
gosec ./...           # via golangci-lint day to day; standalone in CI for SARIF
go vet ./...          # zero-dependency check worth keeping in the Makefile
```

`govulncheck` has near-zero false positives — a finding is real. Run it **on every PR and on
a nightly cron**, because the vulnerability database changes even when your code doesn't.

## Modules and supply chain

**Minimal Version Selection** is why Go upgrades are boring: you get the maximum of the
minimums, never "whatever's newest." So `go get -u ./...` is a deliberate act, not routine
hygiene. Prefer `go get <module>@<version>` with a reason, plus `go get -u=patch ./...` for
security sweeps.

**Vendoring: no by default.** The module proxy plus a warm CI cache covers reproducibility,
and `vendor/` adds thousands of lines to every dependency diff. Deviate for air-gapped builds,
a patch you can't upstream, or a regulator who wants source in-repo — and then make
`-mod=vendor` mandatory in CI so the two can't drift.

**Dependency discipline.** The stdlib now covers routing, structured logging, UUIDs, fast
JSON, CSRF, and concurrency testing — each removes a formerly-standard dependency. A direct
dependency deserves a one-line justification in the PR. Anything under ~200 lines you'd have
to audit anyway, write yourself. `go list -m all | wc -l` is the number to watch at handover.

**Hygiene:** commit `go.sum`; CI fails on a dirty module state via `go mod tidy -diff`; use
`GOPRIVATE=github.com/yourorg/*` for private modules and never `GOFLAGS=-insecure`.

**The incident worth remembering.** A backdoored typosquat of `boltdb/bolt` was published in
2021 and discovered in 2025. The attacker let the Go module proxy cache it permanently, then
**rewrote the upstream GitHub tags to point at clean code**. For three years, auditing the
GitHub repo showed nothing while `go get` served the backdoor from cache. The lesson is
specific: **the module proxy's immutable cache is a security property that cuts both ways —
reviewing a dependency's GitHub repo does not tell you what `go build` actually compiled.**
Audit `go.sum` and the module zip, not the repo, and check module paths character by character
on first add. Typosquats differ by a hyphen.

## Two sharp edges

**`encoding/json/v2` is on by default in 1.27**, and it **rejects invalid UTF-8 and duplicate
object keys** that v1 silently accepted. A client API that has been quietly tolerating
malformed input from a mobile client will start returning errors the day you bump to
`go 1.27`. Escape hatch: `GOEXPERIMENT=nojsonv2`. Check this before any 1.27 upgrade on a live
service.

**The goroutine-leak profile went stable in 1.27** — `/debug/pprof/goroutineleak` finds
goroutines blocked on unreachable channels, mutexes, and condvars using GC reachability, at
zero cost when unused. For a team that inherits other people's Go services, this is the
highest-value diagnostic in the 1.26/1.27 window.
