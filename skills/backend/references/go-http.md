# Go HTTP and API layer

Verified 2026-08-26.

## Contents

- Stdlib changes worth knowing
- Router
- The OpenAPI contract
- Request handling
- The error contract
- Middleware and its order
- gRPC and Connect
- Realtime: WebSockets and SSE
- LLM endpoints in Go

## Stdlib changes worth knowing

- **Go 1.27: `encoding/json` is backed by the v2 implementation.** It now **rejects duplicate
  object keys and invalid UTF-8**. Payloads that used to decode will start returning 400 with
  no code change on your side. Escape hatch `GOEXPERIMENT=nojsonv2`, already slated for removal.
  Check this before upgrading a live service.
- **Go 1.25: `http.CrossOriginProtection`** — stdlib CSRF defense using `Sec-Fetch-Site` fetch
  metadata. No tokens, no session state. Replaces gorilla/csrf for cookie-auth browser APIs.
  Bearer-token APIs don't need it.
- **Go 1.26: `ServeMux` trailing-slash redirect moved 301 → 307** (preserves method and body).
  Anything caching the old 301 misbehaves.
- `httputil.ReverseProxy.Director` is deprecated in favour of `.Rewrite` — Director drops
  hop-by-hop header hygiene.
- Go 1.27 adds `httptest.NewTestServer` (in-memory, synctest-compatible), which makes
  deterministic tests for timeouts, retries, and SSE possible without real sleeps.

## Router

**Default for new services: `net/http` + chi + Huma.** stdlib `http.Server` and `http.Handler`
throughout, chi for routing and the middleware chain, Huma for handler registration so the
OpenAPI spec is a byproduct.

Bare `http.ServeMux` (1.22+) is genuinely sufficient if you want zero routing dependencies:

```go
mux.HandleFunc("GET /v1/projects/{id}", h.getProject)   // r.PathValue("id")
```

Three concrete things chi still adds over it: sub-router mounting with per-group middleware
(stdlib has no middleware concept at all), **route-pattern extraction**
(`chi.RouteContext(ctx).RoutePattern()`) which is what keeps metric and log cardinality from
exploding on `/projects/{id}`, and a maintained middleware set. chi is `http.Handler` in and
out, so adopting or dropping it is a local change.

**Where gin stands.** It has roughly 4x chi's stars and is the wrong pick for new client work:
763 open issues, one minor release in six months, a custom `*gin.Context` that isn't
`http.Handler`, and its own binding layer duplicating whatever OpenAPI tooling you adopt. Its
star count is a 2015–2020 artifact.

**In this codebase specifically:** gin is the installed base (seven repos), not the direction —
the two most recently designed services moved to chi, and the newest scaffold uses stdlib
ServeMux. **Keep gin where it already exists**; a migration is rarely worth billing a client for.
Use chi + Huma for new services.

Avoid **fiber** for client API work: fasthttp means no HTTP/2 and no `http.Handler` compat, and
the performance argument is irrelevant when a Postgres query dominates the request. **echo v5**
is defensible if a team knows it, but the v5 bump silently changed client-IP extraction behind
a proxy.

## The OpenAPI contract

The right framing: **the spec must be a build artifact that cannot disagree with the server**,
not a document someone maintains.

| Posture                                     | Drift risk                                                      |
| ------------------------------------------- | --------------------------------------------------------------- |
| Code-first, spec generated (Huma)           | None structurally — spec derives from the types the server uses |
| Spec-first, server generated (oapi-codegen) | None — handlers don't compile if they don't match               |
| Annotation comments (swaggo)                | **High** — comments are unchecked prose                         |

**Default: Huma, code-first, mounted on chi.** It emits **OpenAPI 3.1**, which matters
specifically for the TypeScript pipeline: 3.1 is a strict JSON Schema 2020-12 superset, and
`openapi-typescript` produces far better types from it (correct nullability, `const`, proper
unions) than from 3.0's bolted-on `nullable: true`. Huma also emits RFC 9457 problem details by
default, so the error contract lands in the spec and the TS client gets typed errors free. Its
bring-your-own-router adapters mean you can register three endpoints with Huma and leave the
rest of an inherited repo alone.

```go
router := chi.NewMux()
api := humachi.New(router, huma.DefaultConfig("Acme API", "1.0.0"))

type GetProjectInput struct {
    ID     string   `path:"id" format:"uuid"`
    Expand []string `query:"expand" enum:"members,tasks"`
}
type GetProjectOutput struct{ Body Project }

huma.Register(api, huma.Operation{
    OperationID: "getProject",          // becomes the TS client method name
    Method:      http.MethodGet,
    Path:        "/v1/projects/{id}",
    Errors:      []int{404, 403},
}, func(ctx context.Context, in *GetProjectInput) (*GetProjectOutput, error) {
    p, err := svc.Get(ctx, in.ID)
    if errors.Is(err, store.ErrNotFound) {
        return nil, huma.Error404NotFound("project not found")
    }
    if err != nil { return nil, err }
    return &GetProjectOutput{Body: p}, nil
})
```

**Set `OperationID` on every operation.** Generators derive method names from it; blank produces
garbage like `getV1ProjectsById`.

### The CI gate that makes the guarantee real

Code-first removes structural drift, but the frontend should generate from a reviewed file, not
a live server:

```bash
go run ./cmd/api openapi > api/openapi.yaml
git diff --exit-code api/openapi.yaml     # CI fails if the committed spec is stale
```

A backend change that alters the contract then cannot merge without the spec change in the same
PR. **This gate is the part most teams skip, and it's what turns the guarantee from theoretical
into real.**

**Deviate to `oapi-codegen` when the spec is a negotiated contract** — a client supplies it,
multiple teams consume it, or it's written before implementation. Strong second choice, not a
fallback. Always set `strict-server: true`; that's what makes the compiler enforce the spec:

```go
// non-strict — you're on your own
FindPets(w http.ResponseWriter, r *http.Request, params FindPetsParams)
// strict — compiler enforces the contract
FindPets(ctx context.Context, req FindPetsRequestObject) (FindPetsResponseObject, error)
```

⚠️ **Do not use swaggo/swag for new work.** v1 emits Swagger 2.0 only — a dead spec version that
needs a lossy conversion before `openapi-typescript` can read it. v2 has been stuck in RC for
over seven months with 475 open issues. And the annotation model is structurally drift-prone:
`// @Success 200 {object} Project` is a comment, and nothing checks it against what the handler
returns. Migration path from an inherited swag repo: generate the spec once, feed it to
oapi-codegen spec-first, delete the annotations.

## Request handling

**Let the API layer decode and validate from the schema.** Don't hand-roll, and don't add
`go-playground/validator` to a Huma service — its struct tags would duplicate the schema, which
is exactly the drift you're removing. validator is still right _outside_ the HTTP boundary, for
domain invariants and config.

When you must decode manually:

```go
func decodeJSON[T any](w http.ResponseWriter, r *http.Request) (T, error) {
    var v T
    r.Body = http.MaxBytesReader(w, r.Body, 1<<20)  // MUST wrap before decoding
    dec := json.NewDecoder(r.Body)
    dec.DisallowUnknownFields()
    if err := dec.Decode(&v); err != nil { return v, err }
    if dec.More() {                                  // rejects `{"a":1}{"b":2}`
        return v, errors.New("body must contain a single JSON object")
    }
    return v, nil
}
```

`MaxBytesReader` needs the `ResponseWriter` so it can kill the connection rather than let a
client stream gigabytes. **An unbounded streaming read is a memory DoS.**

**File uploads:** over a few MB, prefer **presigned S3/GCS upload URLs** so the file never
transits the Go service. If you do accept multipart, `r.ParseMultipartForm` spills past
`maxMemory` to temp files **you must clean up** — `defer r.MultipartForm.RemoveAll()`.

**Content negotiation:** JSON only unless a client requires otherwise. Serving XML "just in
case" is unpaid complexity.

## The error contract

**RFC 9457 Problem Details** (which obsoletes 7807) is the 2026 norm, media type
`application/problem+json`. It's Huma's default and what Spring Boot and ASP.NET Core emit, so
client teams recognize it.

```json
{
  "type": "https://api.acme.com/errors/insufficient-credits",
  "title": "Insufficient credits",
  "status": 402,
  "detail": "Account has 3 credits; this operation requires 10.",
  "errors": [
    { "location": "body.quantity", "message": "expected integer >= 1" }
  ]
}
```

**`type` is the field that matters for the TypeScript client.** `title` and `detail` are human
prose that will change; `type` is the stable URI the frontend switches on. Enumerate the values
as a Go constant set and register them in the spec so `openapi-typescript` emits a union the
frontend can match exhaustively. Most teams get the envelope right and _still_ ship an untyped
error story because `type` is left as the default `about:blank`, forcing the frontend to
string-match `detail`.

**Status discipline:** 400 malformed syntax · 422 well-formed but semantically invalid · 401
unauthenticated · 403 forbidden · 404 not found, or deliberately masking a 403 · 409 state
conflict · 412/428 optimistic concurrency · 429 always with `Retry-After` · 503 with
`Retry-After` for shed load. **Never 200 with `{"error": ...}`** — it defeats the TS client,
retry middleware, CDNs, and monitoring at once. Never leak internal errors into `detail`; log
the full chain with the request ID and return the ID.

⚠️ **Inherited-port caveat.** Several services here were ported from Django/DRF or FastAPI and
are deliberately wire-compatible with their predecessor, shipping `{"detail": ...}` shapes. That
is an inherited constraint, not a choice. **Do not "fix" the error shape mid-port** — it breaks
the frontend that was written against the Python API. Adopt RFC 9457 for new services and at a
deliberate version boundary.

**Pagination: cursor by default.** Offset is O(n) in Postgres (`OFFSET 10000` still scans 10,000
rows) and silently skips or duplicates rows when the set mutates mid-scan, which it always does
in a live app. Encode the last row's sort key plus a tiebreaker ID opaquely — never a bare
offset, because clients will parse and increment it.

```sql
WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT $3
```

**Idempotency keys** on any POST that moves money, sends a message, or provisions a resource.
Three cases, and the third is the one people miss:

1. Key unseen → execute, store result.
2. Key seen, request hash matches → replay the stored response.
3. **Key seen, request hash differs → 422.** Same key with a different payload is a client bug;
   silently replaying the old result is worse than failing.

Insert the key row **in the same transaction as the business write**, or the pattern guarantees
nothing under concurrency. A unique constraint on the key gives you mutual exclusion for free.

## Middleware and its order

```go
r.Use(middleware.RequestID)                  // 1
r.Use(middleware.RealIP)                     // 2  ONLY behind a trusted proxy
r.Use(corsMW)                                // 3  early
r.Use(slogRequestLogger(logger))             // 4
r.Use(middleware.Recoverer)                  // 5
r.Use(otelhttp.NewMiddleware("api"))         // 6
r.Use(middleware.Timeout(30*time.Second))    // 7  context deadline, NOT TimeoutHandler
r.Use(maxBodyBytes(1 << 20))                 // 8
r.Use(httprate.LimitByIP(100, time.Minute))  // 9
r.Use(authMW)                                // 10
r.Use(middleware.Compress(5))                // 11
```

**Three of those orderings are decisions, not taste:**

1. **CORS before auth and before rate limiting.** If a 401 or 429 leaves without
   `Access-Control-Allow-Origin`, the browser reports an opaque CORS failure and the frontend
   never sees the real status. This is the most common CORS bug there is, and because it only
   appears on the error path it survives testing.
2. **Recoverer inside the logger.** The logger's deferred write then records the 500 it
   produced. Flipped, panics vanish from the access log.
3. **Rate limit before auth** for IP limits, with a second limiter after auth for per-user
   quotas. An unauthenticated flood must be rejected before you spend a token verification on it.

**Use `middleware.Timeout`, never `http.TimeoutHandler`** — TimeoutHandler buffers the entire
response in memory before writing, which breaks SSE and streaming outright.

```go
srv := &http.Server{
    ReadHeaderTimeout: 5 * time.Second,   // Slowloris defense — set this even if nothing else
    ReadTimeout:       15 * time.Second,
    WriteTimeout:      30 * time.Second,  // MUST be 0 on a streaming server
    IdleTimeout:       120 * time.Second,
    MaxHeaderBytes:    1 << 20,
}
```

**Log the route pattern, never `r.URL.Path`** — raw paths blow up metric cardinality and leak
IDs and tokens into logs.

⚠️ **Any middleware wrapping `http.ResponseWriter` must implement `Unwrap() http.ResponseWriter`.**
Without it `http.NewResponseController(w).Flush()` returns `ErrNotSupported` and **SSE silently
stops streaming** — it buffers everything and delivers at the end, which presents as "the LLM is
slow" rather than as a bug. chi's `WrapResponseWriter` does this correctly; hand-rolled wrappers
usually don't.

⚠️ **`RealIP` only behind a proxy you control.** Directly exposed, any client forges
`X-Forwarded-For` and defeats every IP rate limit and audit log you have.

## gRPC and Connect

**Default: stay on REST + OpenAPI.**

Connect is good technology — one Go server accepting gRPC, gRPC-Web, and Connect simultaneously,
with a protocol that's plain HTTP POST with JSON bodies so it stays curl-able. But the cost is
an all-or-nothing ecosystem commitment, and the constraints here work against it: **protobuf
becomes the source of truth, replacing OpenAPI**, so the `openapi-typescript` pipeline and the
committed-spec CI gate get replaced rather than extended. Client handoff also gets harder — a
client's next vendor can consume an OpenAPI spec with any language's tooling.

One protocol you can debug with curl and hand to anyone beats a marginally better-typed one only
your toolchain speaks.

**Deviate** for Go-to-Go internal service traffic with no browser, or when bidirectional
streaming is a core primitive.

## Realtime: WebSockets and SSE

⚠️ **The WebSocket recommendation has changed. `gorilla/websocket` has had zero commits in
twelve months** despite not being archived, and its README still claims API stability with no
deprecation notice. Treat it as **feature-complete but unmaintained** — fine to leave in a
working codebase, wrong for new work, and a liability if a protocol-level CVE lands.

**Default: `coder/websocket`** (formerly nhooyr.io/websocket). Context-aware API (`c.Read(ctx)`)
that composes with Go cancellation instead of fighting it, small surface, net/http-native.

**For LLM streaming, use SSE, not WebSockets.** Token streaming is unidirectional and the user's
next message is a fresh POST. SSE gives you plain HTTP that works through every proxy and
corporate firewall, automatic browser reconnect with `Last-Event-ID`, no connection state to
scale across instances, and trivial curl debugging. The Vercel AI SDK expects SSE anyway.

```go
h := w.Header()
h.Set("Content-Type", "text/event-stream")
h.Set("Cache-Control", "no-cache")
h.Set("X-Accel-Buffering", "no")   // nginx buffers text/event-stream by default
w.WriteHeader(http.StatusOK)

rc := http.NewResponseController(w)
_ = rc.SetWriteDeadline(time.Time{})   // clear the server WriteTimeout for this request

tick := time.NewTicker(15 * time.Second)   // heartbeat against idle proxy reaping
defer tick.Stop()
for {
    select {
    case <-r.Context().Done():   // client disconnected — stop work, cancel upstream
        return
    case <-tick.C:
        io.WriteString(w, ": ping\n\n")
        if err := rc.Flush(); err != nil { return }
    case ev, ok := <-events:
        if !ok { return }
        if err := send(ev); err != nil { return }
    }
}
```

**Four things break SSE in production, and all of them present as "streaming doesn't work"
rather than as an error:**

1. `http.Server.WriteTimeout` kills the stream at N seconds.
2. Compression middleware buffers — exclude SSE routes from `Compress`.
3. `http.TimeoutHandler` buffers the whole response.
4. Middleware wrapping `ResponseWriter` without `Unwrap()` breaks `Flush()`.

Always honour `r.Context().Done()` — a disconnected browser must cancel the upstream LLM call,
or you keep paying for tokens nobody receives.

**Scaling WebSockets across instances** needs a bus, since connections pin to one process. Redis
Pub/Sub is the default (fire-and-forget: correct for presence and typing indicators); Redis
Streams when a client reconnecting after a gap must receive what it missed; Postgres
LISTEN/NOTIFY is fine at small scale but has an 8KB payload cap. Design so a dropped connection
is always recoverable: on reconnect the client refetches current state rather than replaying
deltas from an unknown point.

## LLM endpoints in Go

**Go is the right place for the LLM layer. Use the official vendor SDKs directly, no framework.**

The work here is: build a prompt, call an HTTP API, stream tokens back, run a tool-calling loop
against your own database. That's I/O orchestration, Go's strongest suit — not numerical work.
A Python sidecar would add a second deployment, a network hop on the latency-critical streaming
path, and duplicate copies of auth and domain models. **The tools the model calls are your
existing service methods**, and keeping them in-process is the whole advantage. Deviate only for
actual ML: local inference, in-process embeddings, or a hard dependency with no Go equivalent.

⚠️ **Skip `langchaingo`** — pre-1.0, no release since Oct 2025, ~21 commits in twelve months. It
abstracts over an API surface that changes faster than the abstraction tracks, so you inherit lag
on exactly the features you want. The official SDKs are better maintained than the framework
wrapping them.

**For model IDs, parameters, thinking config, and streaming specifics, load the `claude-api`
skill** rather than hardcoding values here — that surface moves fast and is documented there.
The durable rules: stream any request with a large `MaxTokens` (non-streaming hits HTTP
timeouts), always bound a tool-calling loop with a max-iterations count (an unbounded loop is a
runaway bill), append the assistant response to history **before** processing tool calls, and
return **all** tool results in a single user message — splitting them trains the model out of
parallel tool calls.

### The wire format the Vercel AI SDK expects

SSE with a required header, which a Go backend can speak natively:

- `x-vercel-ai-ui-message-stream: v1` plus `Content-Type: text/event-stream`
- Each line: `data: {"type":"<part-type>", ...}`
- Terminator: `data: [DONE]`

```
data: {"type":"start","messageId":"msg_01H..."}
data: {"type":"text-start","id":"t1"}
data: {"type":"text-delta","id":"t1","delta":"Hello"}
data: {"type":"text-end","id":"t1"}
data: {"type":"finish"}
data: [DONE]
```

Part types worth knowing: lifecycle (`start`, `finish`, `abort`), text, `reasoning-*`, tools
(`tool-input-start/delta/available`, `tool-output-available`, plus approval requests for
human-in-the-loop), **`start-step`/`finish-step` which are required for multi-step agentic flows
to render correctly**, `error`, and `data-<suffix>` for custom typed payloads the frontend
handles by name.

The mapping from the Anthropic stream is mechanical — block-start → `text-start`/`reasoning-start`/
`tool-input-start`, block-delta → the matching `-delta`, block-stop → `-end`, message-stop →
`finish` + `[DONE]`. Put it in one small `uiStream` type so the mapping lives in a single file.

If you'd rather not track the protocol, the frontend can use `TextStreamChatTransport` and
consume a plain text stream — at the cost of tool-call and reasoning rendering.
