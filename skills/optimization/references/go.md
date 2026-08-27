# Go performance

Verified 2026-08-26 against Go 1.27.0 (released 2026-08-19). Sized for 1–4 vCPU on a Heroku dyno,
DO droplet, or EC2 instance at single-digit to low-hundreds RPS — not for a thousand-core fleet.

## Contents

- The three things that dominate
- Priority order
- Making pprof reachable safely
- Which profile answers which question
- Benchmarking
- Allocation
- The runtime knobs
- Concurrency
- The HTTP layer
- What NOT to optimize

## The three things that dominate

**1. The database is the bottleneck, not Go.** For a chi/sqlc/pgx CRUD service, the overwhelming
majority of p95 is Postgres — an N+1, a missing index, a seq scan, or pool exhaustion. This is
borne out in practice: performance incidents land on the query layer far more often than in Go code.

**The free diagnostic:** pull a CPU profile. **If it's mostly runtime, syscall, and idle, the
service is I/O-bound and no amount of Go tuning will move the number.** That's not a failed
profile — it's the answer. Go to `database.md`.

**2. `GOMEMLIMIT` is the highest value-per-keystroke change available.** One env var. It converts
"the dyno gets OOM-killed at 3am" into "the GC works a bit harder." If only one thing from this
file survives, make it this.

**3. Upgrade Go.** ⚠️ **Check your pins first — it is common to find Dockerfiles still pinning
`golang:1.25-alpine`, and eight `go.mod` files declare 1.25 — which is EOL.** Bumping to 1.27 hands
you Swiss Tables maps, the Green Tea GC, 30% cheaper cgo calls, up to 30% cheaper small
allocations, and significantly faster JSON decoding. **That is worth more than a week of hand
micro-optimization and costs one line.**

| Version  | Free performance                                                                                       |
| -------- | ------------------------------------------------------------------------------------------------------ |
| **1.24** | Swiss Tables maps, new runtime mutex — "2–3% on average" CPU across representative benchmarks          |
| **1.25** | **Container-aware `GOMAXPROCS`**; more slice backing stores on the stack; smaller binaries             |
| **1.26** | **Green Tea GC by default — 10–40% less GC overhead**; cgo call overhead −30%; `B.Loop` inlining fix   |
| **1.27** | Size-specialized malloc (small allocations up to 30% cheaper); **JSON unmarshal significantly faster** |

⚠️ Two upgrade gotchas: Go 1.27's new JSON implementation can be opted out with
`GOEXPERIMENT=nojsonv2`, and `compress/flate` output **may differ byte-for-byte from 1.26** — which
breaks golden-file tests that hash compressed output.

## Priority order

**Tier 0 — do without a symptom, on every service:**

1. Fix the queries (`database.md`).
2. Set `GOMEMLIMIT` to ~85% of the container limit.
3. Upgrade Go.
4. Propagate `r.Context()` into every DB and outbound call; set server and client timeouts.

**Tier 1 — when you have a symptom:**

5. Make pprof reachable safely, and pull a profile _before_ editing code.
6. Fix `MaxIdleConnsPerHost` on outbound clients — the default is **2**.
7. Bound fan-out with `errgroup.SetLimit`, sized to the pgx pool.
8. gzip JSON responses.

**Tier 2 — only with a profile pointing at the exact line:** allocation reduction, `GOGC`,
`sync.Pool`, contention work.

## Making pprof reachable safely

⚠️ **Most Go services have no pprof endpoint at all.** That's why "which endpoint is slow" is
currently unanswerable — bootstrap this first.

**DEFAULT: bind a second server to `127.0.0.1:6060` and reach it through a tunnel. Never mount
pprof on the public router.**

```go
import _ "net/http/pprof" // registers on http.DefaultServeMux as a side effect

func init() { runtime.SetMutexProfileFraction(5) } // cheap; leave on in production

func startDebugServer() {
	go func() {
		srv := &http.Server{
			Addr:              "127.0.0.1:6060", // NOT ":6060", NOT "0.0.0.0"
			Handler:           http.DefaultServeMux,
			ReadHeaderTimeout: 5 * time.Second,
		}
		_ = srv.ListenAndServe()
	}()
}
```

⚠️ **`:6060` binds all interfaces.** On an EC2 instance or droplet with a permissive security group
that is a public, unauthenticated `/debug/pprof/` — leaking source paths, command line, and
goroutine stacks, and handing anyone a free DoS lever (`?seconds=3600` ties up the process).
Because you use chi, importing the package alone does nothing to your public router, which is good
— but it also means you must serve `DefaultServeMux` somewhere deliberate.

**Pulling a profile:**

```bash
# Heroku — the router only exposes $PORT, but Exec tunnels arbitrary dyno ports
heroku ps:forward 6060 -a your-app
# DO / EC2
ssh -N -L 6060:127.0.0.1:6060 user@host

go tool pprof -http=: http://localhost:6060/debug/pprof/profile?seconds=30
```

Heroku Exec caveats: not available for one-off dynos, **max 1 hour per connection**, and it
forwards to one specific dyno — so on a multi-dyno app you're profiling a single replica.

**Cheapest possible first look, no tunnel:** set `GODEBUG=gctrace=1` and read the logs. Two minutes
tells you whether GC is even in the picture.

⚠️ **`go tool pprof -http` needs graphviz for the graph view, and it isn't installed on this
machine.** `brew install graphviz`, or stick to the flame graph and `top`/`list`, which work
without it.

**Reading it:** `-http=:8080` for the web UI (Top, Graph, **Flame Graph**, Peek, Source) ·
`-diff_base=before.pprof after.pprof` to **prove an optimization worked in production** ·
`list <regex>` for annotated source, which needs the binary built at the same commit · `top -cum`.

**flat vs cum:** flat is the function's own code — high flat on a leaf means optimize that
function. High cum on a mid-tree node means the win is deleting or short-circuiting the whole
subtree, which is usually bigger.

## Which profile answers which question

| Profile            | Endpoint                          | Answers                                            | Enable?                   |
| ------------------ | --------------------------------- | -------------------------------------------------- | ------------------------- |
| CPU                | `/debug/pprof/profile?seconds=30` | Why is the CPU pegged — where **on-CPU** time goes | No                        |
| Heap (in-use)      | `/debug/pprof/heap`               | Why is RSS climbing — live objects, **leaks**      | No                        |
| Heap (allocated)   | `/debug/pprof/allocs`             | Why is GC busy — **allocation pressure**           | No                        |
| Goroutine          | `/debug/pprof/goroutine?debug=2`  | Why do I have 40k goroutines — full stacks         | No                        |
| **Goroutine leak** | `/debug/pprof/goroutineleak`      | Which goroutines can **provably never** wake up    | **Go 1.27+, GA**          |
| Mutex              | `/debug/pprof/mutex`              | Why is CPU idle under load — lock contention       | `SetMutexProfileFraction` |
| Block              | `/debug/pprof/block`              | Time blocked on sync primitives and timer channels | `SetBlockProfileRate`     |
| Trace              | `/debug/pprof/trace?seconds=5`    | Scheduler behaviour, GC timing, poor parallelism   | No                        |

⚠️ **A CPU profile shows where the program burns cycles, not where it waits.** An endpoint taking
2 seconds because Postgres took 2 seconds shows up as **nothing**. That is the correct signal.

⚠️ **heap vs allocs is the other one people get wrong.** `/heap` defaults to `inuse_space` — what's
alive now, your **leak detector**. `/allocs` is cumulative since start — your **GC-pressure
detector**. Chasing a leak with `alloc_space` wastes an afternoon.

**Two genuinely new tools:** the **`goroutineleak` profile (GA in 1.27)** proves a goroutine can
never wake — a proof, not a heuristic, and it catches the classic early-`return` that strands
senders on an unbuffered channel. And **`runtime/trace.FlightRecorder` (1.25)** keeps an in-memory
ring buffer you dump when something exceeds its budget — the right answer to "a rare latency spike
I can never catch in a 30-second capture."

**Overhead:** mutex profiling at fraction 5 is fine permanently. ⚠️ **Block profiling is not** —
enable for a capture, then disable. Collect one profile at a time; they interfere.

## Benchmarking

⚠️ **There is exactly one `func Benchmark` in this entire estate, and it benchmarks a string guard
— nothing on a request path.**

**DEFAULT: `for b.Loop() { … }`** (Go 1.24+), not `for i := 0; i < b.N; i++`. It runs the function
once per `-count` so setup happens once, and **keeps parameters and results alive**, preventing the
compiler from optimizing the loop body away — the number one source of "my function runs in 0.3ns."

```go
func BenchmarkRenderRows(b *testing.B) {
	rows := loadFixture(b) // once per -count, not per iteration
	b.ReportAllocs()
	for b.Loop() {
		_ = renderRows(rows)
	}
}
```

⚠️ **Version caveat:** in Go 1.24 and 1.25, `B.Loop` prevented inlining of the loop body, which
could cause unanticipated allocation and slower numbers. **Fixed in 1.26** — another reason to
upgrade off 1.25.

**benchstat is non-negotiable.** ⚠️ **It isn't installed:**
`go install golang.org/x/perf/cmd/benchstat@latest`.

```bash
go test -run=xxx -bench=BenchmarkFoo -count=20 ./... > old.txt
# apply the change
go test -run=xxx -bench=BenchmarkFoo -count=20 ./... > new.txt
benchstat old.txt new.txt
```

It uses **median and the Mann-Whitney U-test** at α=0.05 — non-parametric, which is correct since
latency isn't normal. ⚠️ **A `~` in the delta column means no statistically significant
difference. That's a REVERT, not "probably a small win."**

Three rules that matter more than the tool: **pick a run count (≥10, ideally 20) and stick to it**
— rerunning until you get significance is p-hacking · run on an **otherwise idle machine** ·
**interleave** old and new runs rather than batching, or a warming laptop hands you a fake 8%
regression.

## Allocation

```bash
go build -gcflags='-m' ./internal/foo    # what escapes
go build -gcflags='-m=2' ./internal/foo  # with reasons
```

**What causes a heap escape:** returning a pointer to a local · ⚠️ **putting a value in an
interface** — this is the sneaky one, and it's why `fmt.Sprintf`, `log.Printf`, and `slog` with
`any` args allocate inside a hot loop when nothing looks like it should · sending a pointer on a
channel · capturing in a closure that outlives the frame · `append` past capacity.

⚠️ **Stale knowledge warning:** Go 1.25 and 1.26 both improved stack allocation of slice backing
stores. If you learned escape rules before 1.25, re-run `-m` before believing them.

**The boring wins, ranked:** `make([]T, 0, n)` when you actually know n · `strings.Builder` with
`Grow` for loop concatenation (`a + b + c` outside a loop is fine) · learn the three conversions
where the compiler already elides the copy — `m[string(b)]`, `string(b) == s`, `for range
string(b)`.

⚠️ **Never use `unsafe.String`/`unsafe.SliceData` to skip a copy in application code.** The copy is
nanoseconds; the aliasing bug is a data-corruption incident.

**`sync.Pool` is worth it** only when the object is a large, roughly uniform buffer, allocation is
high and concurrent, and an `alloc_space` profile names that exact site. ⚠️ **It's cargo cult** when
pooling small structs, or anything holding pointers into a big graph (a memory leak with extra
steps). And ⚠️ **pooling without a complete reset is a security bug, not a performance bug** — a
`[]byte` handed back with another tenant's data still in it. Cap the buffer size on `Put`, or one
40MB request permanently inflates the pool.

**Say this out loud:** Green Tea (1.26) cut GC overhead 10–40% and 1.27's size-specialized malloc
made small allocations up to 30% cheaper. **The payoff from allocation micro-tuning has gone down
over the last two releases.** Every `sync.Pool` recommended in a 2021 blog post deserves
re-measurement.

## The runtime knobs

### `GOMEMLIMIT` — the one that matters

**DEFAULT: ~85% of the container limit, on every deployed service, before you profile anything.**

```
Heroku 512MB dyno  → GOMEMLIMIT=440MiB
Heroku 1GB (2x)    → GOMEMLIMIT=880MiB
2GB droplet        → GOMEMLIMIT=1700MiB
```

⚠️ Suffixes are powers of two — `MiB`, `GiB`. **`GOMEMLIMIT=512MB` is not valid.**

**Why:** at default `GOGC=100` the heap grows to roughly twice the live set before collecting, and
the GC has no idea your dyno dies at 512MB. A traffic spike pushes past it and the kernel kills you
— the GC never got a chance to react. `GOMEMLIMIT` is a **soft** limit: as the heap approaches it,
GC runs more often and returns memory more aggressively. You trade a few percent of CPU for not
dying.

⚠️ **Scope caveat:** the limit covers memory the Go runtime manages. It **excludes** the binary, OS
kernel memory, cgo allocations, and mmap'd regions. Leave 5–10% headroom; drop to 75–80% if you use
cgo.

**Don't** set it when the process isn't the sole memory consumer on the box, or to avoid OOM when
already close to the limit — that replaces an OOM risk with a severe-slowdown risk. The runtime
bounds the death spiral at roughly 50% of CPU time (so at most ~2× slower), but 2× slower is still
an outage. **If GC CPU climbs after setting the limit, that's a leak signal, not a tuning problem.**

### `GOGC`

**DEFAULT: leave at 100.** Touch it only when a CPU profile shows real time in
`runtime.gcBgMarkWorker`, `runtime.gcAssistAlloc`, or `runtime.mallocgc`.

Doubling `GOGC` roughly doubles heap overhead and halves GC CPU. If GC is genuinely 10%+ of CPU and
you have memory headroom, `GOGC=200` **paired with `GOMEMLIMIT`** is the safe version.

⚠️ **Raising `GOGC` without `GOMEMLIMIT` is one of the most reliable ways to get OOM-killed.** And
while `GOGC=off` + `GOMEMLIMIT` is theoretically optimal for a small stable heap, it's a cliff —
recommend `GOGC=200` instead for anyone without a memory dashboard.

### `GOMAXPROCS` — container awareness landed in 1.25

On Linux, the runtime now **considers cgroup CPU bandwidth limits** and periodically updates if
they change. Automatically disabled if you set the env var or call `runtime.GOMAXPROCS()`.

**Consequence: on Go ≥1.25 in a container with a CPU limit, you can drop the `automaxprocs`
dependency.** It reads _limits_, not _requests_.

**DEFAULT: don't set it. Instead, log `runtime.GOMAXPROCS(0)` at startup on every deploy target.**
Heroku dynos are containers on shared hosts, and historically Go saw the _host's_ CPU count on a
dyno entitled to a fraction of a core — spawning far too many Ps and hurting tail latency. 1.25
fixes this only if the dyno's cgroup carries a bandwidth limit. That's a 30-second empirical check:
log it, deploy, read the log.

**`GOMAXPROCS` above your actual entitlement never buys throughput** — it buys scheduler churn and
worse p99.

## Concurrency

**Goroutines help** for independent I/O-bound work. **They hurt** for CPU-bound work you're already
parallel on, and — ⚠️ **the number one mistake in this exact stack** — **for anything that takes a
pgx connection.** Fan out N goroutines each running a query with N > pool size and you've converted
parallelism into a queue, plus a wave of context-deadline failures from goroutines waiting for a
connection they'll never get.

**Rule: bound every fan-out to ≤ your pgx pool size, with headroom.**

```go
g, ctx := errgroup.WithContext(r.Context())
g.SetLimit(8) // ≤ pool size
for _, id := range ids {
	g.Go(func() error { return processOne(ctx, id) })
}
if err := g.Wait(); err != nil { ... }
```

`SetLimit` makes `Go` **block** rather than error — that's your backpressure. `TryGo` gives you
shed-load semantics instead. ⚠️ **`Wait` returns only the first error** — if you need all of them,
collect them yourself; errgroup will not `errors.Join` for you, and people are repeatedly surprised.

**Worker pools are mostly unnecessary in an HTTP service** — `net/http` already gives you a
goroutine per request, so a pool behind it just adds a queue and a latency floor.

**`sync.Map` vs plain map + mutex:** the stdlib doc is blunt — _"Most code should use a plain Go map
instead, with separate locking."_ It's optimized for exactly two cases: write-once-read-many caches
that only grow, and goroutines working on **disjoint key sets**. **DEFAULT: plain map + mutex; shard
it if provably hot.** ⚠️ `sync.RWMutex` is not a free upgrade either — for short critical sections
`RLock` contends on shared state and can be _slower_ than a plain `Mutex`.

**The symptom that says "look at the mutex profile": load up, latency up, but CPU not saturated.**
No CPU profile will explain that.

**False sharing** is real and almost certainly not your problem on 2 vCPUs.

## The HTTP layer

⚠️ **The single biggest trap: `MaxIdleConnsPerHost` defaults to 2.** `DefaultTransport` sets
`MaxIdleConns: 100` across _all_ hosts but leaves per-host at the default of **2**. If your service
calls one upstream — Stripe, an internal API, an LLM provider — with any concurrency, you keep two
idle connections and pay a fresh TCP dial plus TLS handshake for everything beyond that. **That's
50–200ms of pure latency per call, invisible in a CPU profile, and it looks like "the upstream is
slow."**

```go
var httpClient = &http.Client{
	Timeout: 10 * time.Second, // http.Client has NO default timeout
	Transport: &http.Transport{
		Proxy:                 http.ProxyFromEnvironment,
		DialContext:           (&net.Dialer{Timeout: 5 * time.Second, KeepAlive: 30 * time.Second}).DialContext,
		ForceAttemptHTTP2:     true,
		MaxIdleConns:          100,
		MaxIdleConnsPerHost:   100, // ← the fix
		IdleConnTimeout:       90 * time.Second,
		TLSHandshakeTimeout:   5 * time.Second,
		ExpectContinueTimeout: 1 * time.Second,
		ResponseHeaderTimeout: 5 * time.Second, // fail fast on a hung upstream
	},
}
```

**Reuse one client process-wide** — a Transport per request is a classic leak, each carrying its own
idle pool that's never reused. **Drain the body, don't just close it**: `io.Copy(io.Discard,
resp.Body)` before `Close()` is what deterministically returns the connection to the pool.

**Server timeouts:** the `http.Server` zero value has none, so an idle or slow client holds a
connection indefinitely. Set `ReadHeaderTimeout` (Slowloris), `ReadTimeout`, `WriteTimeout`,
`IdleTimeout`. ⚠️ **`WriteTimeout` is a global cap that breaks streaming, SSE, and long downloads** —
use `http.NewResponseController(w).SetWriteDeadline(...)` to override per-handler.

**Context propagation is the highest-value item here.** `r.Context()` cancels when the client
disconnects. Pass it into every pgx call and outbound request. Without it, a mobile client gives up
after 3 seconds while your query runs for 60, **holding a pool connection the whole time** — which
is exactly how one slow dependency consumes the entire pool and takes the service down.

**Response compression:** `net/http` has **no server-side gzip**. For a JSON API, gzipping above
~1KB is often a bigger real-world win than anything else in this file — JSON compresses 70–90%, and
on a mobile connection saving 200KB dwarfs every microsecond you might save in Go.

## What NOT to optimize

1. ⚠️ **Don't optimize Go when Postgres is the problem** — ~90% of the time in this stack.
2. **Don't add a cache before you've added an index.** A cache is a permanent correctness liability;
   an index is a one-line migration.
3. **Don't optimize before upgrading Go.**
4. **Don't micro-optimize string concatenation outside a loop.**
5. **Don't reach for `sync.Pool` without an `alloc_space` profile naming the exact site.**
6. **Don't swap `encoding/json` for a third-party encoder reflexively** — as of 1.27 unmarshal is
   significantly faster than the old implementation. Benchmark before adding the dependency.
7. **Don't tune `GOGC` without `GOMEMLIMIT`.**
8. **Don't build a worker pool in front of an HTTP handler.**
9. **Don't chase false sharing or cache-line padding on a 2-vCPU dyno.** That advice comes from
   people running thousand-core fleets.
10. **Don't optimize an endpoint that gets 4 requests a day.** Rank by **calls × latency**, never
    latency alone.
11. **Don't leave block profiling on in production.**
12. **Don't ship a "40% faster" claim on a comparison benchstat marks `~`.**
