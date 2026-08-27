# Go authentication, authorization, and API security

Verified 2026-08-26.

## Contents

- Authentication
- Passwords and passkeys
- Authorization
- Rate limiting
- CSRF and CORS
- SQL injection, where sqlc doesn't save you
- SSRF
- The OWASP API items that actually bite
- Compliance basics
- Version floors and abandoned projects

## Authentication

**Default for a Go backend serving both a web SPA and React Native:**

- **Web SPA: an opaque session token in a `__Host-` cookie, session state in Postgres. Not
  JWT.** Revocation is a `DELETE`, "log out all devices" is one query, a role change takes
  effect immediately, and there's no token-in-JS-land XSS surface. The universal argument for
  JWT — "stateless, no DB lookup" — describes a primary-key lookup in a database you're already
  querying. That is not your bottleneck, and trading instant revocation for it is a bad deal.
- **React Native: bearer tokens.** Short-lived access token **in memory**, refresh token in
  `expo-secure-store` / Keychain / Keystore — **never `AsyncStorage`, never MMKV** (MMKV is for
  hot-path non-secrets). **Rotate the refresh token on every use and detect reuse:** if one is
  presented twice, revoke the whole token family and force re-login. That's the control that
  makes a stolen refresh token survivable.

🚨 **The hybrid trap — the actual bug this pairing creates.** If the same routes accept _either_
a cookie or a bearer token, you have re-opened CSRF: an attacker's page triggers a
cookie-authenticated request and your bearer-friendly handler accepts it. **Either split the
routes (`/api/web/*` cookie-only vs `/api/*` bearer-only) or make the middleware refuse cookie
auth on bearer routes. One credential per route, enforced.**

```go
c, err := r.Cookie("__Host-session")

// Look up by a HASH of the token: a DB dump must not yield live sessions.
sum := sha256.Sum256([]byte(c.Value))
sess, err := a.q.GetSession(r.Context(), sum[:])

// Sliding expiry, written at most once a minute to avoid a write per request.
if time.Since(sess.LastSeenAt) > time.Minute {
    _ = a.q.TouchSession(r.Context(), sum[:])
}
```

**Cookie shape is non-negotiable:** `__Host-session`, `Secure`, `HttpOnly`, `SameSite=Lax`,
`Path=/`, **no `Domain`**. Rotate the session ID on privilege change (login, password change,
role change) — that's the fixation defense, one `DELETE` plus one `INSERT`.

**Deviate to a hosted IdP** (Clerk / Auth0 / WorkOS) when the client needs SSO/SAML for
enterprise buyers, SCIM provisioning, or a compliance story you don't want to own. Building SAML
yourself is weeks. Self-host Kratos or SuperTokens only for data-residency requirements — both
are real services to operate — and ⚠️ **Zitadel is AGPL-3.0, which needs a conversation with the
client before you touch it.**

**If you do use JWT:** pin the expected algorithm explicitly (`alg: none` and RS256→HS256
confusion are the classics), validate `iss`/`aud`/`exp`, and understand that **JWT revocation
doesn't exist** — a denylist checked on every request is a session table with worse ergonomics.
Keep access tokens ≤15 minutes so the revocation window is bounded.

**better-auth has no Go story** — it's a TypeScript library that owns your server. Don't let its
popularity pull it into the conversation.

## Passwords and passkeys

**argon2id, m=19456 (19 MiB), t=2, p=1, 16-byte salt, 32-byte key, PHC-encoded.** This is
OWASP's current first-line recommendation, and **OWASP has demoted bcrypt** — the cheat sheet
now says it "should only be used for password storage in legacy systems where Argon2 and scrypt
are not available."

⚠️ **Do not use the parameters in the `x/crypto/argon2` package docs** (`memory=2GiB,
threads=4`) — those are for key derivation, and 2 GiB per login is a trivial DoS.

⚠️ **The bcrypt 72-byte trap, and why the obvious fix is worse.** Old code and other languages
silently truncate at 72 bytes. The naive fix — `bcrypt(sha512(pw))` — is explicitly called _"a
dangerous practice and as secure as just using pure SHA-512"_ by OWASP, because bcrypt is
null-terminated (a hash starting `0x00` collapses to `bcrypt("")`) and because of **password
shucking**: a leaked SHA-512 of the same password from another breach reduces cracking to
breaking SHA-512. **Never pre-hash. If you think you need to, you should be on argon2id, which
has no length limit.**

`x/crypto/argon2` gives you `IDKey()` returning raw bytes — **no salt generation, no PHC
encoding, no verify, no constant-time compare.** You write that layer, and it's where
hand-rolled implementations go wrong. Two properties make it worth owning as a small package:

```go
// Verify is constant-time and reports whether the stored hash used weaker params,
// so the caller can transparently rehash on successful login.
func Verify(plain, encoded string, p Params) (needsRehash bool, err error) {
    got, salt, key, err := decode(encoded)
    cmp := argon2.IDKey([]byte(plain), salt, got.Time, got.Memory, got.Threads, uint32(len(key)))
    if subtle.ConstantTimeCompare(key, cmp) != 1 { return false, ErrMismatch }
    return got.Memory < p.Memory || got.Time < p.Time, nil
}
```

`needsRehash` makes parameter rotation a config change plus organic migration, and a prefix
switch (`$argon2id$` vs `$2`) makes inheriting a bcrypt database a non-event. In the login
handler, **burn comparable CPU on the user-not-found path** so response time doesn't leak
account existence.

**Passkeys: `go-webauthn/webauthn` is genuinely production-ready** and the only real choice in
Go. But **passkeys-only is not ready for general client work — not because of the library,
because of recovery.** An account whose user loses their device with no synced credential is
unrecoverable without an out-of-band channel, which is email, which is a password. You haven't
removed the password; you've hidden it and made it the weakest link.

**Default: argon2id password plus passkey as a first-class alternate login**, promoted after
first successful password login. Passkeys-only is fine for internal tools and managed-device
workforce apps where a human can re-enroll people.

Pitfalls worth encoding:

- ⚠️ **Set `RPID` to the apex domain from day one.** RP ID is baked into the credential at
  registration, so `app.example.com` produces credentials that will never work on
  `example.com` and **cannot be migrated** — unrecoverable without re-enrolling every user.
- ⚠️ **Never hard-fail on sign count.** Most platform authenticators return 0 always, so a `<=`
  check fails every login. Log and risk-score instead.
- **Store the BE/BS flags.** `BackupEligible: false` means device-bound, and a user with exactly
  one such credential and no recovery path is one lost phone from an unsolvable ticket.
- **`WebAuthnID()` must be opaque and random** — never the email or a sequential ID, since it
  syncs to the user's password manager.
- **React Native works but budget 1–2 days of native config.** Neither RN passkey library works
  in Expo Go (dev build required), you need `apple-app-site-association` and `assetlinks.json`
  on the apex domain, and ⚠️ **the assetlinks fingerprint must be the Play App Signing key, not
  your upload key** — the number-one cause of "works in debug, broken in production." Those
  files are a _deployment_ dependency, often on the client's marketing site.

Use `descope/virtualwebauthn` in tests — passkey flows are otherwise untestable in CI, and "we
couldn't test it" is how passkey bugs ship.

## Authorization

**Default: tenant scoping plus a small role enum. No policy engine.**

Every engine in this space solves a problem agency SaaS doesn't have. OpenFGA and SpiceDB are
Zanzibar implementations — they exist because Google Drive answers "who can view this doc"
across billions of nested shares. Adopting one means a second database, a second network hop per
check, a **dual-write consistency problem** between your Postgres and the authz store, and a
schema DSL nobody maintains after you leave.

**The failure mode of agency authz is never "our model wasn't expressive enough" — it's "one
handler forgot to check," and a policy engine adds a place to forget.**

Casbin deserves its own warning: flexible and popular, but a stringly-typed matcher DSL
evaluated at runtime against a policy store you must keep in sync. **A Go `Role` enum plus a
switch gives you exhaustiveness checking that a `.conf`/`.csv` pair never can.** (Note Casbin v3
is current; v2 is maintenance-only.)

🚩 **Oso is dead.** Its repo description is literally _"Deprecated: See README."_ Last release
December 2023. It is **not archived**, so it shows no GitHub banner and still looks alive in
search results. Finding it in a client codebase is a migration ticket.

**Deviate genuinely:** ReBAC (SpiceDB or OpenFGA) when the sharing graph _is_ the product —
nested folders with inherited permissions, per-object ACLs, share-by-link. **Litmus test: if you
can't answer "can X read Y?" without a recursive query, you need ReBAC.** Cerbos when policies
are business rules that change without a deploy and a non-engineer owns them. **Rule of thumb:
don't introduce an engine until you've written the check three times and the third one was hard.**

### Making the check impossible to forget

The goal is that forgetting the check is a **compile error**, not a runtime data leak.

```go
package authz

// Actor has NO exported fields and no exported constructor: the only way to get
// one is FromContext, and the only thing that puts one in a context is the auth
// middleware. A handler cannot fabricate one.
type Actor struct{ user UserID; tenant TenantID; role Role }

// Scope is a capability token proving an Actor was authorized. Its zero value is
// useless and it cannot be constructed outside this package.
type Scope struct{ tenant TenantID; valid bool }

func (s Scope) TenantID() TenantID { return s.tenant }

// Authorize is the ONLY producer of a valid Scope.
func (a Actor) Authorize(min Role) (Scope, error) {
    if a.role < min { return Scope{}, ErrForbidden }
    return Scope{tenant: a.tenant, valid: true}, nil
}
```

```go
// The repository takes a Scope — not a context it might ignore, and not a
// uuid.UUID it might be handed the wrong one of.
func (r *Repo) Get(ctx context.Context, s authz.Scope, id uuid.UUID) (Invoice, error) {
    return r.q.GetInvoice(ctx, db.GetInvoiceParams{
        TenantID: uuid.UUID(s.TenantID()),   // the only possible source of tenant_id
        ID:       id,
    })
}
```

`h.invoices.Get(ctx, id)` **doesn't compile.** A developer in a hurry cannot take the unsafe
shortcut because it doesn't exist. About 80 lines, worth more than every policy engine combined.

Back it with three cheap tests: a **deny-by-default router** where an unregistered route is a 403
and `Public: true` is an explicit greppable field; a **route-table test** asserting every route
has a policy; and a **golden file of public routes**, so adding an unauthenticated endpoint
requires updating it in the same PR and a reviewer must approve the diff. **That golden file is
the highest-leverage ten lines in the codebase.**

**Postgres RLS is a strong second layer and a poor primary one** — see `go-data.md` for the
mechanics and the two gotchas that make it silently useless. It becomes primary when the client
runs raw SQL for analytics or support against production, since then it's the only thing between
a support engineer's `SELECT *` and a breach.

## Rate limiting

⚠️ **`golang.org/x/time/rate` is a per-process token bucket: with N replicas you get N× the
limit, and nothing errors — you just quietly aren't rate limited.** The most common
rate-limiting bug in agency Go services.

**Getting the client IP right is non-negotiable.** `r.RemoteAddr` behind a load balancer is the
_balancer's_ IP — key on it and you've built a global limiter that bans everyone at once. But
taking `X-Forwarded-For` naively (especially the _first_ entry) lets any client forge unlimited
buckets, which is both a free bypass and a memory-exhaustion vector against your limiter map.
**Count trusted hops from the right** — XFF is appended-to by each proxy, so the rightmost entry
is the one your own edge wrote. **For IPv6, key on the /64, not the /128.**

**Limit on four dimensions:** per-IP unauthenticated (login, signup, reset, OTP — tightest at
5–10/min, and the one that matters most) · per-user · **per-tenant** (the multi-tenant one
people forget — one customer's runaway script shouldn't eat the shared pool, and it doubles as
a monetization surface) · **per-endpoint cost** (`AllowN(now, cost)`, the cheapest way to stop
your one expensive endpoint from being the DoS).

The in-process limiter needs a **janitor with a bounded lifetime**, or an unbounded
`map[string]*rate.Limiter` keyed by a forgeable IP _is_ the memory-exhaustion vector.

**Library picks:** `go-chi/httprate` for in-process (sliding window, bounded memory, built-in
headers). 🚩 **`go-redis/redis_rate` is dormant** — its default-branch HEAD is April 2023;
GitHub's `pushed_at` is misleading bot-branch activity. 🚩 **`ulule/limiter` dormant** too.

**Edge and app do different jobs.** Cloudflare handles volumetric floods that should never reach
your process; it cannot see `org_id`, plan tier, or endpoint cost, and it lives outside the repo
so it drifts. For a small project, **Cloudflare's free rules on `/api/auth/*` plus in-process
`httprate` is the right amount of work.** Move a specific limiter to Redis at 2+ replicas or
when it protects real money (SMS, email, LLM tokens).

⚠️ `RateLimit`/`RateLimit-Policy` are **still an Internet-Draft, not an RFC.** Emit the legacy
`X-RateLimit-*` triple that clients actually read; don't tell a client it's standardized.

## CSRF and CORS

🚨 **`gorilla/csrf` has an open, unfixed vulnerability — CVE-2025-47909.** Hosts in
`TrustedOrigins` implicitly allow both their `http://` and `https://` origins because the scheme
is ignored, so a network MitM serving `http://trusted.example` can CSRF your `https://` app. The
repo isn't archived, but the last substantive commit was January 2025 and the "fix required"
issue has been open since October 2025. **Treat as unmaintained and replace it.**

✅ **Default: `http.CrossOriginProtection`, added in Go 1.25.** Stdlib, no tokens, no cookies, no
template plumbing. It checks `Sec-Fetch-Site` first, falls back to `Origin` vs `Host`, and
**allows requests with neither header** — exactly right for React Native and server-to-server
clients.

```go
cop := http.NewCrossOriginProtection()
_ = cop.AddTrustedOrigin("https://app.example.com")     // full origin, WITH scheme
cop.AddInsecureBypassPattern("/api/webhooks/stripe")    // signature-verified, no cookies
srv.Handler = cop.Handler(mux)
```

Two caveats alongside it. **GET/HEAD/OPTIONS always pass**, so a mutating GET is protected by
nothing. And ⚠️ **`SameSite` alone is not enough** — it's _site_-scoped (eTLD+1), so
`evil.yourapp.com` (a customer subdomain, a stale CNAME) is same-site and `Lax`/`Strict` do
nothing. `CrossOriginProtection` catches `same-site` too, closing exactly that hole.

**`__Host-` cookies are the other half** — the browser enforces `Secure` + `Path=/` + no
`Domain`, making the cookie origin-locked so a compromised sibling subdomain can't overwrite
your session. **Highest-value one-line change in a multi-tenant app with customer subdomains.**

**CORS:** the vulnerability isn't the illegal `*`-plus-credentials combination, which browsers
reject outright — it's the "fix" people apply:

```go
AllowOriginFunc: func(o string) bool { return true }   // 🚨 with credentials, this means
                                                        // ANY site can make authenticated
                                                        // requests as the logged-in user
```

**Grep for that.** Also `https://*.example.com` allows `https://evil.example.com`, which is
catastrophic if you host user content on a subdomain. Set `MaxAge` (without it browsers
re-preflight every request, a latency doubling people blame on the backend) and list
`ExposedHeaders`, or the RN client reads `null` from `X-Request-Id` with no error. Mount CORS
outermost. Go's stdlib still has no CORS helper.

## SQL injection, where sqlc doesn't save you

1. **Dynamic `ORDER BY` / column names.** Identifiers can't be parameterized — `ORDER BY $1`
   silently sorts by a constant. Use an allow-list map, never `fmt.Sprintf`.
2. **`LIKE` patterns** — injection-safe, but `%%%%%%a` is a scan from hell. Escape wildcards,
   cap length, prefer `pg_trgm` + GIN.
3. **Dynamic `IN` lists** — use `= ANY($1::uuid[])`, which also avoids one prepared statement
   per list length.
4. **Raw escape hatches.** Somebody always holds a raw pool in an admin, reporting, or export
   handler. **`rg 'fmt.Sprintf' near Exec|Query|QueryRow` in CI finds more real SQLi than any
   scanner.**

🚨 **Live CVE: pgx SQL injection via placeholder confusion with dollar-quoted literals
(CVE-2026-41889), under the non-default simple protocol. Fixed in v5.9.2. `pgx/v4` and `v1` are
affected with no fix.** Floor: `pgx/v5 ≥ v5.9.2`.

## SSRF

Bites on avatar import, customer webhook URLs, HTML→PDF, link unfurling, and `?url=` proxies.
This is the one that gets cloud credentials via `169.254.169.254`.

**Every naive defense fails:** hostname blocklists lose to `localtest.me`, `http://2130706433/`,
and `nip.io`; resolve-then-fetch loses to **DNS rebinding**; following redirects loses to a 302
at the metadata endpoint.

**The correct defense validates at connect time, on the IP the kernel is about to dial, in
`net.Dialer.Control`** — which closes the rebinding window and covers redirects for free, since
each hop dials afresh.

```go
d.Control = func(network, address string, _ syscall.RawConn) error {
    host, _, _ := net.SplitHostPort(address)
    ip, err := netip.ParseAddr(host)
    if err != nil { return fmt.Errorf("unparseable addr %q", host) }
    if ip.Is4In6() { ip = ip.Unmap() }   // ::ffff:169.254.169.254 must not slip past
    if !ip.IsGlobalUnicast() || ip.IsPrivate() || ip.IsLoopback() ||
        ip.IsLinkLocalUnicast() || isCGNAT(ip) {   // 100.64/10 — netip has no helper
        return fmt.Errorf("blocked address %s", ip)
    }
    return nil
}

client := &http.Client{
    Transport: &http.Transport{DialContext: d.DialContext, DisableKeepAlives: true},
    CheckRedirect: func(*http.Request, []*http.Request) error {
        return http.ErrUseLastResponse   // a redirect to 169.254.169.254 is the whole attack
    },
}
```

At registration time also require `https`, reject non-443 ports, and reject userinfo
(`https://user:pass@…`). ⚠️ `doyensec/safeurl` exists but **shipped a CVE for missing IPv6 CIDR
ranges in its blocklist** — the exact bug class it exists to prevent. **Own the ~60 lines.**

## The OWASP API items that actually bite

The **2023 edition is still current** — no 2025/2026 edition exists. Don't confuse it with the
web Top 10.

- **API1 BOLA/IDOR — #1 by a mile, and it _is_ the multi-tenant Go bug.** `GET /invoices/{id}` →
  `q.GetInvoice(ctx, id)`: authentication passed, authorization never happened. One table-driven
  test per resource expecting **404, not 403** (403 confirms existence).
- **API3 mass assignment.** In Go this is `json.Unmarshal(body, &dbModel)` — the client sends
  `{"role":"admin","credits":99999}` and you `UPDATE` the whole struct. ⚠️ **sqlc's generated
  structs are database rows, not API types, and treating them as both is the root cause.**
  Per-endpoint DTOs both directions, plus `dec.DisallowUnknownFields()`.
- **API4 unrestricted consumption.** Clamp `limit` server-side, cursor pagination, weight
  expensive endpoints.
- **API7 SSRF** as above.

## Compliance basics

**Audit logging:** one append-only Postgres table written **in the same transaction as the
mutation**, recording actor, action, target, tenant, when, from where, and what changed. The
failure mode is becoming a dumping ground — if you log everything, nobody reads it. Hash-chained
tamper evidence is usually overkill; propose it only for regulated clients who ask.

**GDPR deletion:** soft delete for the app's own UX, hard delete for the actual request, driven
by a **per-table registry plus a deletion job** rather than ad-hoc cascades. Two parts people
forget: **backups** (you cannot surgically delete from a snapshot — document a retention window
and let it expire) and **data already sent to Stripe and analytics**, which needs its own
outbound deletion calls.

**Encryption at rest:** disk encryption is enough for most columns. Application-level column
encryption is for **third-party credentials you store on a customer's behalf** and regulated
categories — envelope encryption with AES-GCM under a KMS-derived data key, a **key-version
column** so rotation is possible, implemented as a type satisfying `sql.Scanner`/`driver.Valuer`
so it's transparent to sqlc. ⚠️ **Deterministic encryption leaks equality** — don't reach for it
without a concrete query requirement.

## Version floors and abandoned projects

| Thing                                     | Status                                                                                                                                                                                                                 |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🚨 `gorilla/csrf`                         | **Open, unfixed CVE-2025-47909.** Replace with `http.CrossOriginProtection`                                                                                                                                            |
| 🚨 `pgx/v4`, `pgx/v1`                     | SQLi CVE-2026-41889, **no fix**. Floor `pgx/v5 ≥ 5.9.2`                                                                                                                                                                |
| 🚨 `httputil.ReverseProxy.Director`       | Deprecated Go 1.26 as _"fundamentally unsafe"_ — a client can strip Director-added headers by designating them hop-by-hop, so **if it injects an auth or tenant header that is an auth bypass.** Migrate to `.Rewrite` |
| 🚩 `osohq/oso`                            | Deprecated Dec 2023. Not archived, so it looks alive                                                                                                                                                                   |
| 🚩 `robfig/cron`                          | Last commit Jan 2021                                                                                                                                                                                                   |
| 🚩 `go-redis/redis_rate`, `ulule/limiter` | Dormant                                                                                                                                                                                                                |
| 🚩 `github.com/google/tink/go`            | Dead — use `tink-crypto/tink-go/v2`                                                                                                                                                                                    |
| ⚠️ `x/crypto < 0.52.0`                    | ~11 SSH advisories including auth bypasses (only matters if the repo imports `x/crypto/ssh`)                                                                                                                           |
| ⚠️ `golang-jwt/jwt/v5 < 5.2.2`            | Memory exhaustion in header parsing                                                                                                                                                                                    |

**The non-negotiable list for every project — roughly one day of work total:** `http.Server`
timeouts plus `MaxBytesReader` · `http.CrossOriginProtection` · `__Host-` cookies · an explicit
CORS allow-list, never reflecting `Origin` with credentials · a per-IP limiter on auth endpoints
· `tenant_id` on every scoped query plus a BOLA test per resource · request/response DTOs
separate from sqlc row structs · `slog` redacting types · Sentry sending no bodies or cookies ·
`govulncheck` in CI · pinned Go and pgx floors.
