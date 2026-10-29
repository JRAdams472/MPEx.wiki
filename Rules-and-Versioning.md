# Rules and Versioning

MPEx treats every piece of business logic as a versioned, immutable artifact. See `docs/rules-versioning.md` for the deep dive.

## Artifact types

| Artifact | Content | Editor |
|---|---|---|
| `decision` | GoRules JDM decision graph (`jdm` JSONB) | JDM editor |
| `expression` | ZEN expression source (`expression` text) | Expression library |
| `matrix` | Adjustment-matrix spec — row/col ZEN expressions + cell values | Matrix grid editor |
| `rate_sheet` | Rate × lock-term price grid + product code | Rate-sheet grid editor |

## Storage model

- Rows are append-only, keyed `(key, status, published_at)` — `status` is `draft` or `published`.
- `PUT /api/{type}/{key}` writes a **draft** (key regex `^[A-Za-z0-9][A-Za-z0-9._-]{0,127}$`, spec ≤ 1 MiB).
- `DELETE` removes the draft; published rows are never mutated or deleted.
- Every mutation writes an attributed `audit_events` row in the same transaction.

## Publications

`POST /api/publications` atomically stamps every changed draft as `published` under a named publication (label ≤ 200 chars). A publication is a point-in-time resolution over the artifact rows — the unit of "what's live".

## Resolution

- `asOf` query param resolves each artifact's **latest published row ≤ timestamp**; `asOf=draft` (or omitted on admin reads) shows working drafts.
- Evaluation resolves a full snapshot through `SnapshotStore` (single `DISTINCT ON (key)` query, fingerprint-cached) then evaluates with zero further DB access.
- Historic re-pricing: pass a past publication's `asOf` and the exact same rules that were live then are re-executed.
