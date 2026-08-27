# Python: the minority platform

Go is the default. This file covers when Python is the right call and what to use when it is.
Prioritizes decisions over syntax — assume the language is known.

Verified 2026-08-26.

## Contents

- When Python instead of Go
- Tooling baseline
- Framework choice
- Pydantic v2
- Async, and the one real footgun
- Data layer
- AI and LLM work
- Go ↔ Python in one system
- Production basics

## When Python instead of Go

**Reach for Python only when one of four things is true:**

1. **The core value is a Python-only library.** ML training and inference, scientific and
   numeric work, document/PDF/OCR pipelines, computer vision. Go has no credible equivalent
   and reimplementing is a career, not a project.
2. **The work _is_ the agent/LLM framework layer.** Not "we call an LLM" — Go's Anthropic and
   OpenAI SDKs are fine for that. Python wins for agent orchestration, evals, retrieval
   pipelines, and prompt optimization.
3. **The client's team maintains it after handoff and they are a Python shop.** A beautiful Go
   service the client cannot staff is a liability you handed them.
4. **Django's batteries collapse the timeline.** A back-office CRUD tool with auth,
   permissions, and an admin UI is about a week in Django and about a month hand-rolled.

**Wrong call when:** "it's faster to prototype" (that advantage dies at the first refactor
without types) · it's a high-concurrency network service · it's a small stateless API in a
system that is otherwise all Go, where you've just bought two deploy pipelines, two dependency
stories, and two runbooks for one endpoint.

**The decision rule:** _choose Python when the code you'd delete and rewrite in Go is a library
you cannot rewrite, or a team you cannot replace._ If a single Python dependency is the only
reason, first ask whether it can live behind a narrow sidecar instead of dictating the whole
service's language.

## Tooling baseline

**uv + ruff + mypy (CI) + ty (editor) + pytest, targeting Python 3.14, floor 3.13.**

- **uv** has displaced pip, pip-tools, pipx, poetry, and pyenv for new work. It's still 0.x and
  ships very frequently — **pin it in CI** rather than floating. Inherited Poetry repos: migrate
  opportunistically, not as the first commit on client work.
- **ruff** for both lint and format. It natively implements isort (`I`), pyupgrade (`UP`),
  bandit (`S`), and most flake8 plugins, and the formatter is a deliberate Black drop-in —
  over large codebases, >99.9% of lines format identically. `ruff-lsp` is **abandoned**; the
  language server is built into `ruff server`.
- **Type checking is the one unsettled area.** **mypy 2.x is the CI gate**; run Astral's **ty**
  in the editor for speed but **do not gate CI on it** — it is explicitly beta at 0.0.x with no
  stable API. mypy 2.0 was a real release (parallel checking, up to ~5x; binary+SQLite caching)
  with **stricter defaults that will require code changes** when upgrading an inherited 1.x
  codebase. Budget for it. pyright or basedpyright are fine alternatives.

Use **`[dependency-groups]`** (PEP 735) for dev deps, not `[project.optional-dependencies]` —
it keeps dev tooling out of installed extras. Commit `uv.lock`.

```toml
[tool.ruff.lint]
select = ["E","F","I","UP","B","SIM","S","ASYNC","RUF"]

[tool.mypy]
strict = true
warn_unreachable = true
```

**The gate before calling Python work done:**

```bash
uv run ruff check . && uv run ruff format --check . && uv run mypy . && uv run pytest
```

## Framework choice

**FastAPI for a service. Django for a product with an admin. Django Ninja when you need both.**

**FastAPI** emits OpenAPI 3.1, which is exactly what the TypeScript codegen pipeline wants —
the Python service becomes a drop-in peer of the Go services in the same generated-client
workflow. That's the strongest argument for it here.

**Set operation IDs explicitly** or the generated client is unusable:

```python
def custom_generate_unique_id(route: APIRoute) -> str:
    return f"{route.tags[0]}-{route.name}"

app = FastAPI(generate_unique_id_function=custom_generate_unique_id)
```

Without it you get `read_item_items__item_id__get`; with it, `items-read_item`. Tag every router.
Keep `openapi-typescript` as the house tool across both Go and Python rather than splitting the
pipeline.

⚠️ **`fastapi[standard]` now pulls in a vendor cloud CLI** you don't want in a container image.
Use `fastapi[standard-no-fastapi-cloud-cli]`, or list `fastapi`, `uvicorn`, and
`pydantic-settings` explicitly.

**Django** wins decisively when the deliverable includes an internal admin UI, a permissions
model, and user auth. `django.contrib.admin` is three to four weeks of frontend work you don't
scope, and clients often accept it as the actual UI. Django 6.0 added a **built-in background
tasks framework**, first-class CSP, and template partials.

⚠️ **Django's async has a hard edge: there is still no true async ORM.** The `a*` methods wrap
sync database work in a threadpool. You get correct code and concurrency under IO, not native
async database performance. **Don't choose Django for async throughput** — choose it for the
batteries and run it sync under a worker pool.

**Django Ninja** is a real middle path: FastAPI-style typed routing and OpenAPI generation on
top of the Django ORM, admin, and auth. **Prefer it over Django REST Framework for new APIs** —
DRF's serializer layer is a parallel, weaker type system that won't feed codegen cleanly.

⚠️ **Litestar is slowing** — roughly 8 releases in 12 months against FastAPI's 92, and its
SQLAlchemy plugin is already deprecated for removal in a v3 with no announced date. It's
technically good and not abandoned, but for client work with a handoff, a slower cadence plus a
smaller hiring pool plus a pending major migration is risk you transfer to the client. Leave
existing Litestar codebases alone; don't start new ones.

## Pydantic v2

Settled, low-risk ground. Pin `pydantic>=2.13,<3`. No v3 roadmap exists.

Patterns: `model_validate` / `model_dump` · `Annotated[int, Field(gt=0)]` over bare `Field`
defaults · `@field_validator` and `@model_validator(mode=...)` · `model_config = ConfigDict(...)`
· `TypeAdapter` for non-model types.

Settings via `pydantic-settings`, instantiated **once at startup and injected**. A module-level
`Settings()` that reads env at import time makes tests miserable. A missing variable should
crash on boot, not on first request.

**Migration traps inheriting a v1 codebase**, in order of danger:

1. ⚠️ **`Optional[X]` no longer implies a `None` default.** `x: Optional[int]` is now
   **required**. This silently changes your API contract and is the most common v1→v2 break.
2. Validators no longer run on defaults unless `validate_default=True`.
3. Stricter coercion — v1 would happily turn `"1"` into `1` where v2 refuses.
4. `Config.orm_mode` → `ConfigDict(from_attributes=True)`.

`bump-pydantic` automates the mechanical ~80%. Run it, then read every diff — it cannot see the
`Optional` semantic change.

## Async, and the one real footgun

**Pick sync or async per service and don't mix.** Async helps when the service is genuinely
IO-fan-out: many concurrent outbound calls per request, WebSockets, SSE, long-lived connections.
It's cargo cult on a CRUD service whose handler does one query — there it buys nothing
measurable and costs a whole class of bugs.

⚠️ **The footgun: a blocking call in an `async def` handler.** In FastAPI a `def` handler runs
in a threadpool (safe), but an `async def` handler runs **on the event loop**. One blocking call
in there — `requests.get`, a sync DB driver, `time.sleep`, a sync SDK, a CPU-heavy loop —
stalls _every_ concurrent request on that worker. This is the number-one reason Python services
mysteriously get slow under load.

Defenses in order:

1. **Enable ruff's `ASYNC` rules.** They catch blocking calls in async contexts statically.
   Non-negotiable in the lint config.
2. `asyncio.to_thread(...)` for unavoidable blocking calls.
3. `PYTHONASYNCIODEBUG=1` in dev; the loop logs slow callbacks.
4. When in doubt make the handler `def` — the threadpool is the safe default and people forget it.

Patterns worth knowing: `asyncio.TaskGroup` over bare `gather` (structured concurrency, correct
cancellation) · `asyncio.timeout()` as a context manager · **never fire-and-forget with
`create_task` without holding a reference** — tasks get GC'd mid-flight. Same discipline as
"never start a goroutine without a clear lifetime."

**Driver: psycopg3.** Native async, maintained pool, C speedup, pipeline mode, and actively
developed. **asyncpg is faster on benchmarks and still not the default** — it's pre-1.0 after a
decade, ships roughly annually, and doesn't speak DBAPI. Deviate only for a measured hot path,
and measure `psycopg[binary]` in pipeline mode first.

## Data layer

**SQLAlchemy 2.0.x with `Mapped[]` typing + Alembic — unless you're in Django, where it's Django
ORM, full stop.** Never put SQLAlchemy inside a Django project.

```python
class User(DeclarativeBase):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(unique=True)

user = (await session.scalars(select(User).where(User.email == email))).one_or_none()
```

Async services need `async_sessionmaker` with `expire_on_commit=False`, or attribute access
after commit triggers a lazy refresh that blows up outside a session. Configure relationship
loading explicitly (`selectinload`, `joinedload`) — `lazy="select"` in async is an N+1 _and_ a
`MissingGreenlet` error waiting to happen.

⚠️ **SQLAlchemy 2.1 is beta — don't adopt on client work.** When it lands: Python floor rises to
3.11, `Row` becomes `Row[int, str]` via PEP 646, and **greenlet is no longer installed by
default**, so async users must add the `[asyncio]` extra. That last one will break CI silently.

**Alembic autogenerate is a draft, never a migration.** It routinely misses server defaults,
index renames, enum changes, and constraint names, and it cannot see data migrations at all.
Always read the generated file. Set a `naming_convention` on your `MetaData` from day one or
you'll get unnameable constraints that make future migrations undiffable.

## AI and LLM work

The strongest reason to pick Python, and where the most churn is. Be conservative.

**Default: the raw provider SDK** (`anthropic`, `openai`) for anything you can describe in a
paragraph. "Summarize this document," "classify this ticket," "extract these fields" is a direct
SDK call plus a Pydantic model for the output. A framework there adds indirection, version churn,
and a debugging layer between you and the provider's actual API. Most LLM features clients ask
for are exactly this.

**When you need an agent loop: Pydantic AI.** Typed structured outputs using the Pydantic models
you already write, DI that mirrors normal service design, provider-swap by string, MCP support,
and OpenTelemetry-native observability. A thin legible harness rather than an ecosystem.
⚠️ It shipped ~194 releases in 12 months — pin an exact version and upgrade deliberately.

**LangChain, honestly.** The contested reputation was earned in 0.x. **1.0 was a genuine course
correction** and the team said so publicly — they shrank the main package, moved legacy chains to
`langchain-classic`, and centered on one `create_agent` primitive running on LangGraph. Where
that leaves it: **LangGraph is the genuinely valuable piece and the only real reason to touch
this ecosystem** — a durable, checkpointed state machine for multi-step agent workflows with
human-in-the-loop interrupts and resumable runs. That's real infrastructure. **Skip LangChain
itself; use LangGraph if and only if you need durable multi-step agent state.** Never adopt
`langchain-community` in client code — it's a grab-bag of unevenly maintained integrations.

**LlamaIndex** is narrower and better than LangChain at ingestion and retrieval, but for most RAG
work `pgvector` plus ~200 lines you own beats a framework you don't. **DSPy** is real for prompt
optimization against a metric — use it to _find_ a prompt, then ship the prompt; don't put its
optimizer in a request path.

**Vector storage: `pgvector` in the Postgres you already run.** One database, one backup story,
transactional consistency with relational data, and joins between embeddings and business rows.
HNSW handles millions of vectors, which is more than these projects need. Adding a dedicated
vector database to a project that has one Postgres is usually premature — deviate to Qdrant or
Pinecone only at genuine scale.

**Embedding pipelines:** always a background job, never inline in a request. `chunk → embed →
upsert` behind a queue, with the source content hash stored so re-runs are idempotent. **Store
the model name and dimension alongside every vector** — you _will_ change embedding models, and
without that column the migration is a full re-index with no way to run both.

## Go ↔ Python in one system

**Go owns the service; Python is a narrow sidecar with one job.** Split because the Python side
exists for a library or an agent loop. Never split by "domain" or "team" — a Python service that
is just more CRUD next to Go CRUD is pure operational overhead.

| Shape                                                 | Transport                                                       |
| ----------------------------------------------------- | --------------------------------------------------------------- |
| Request/response under ~1s                            | HTTP + OpenAPI (default, debuggable, fits the codegen pipeline) |
| High-volume streaming, tight latency                  | gRPC                                                            |
| Slow work — inference, embedding, document processing | **A queue**                                                     |

⚠️ **The queue case is the one people get wrong.** If the Python side takes more than a couple of
seconds, do not make Go block on an HTTP call to it. Go enqueues and returns a handle; Python
workers consume; results land in Postgres or return via webhook/SSE. Otherwise a Python OOM or a
slow model consumes Go's request goroutines and cascades into a timeout storm.

**The Python service owns its contract.** It emits OpenAPI 3.1 for free; generate the Go client
with `oapi-codegen` and the TS client with the same `openapi-typescript` step. **Commit the
generated code and fail CI when regeneration produces a diff** — that makes drift a build error
rather than a production incident.

**Deployment, in the order it bites:** separate images (multi-stage, `uv sync --frozen --no-dev`,
copy only the venv) · separate memory limits (an ML worker may want 4GB where Go wants 128MB) ·
**the GIL still governs** — one process is roughly one core for CPU-bound work, so scale with
processes, not threads · cold starts are seconds versus Go's milliseconds. Free-threaded builds
exist but the C-extension ecosystem isn't uniformly ready — not for client work yet.

## Production basics

**ASGI server: uvicorn** as the safe, best-documented default. **Granian** is worth considering
when you need HTTP/2 or one server for both sync and async apps — it's Rust-based, production-
proven at Microsoft, Mozilla, and Sentry. Django running sync: Gunicorn with uvicorn workers.

**Logging: structlog**, JSON in production, pretty in dev, with request ID and tenant ID bound at
the middleware layer. ⚠️ **The gotcha versus Go:** Python's stdlib `logging` is global, mutable,
and configured by whoever imported last — a library can and will reconfigure your root logger.
Configure once explicitly at startup and route stdlib logging through structlog's
`ProcessorFormatter` rather than running two systems.

**Sentry** integrations auto-enable for FastAPI/Django/Starlette. Set `send_default_pii=False`
unless you've thought about it, and sample traces at 0.1 or lower.

**The gotchas that differ from Go, ranked by how often they cause incidents:**

1. **Blocking the event loop.** The biggest one, by a distance.
2. **Exceptions are not part of the signature.** Nothing forces handling and no compiler tells
   you what can be raised. Add a catch-all that logs and returns a clean 500, and be explicit
   about which exceptions map to which status codes.
3. **Import-time side effects** — module-level DB connections, `Settings()` at import, clients
   constructed at import. All break tests and make startup order load-bearing. Do it in a
   lifespan hook.
4. **Mutable default arguments.** Still a real bug; ruff's `B` rules catch it.
5. **No compile step.** A typo in a rarely-hit branch ships. This is why mypy in CI is a gate,
   not a suggestion — it does the job Go's compiler does for free.
6. **Resolution isn't hermetic without a lockfile.** Commit `uv.lock`, install with `--frozen`.
