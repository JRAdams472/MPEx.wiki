# API Reference

Base URL: `http://localhost:8080` (dev). All `/api/*` routes except health require an `Authorization: Bearer <token>` header — an OIDC access token from the configured issuer.

## Roles

| Role | Can access |
|---|---|
| `viewer` | All reads, validation, simulation, evaluation, products |
| `pricer` | `viewer` + artifact PUT/DELETE (draft mutations) |
| `admin` | `pricer` + `POST /api/publications`, `GET /api/audit`, `GET /api/audit/verify` |
| `service` | Evaluation + `GET /api/products` **only** — standalone, not a viewer-superset |

Roles resolve per request from `role_grants` (humans by `email`, machines by `aud`/`sub`) — revocation is immediate. Insufficient role → `403` + an attributed `auth.denied` audit row. Missing/invalid token → `401` (log-only, by design).

## Route map

### Unauthenticated

| Method | Path | Purpose |
|---|---|---|
| GET | `/healthz` | Liveness |
| GET | `/api/health` | Liveness + DB probe |

### Any valid token

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/auth/whoami` | Caller claims + resolved roles |

### `viewer` or `service`

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/evaluate/eligibility` | Run eligibility across the product catalog |
| POST | `/api/evaluate/pricing` | Price all eligible products (LLPA waterfall) |
| GET | `/api/products` | Product catalog |

Eval bodies take the full loan model plus an optional `asOf`; loan payloads pass the PII guard before parsing.

### `viewer`+

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/validate/expression` | Compile-check a ZEN expression (`kind`: `standard`/`unary`) |
| POST | `/api/simulate/matrix` | Evaluate a matrix spec + context without publishing |
| GET | `/api/decisions`, `/api/decisions/{key}` | List / get decision artifacts |
| GET | `/api/expressions`, `/api/expressions/{key}` | List / get expressions |
| GET | `/api/matrices`, `/api/matrices/{key}` | List / get matrices |
| GET | `/api/rate-sheets`, `/api/rate-sheets/{key}` | List / get rate sheets |
| GET | `/api/publications`, `/api/publications/{id}` | Publication history |

Read endpoints accept `asOf` (`draft` or RFC3339) to select working drafts vs. a published snapshot.

### `pricer`+

| Method | Path | Purpose |
|---|---|---|
| PUT, DELETE | `/api/decisions/{key}` | Write / delete draft JDM |
| PUT, DELETE | `/api/expressions/{key}` | Write / delete draft expression |
| PUT, DELETE | `/api/matrices/{key}` | Write / delete draft matrix spec |
| PUT, DELETE | `/api/rate-sheets/{key}` | Write / delete draft rate sheet |

### `admin` only

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/publications` | Publish changed drafts under a label (≤ 200 chars) |
| GET | `/api/audit` | Audit trail — `limit` ≤ 500, `offset`, `actor`, `action`, `table`, `key`, `from`, `to` |
| GET | `/api/audit/verify` | Re-verify the hash chain → `{checked, ok, firstBreak?}` |

## Error model

`AppError` → `{"error": "…"}`:

| Status | When |
|---|---|
| 400 | Validation — bad key/label/spec, PII-shaped field (path only, never the value), malformed `asOf` |
| 401 | Missing/invalid bearer token |
| 403 | Authenticated but insufficient role |
| 404 | Missing artifact/publication |
| 409 | Conflict (e.g. publish with no changed drafts) |
| 413 | Body over the 2 MiB cap |
| 429 | Rate limited — `Retry-After` header + `{"error","retryAfter"}` body |

500s are opaque (`"database error"` / `"internal error"` — details go to logs, never the client).

## Edge limits

- Global rate limit 120/min per IP; mutation tier 30/min on PUT/DELETE + `POST /api/publications` (env-tunable, see [[Operations]]).
- Bodies capped at 2 MiB; expression ≤ 64 KiB; serialized spec/jdm ≤ 1 MiB; labels ≤ 200 chars.
