# MPEx

**MPEx** (Mortgage Pricing & Eligibility eXchange) is a centralized system for managing mortgage product eligibility and pricing. Rules are metadata-driven and executed by the [GoRules Zen Engine](https://gorules.io) (`zen-engine`, Rust) against a PII-free loan model.

## What it does

- **Eligibility rules** filter which products a loan scenario qualifies for. Each product has its own decision graph (shared base rules via sub-decision nodes); evaluation runs in parallel across the catalog.
- **Pricing rules** execute in a single pass: base price from the product's rate sheet, then LLPA (loan-level price adjustment) matrices apply on top — all products priced in parallel in one request.
- **Adjustment matrices** are edited excel-style: each row and column is a ZEN expression, and each cell is the adjustment that applies when both its row and column rules are true. Matrices compile to Zen decision tables at publish time.
- **Rate sheets** are per-product grids (note-rate rows × lock-term columns → price) tied to a **publication** stamped with a publish date/time — historic pricing re-runs by passing an `asOf` timestamp.
- **All rules are editable in the web UI**: embedded GoRules JDM editor for decision graphs, plus purpose-built matrix and rate-sheet grid editors.
- **Idempotent evaluation**: `POST /api/evaluate/eligibility` and `POST /api/evaluate/pricing` take the full loan model in the request body and need no external data beyond the resolved publication snapshot.

## Pages

- [[Architecture]] — stack, components, and the non-negotiable invariants
- [[Rules and Versioning]] — artifacts, publications, `asOf` snapshots
- [[API Reference]] — endpoints, roles, error model
- [[Security]] — OIDC authN/Z, audit trail, PII guard, edge hardening
- [[Operations]] — environment variables, compose stack, observability, rotation
- [[Development]] — build, test, git/Linear workflow, conventions

## Quick start

```bash
cp .env.example .env             # fill in the secret values (see Security)
docker compose up --build        # db + api + web + dex + seq + jaeger
```

Web UI: http://localhost:3000 · API: http://localhost:8080 (`/healthz`, `/api/health`)

Compose interpolates secrets from `.env` and refuses to start without them; `.env` is gitignored — never commit it.
