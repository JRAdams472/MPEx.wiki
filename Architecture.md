# Architecture

## Stack

| Layer | Technology |
|---|---|
| API | Rust, axum, sqlx, `zen-engine` v2 |
| DB | PostgreSQL (JSONB artifacts, sqlx migrations) |
| Web | Next.js (App Router), TypeScript, MUI + Emotion, React Query |
| Rule editing | `@gorules/jdm-editor` (embedded decision-graph editor) |
| Auth (dev) | Dex OIDC in compose (dev IdP; prod repoints at the real IdP) |
| Observability | Seq (OTLP logs), Jaeger (OTLP traces) |
| Dev/deploy | Docker Compose |

## Request topology

```
browser ──► Next.js web ──► BFF routes (/bff/*) ──► Rust API ──► PostgreSQL
              ▲ auth-code+PKCE      bearer token        │
              └── httpOnly JWE session cookie           ├──► Seq (OTLP logs)
service ──────► Rust API (client-credentials token) ────┴──► Jaeger (OTLP traces)
```

- The browser never holds an access token — the web app's BFF exchanges auth-code+PKCE server-side, seals tokens in an httpOnly JWE cookie, and proxies `/bff/api/*` calls to the API with the bearer attached.
- Service callers use OIDC client-credentials (`mpex-svc`, `mpex-ci` in dev Dex).

## Non-negotiable invariants

- **Idempotent evaluation** — `/api/evaluate/*` responses depend only on the request body plus the resolved rule revision. No clock, no randomness, no I/O inside the engine path.
- **No PII** — the loan model and every persisted artifact carry loan/scenario attributes only. Enforced at the boundary by the inbound PII guard on eval payloads (see [[Security]]).
- **Immutable artifacts** — decisions, matrices, and rate sheets are append-only rows keyed `(key, status, published_at)`. A publication is a point-in-time resolution over those rows. Never UPDATE published rows.
- **No DB I/O inside the engine** — the eval path runs on `!Send` (`Rc`-based `Variable`) worker threads with a pre-resolved snapshot loader. All DB access happens on the async runtime before eval threads start. High-volume path: fingerprint-cached snapshots + `CachedLoader` (compiled-once graphs).

## Layout

- `src/` — Rust binary + library (`api/`, `auth/`, `audit.rs`, `security/`, `limits.rs`, `domain/`, `rules/`, `pricing/`)
- `migrations/` — append-only sqlx migrations, applied at boot
- `clients/web/` — Next.js admin app (`app/`, `lib/`, `components/`, `e2e/`, `__tests__/`)
- `dex/` — dev IdP config
- `seed/` — demo products, rule artifacts, sample loan scenarios, dev role grants
- `docs/` — loan model schema, rules-versioning notes, security runbook

## Evaluation pipeline

1. Request arrives at `POST /api/evaluate/{eligibility|pricing}` (PII guard runs before parse).
2. `SnapshotStore` resolves the publication snapshot (`asOf` → per-key latest published row ≤ timestamp) via a single `DISTINCT ON (key)` query — fingerprint-cached.
3. `spawn_blocking` current-thread runtimes run `DecisionEngine` with `CachedLoader` — per-product decision/matrix spans, no async, no DB.
4. Pricing composes rate-sheet base price + matrix adjustments into a per-rate LLPA waterfall.
