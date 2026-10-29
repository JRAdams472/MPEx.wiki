# Security

MPEx's hardening posture (megaplan MPE-97): authenticated + role-authorized access, tamper-evident audit, secret/transport hygiene, edge limits, inbound PII rejection, and CI-enforced guards. Operator-facing details: `docs/security.md` in the repo.

## Authentication & authorization

- Every `/api/*` route (except health) requires an OIDC bearer token, validated against the issuer JWKS with an **algorithm allowlist** (`RS256`/`ES256`/`EdDSA` — `none` and HS* die at header parse), `kid` required, `iss`/`aud`/`exp`/`nbf` enforced, JWKS refresh on unknown `kid` bounded to 5 min.
- **Roles**: `viewer` → `pricer` → `admin`, plus standalone `service` (eval + products only, deliberately not a viewer-superset). Resolved per request from `role_grants`.
- **Web**: Next.js BFF — auth-code + PKCE, tokens sealed into an httpOnly JWE (`dir`+`A256GCM`) session cookie (`SameSite=Lax`, `Secure` in prod). The browser never sees the access token.
- **Services**: client-credentials (`mpex-svc`, `mpex-ci` dev clients).
- Dev IdP: Dex in compose (`dex/config.dev.yaml`); prod repoints `OIDC_ISSUER`/`OIDC_JWKS_URL` at the real IdP — no code changes.

## Audit trail

- `audit_events` — append-only (a storage-level trigger rejects UPDATE/DELETE) and hash-chained (`sha256(prev_hash ‖ canonical(event))`).
- Rows written inside the mutation's transaction under an advisory lock — a rollback leaves no row; `auth.denied` rows record authenticated 403s; 401s are log-only (unbounded-growth DoS otherwise).
- Details carry content fingerprints (`contentHash`), never document copies.
- Admin endpoints: `GET /api/audit` (filtered, paginated), `GET /api/audit/verify` — detects edits including trigger-bypassed ones.

## PII guard

`POST /api/evaluate/*` loan payloads pass `security::pii_guard` before `LoanScenario::parse`:

- Recursive JSON walk; denylisted field names (`ssn`, `email`, `phone`, `dob`, `account_number`, …) matched camel/snake/kebab-normalized on token boundaries — `existingLiens`/`property.state` don't false-positive.
- Value shapes: SSN `\d{3}-\d{2}-\d{4}`, bare 9-digit runs, email.
- 400s carry the dotted **field path only** — values never reach errors or logs (proven by a global-subscriber redaction test).

## Edge hardening

- Per-IP token buckets: global 120/min + mutation 30/min (PUT/DELETE, `POST /api/publications`) → 429 + `Retry-After`. X-Forwarded-For trusted only behind `RATE_LIMIT_TRUST_XFF=1`.
- Bodies ≤ 2 MiB (BFF enforces the same cap with a bounded stream read); expression ≤ 64 KiB; spec/jdm ≤ 1 MiB.
- CORS: single configured origin, `GET,POST,PUT,DELETE`, `content-type,authorization`.
- Header baseline on every response (incl. edge rejections): `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, CSP, `Permissions-Policy`.

## Secrets, transport, CI

- No secrets in tracked files — compose interpolates `${VAR:?}` from gitignored `.env` and fails closed; CI generates per-run secrets; `DATABASE_URL`/`SESSION_SECRET` have no defaults.
- Seq ingest requires authentication from first boot (`x-seq-apikey`).
- TLS at the reverse proxy in prod (+ HSTS at the terminator, `SESSION_SECURE=1`); dev is loopback HTTP.
- CI gates every PR: gitleaks, `cargo audit` (RUSTSEC — justified ignores in `.cargo/audit.toml`), `npm audit --audit-level=critical`. Dependabot version updates + security updates enabled.
