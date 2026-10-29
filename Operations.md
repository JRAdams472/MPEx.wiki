# Operations

## Compose stack

`docker compose up --build` starts: `postgres` (db), `api`, `web`, `dex` (dev IdP :5556), `seq` (logs :5341), `jaeger` (traces :16686). Secrets interpolate from `.env` — see [[Security]].

## Required secrets (`.env`)

| Secret | Used by |
|---|---|
| `POSTGRES_PASSWORD` | `db`, `api` (`DATABASE_URL`) |
| `DEX_MPEX_SVC_SECRET` | dex client `mpex-svc` (service tokens) |
| `DEX_MPEX_CI_SECRET` | dex client `mpex-ci` (CI/automation) |
| `SESSION_SECRET` | `web` — JWE key for session cookies (`openssl rand -hex 32`) |
| `SEQ_ADMIN_PASSWORD_HASH` | seq first-boot admin (salted hash via `datalust/seq config hash`) |
| `SEQ_API_KEY` | `api` — Seq ingest `x-seq-apikey` |

## API environment

| Var | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | — (required) | Postgres DSN |
| `PORT` | `8080` | Listen port |
| `CORS_ORIGIN` | `http://localhost:3000` | Single allowed origin |
| `OIDC_ISSUER` | `http://localhost:5556/dex` | Token issuer (browser-facing) |
| `OIDC_JWKS_URL` | discovery | Explicit JWKS endpoint (skips discovery) |
| `OIDC_AUDIENCE` | — | Comma-separated accepted client IDs |
| `RUN_SEED` | unset | Apply `seed/*.sql` at boot when set |
| `RATE_LIMIT_PER_MIN` | `120` | Global per-IP budget |
| `RATE_LIMIT_MUTATIONS_PER_MIN` | `30` | PUT/DELETE + publish budget |
| `RATE_LIMIT_TRUST_XFF` | unset | Key buckets on `X-Forwarded-For` — only behind a header-overwriting proxy |
| `RATE_LIMIT_DISABLE` | unset | Limits off (dev escape hatch — never prod) |

## Web environment

| Var | Purpose |
|---|---|
| `API_URL` | Server-side proxy target for `/bff/*` (default `http://localhost:8080`) |
| `OIDC_ISSUER` / `OIDC_TOKEN_URL` | Issuer for redirects / server-side token exchange |
| `OIDC_CLIENT_ID` / `OIDC_REDIRECT_URI` | `mpex-web` client registration |
| `SESSION_SECRET` | Session JWE key — required, no default |
| `SESSION_SECURE` | `1` → `Secure` cookie flag (set in prod) |

## Observability

| Var | Effect |
|---|---|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Trace spans → OTLP/gRPC (compose: `http://jaeger:4317`) |
| `SEQ_URL` | `tracing` events → OTLP logs — full `v1/logs` path |
| `SEQ_API_KEY` | `x-seq-apikey` header — required by Seq ingest auth |
| `OTEL_SERVICE_NAME` | Resource `service.name` (default `mpex-api`) |

Unset = stdout JSON (`docker logs mpex-api-1` works either way).

## TLS

Dev: plain HTTP on loopback only. Prod: TLS at the reverse proxy/ingress — set `Strict-Transport-Security: max-age=31536000; includeSubDomains` there, `SESSION_SECURE=1`, and point `CORS_ORIGIN`/`OIDC_ISSUER`/`OIDC_REDIRECT_URI`/`SEQ_URL` at `https://` endpoints.

## Rotation

| What | How |
|---|---|
| `DEX_MPEX_*_SECRET` | Update `.env`, `docker compose up -d dex`; outstanding tokens die at `exp` |
| `SESSION_SECRET` | Update + restart `web` — invalidates all sessions |
| `POSTGRES_PASSWORD` | `ALTER ROLE`, update `.env`, recreate `api`/`db` |
| `SEQ_API_KEY` | New key via seqcli/UI → `.env` → restart `api` → revoke old |
| OIDC signing keys | IdP-side only — validator refreshes JWKS on unknown `kid` |
