# Development

## Verify before pushing

```bash
cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test
cd clients/web && npm run lint && npm run typecheck && npm test -- --ci && npm run build

# e2e (Playwright): needs the dev stack up and seeded —
#   docker compose up db -d && RUN_SEED=1 cargo run
cd clients/web && npm run e2e    # auto-starts `next dev`
```

`docker compose up --build` runs the integrated stack (db + api + web + dex + seq + jaeger); the API seeds when `RUN_SEED=1`.

## CI

Five gates on every PR:

- **Rust** — fmt / clippy / test (Postgres service)
- **Web** — lint / typecheck / jest / build
- **E2E** — Playwright against a seeded stack with live Dex OIDC
- **gitleaks** — secret scan (`.gitleaks.toml` allowlists `.env.example` placeholders)
- **Deps** — `cargo audit` (RUSTSEC; justified ignores in `.cargo/audit.toml`) + `npm audit --audit-level=critical`

Dependabot proposes weekly version updates (cargo, npm, actions, docker) and security-update PRs.

## Conventions

- Rust handlers return `Result<_, AppError>`; errors map in `src/error.rs`.
- Migrations are append-only `migrations/NNNN_name.sql`, applied by `sqlx::migrate!` at boot.
- Rule artifacts resolve through `SnapshotStore` — one `DISTINCT ON (key)` query per request, then pure eval on `spawn_blocking` current-thread runtimes. Keep it that way.
- Web: App Router + MUI/Emotion + React Query; typed fetch helpers in `lib/`; the JDM editor loads client-only (`ssr: false`).
- Every new service, handler, or page gets at least one unit or integration test.
- Boy-scout rule: fix trivial adjacent issues in a touched file; never let it balloon the diff.

## Git + Linear workflow

- Ticket-prefixed branches (`MPE-<n>-phase-<m>`); one PR per phase ticket; never push to `main`; never open a PR without a Linear ticket; never merge without explicit approval.
- Phase proof goes on the Linear sub-issue: run logs, Playwright screenshots for UI changes, green CI link.

## Tests

- `tests/` — Rust integration suites: `auth`, `audit`, `edge`, `headers`, `pii`, `eval`, `expressions`, `matrices`, `persistence`, `pricing`, `hardening`. DB-backed tests skip when `DATABASE_URL` is unset.
- `clients/web/__tests__/` — jest suites (node env for route-handler tests).
- `clients/web/e2e/` — Playwright: auth flow through real Dex, role-gated affordances, security headers, nav, sandbox pricing waterfall.
