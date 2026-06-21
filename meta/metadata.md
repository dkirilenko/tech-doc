# meta/metadata.md — Metadata schema (the YAML block on every content file)

> Single source of truth for the metadata block. It serves three jobs: **trust**
> (`confidence`), **freshness** (`synced_at`), and **discovery** (module/type/tags — also the
> future RAG hook). Keep it small; add fields only when they earn their keep.

## Current schema — `schema_version: 1`

```yaml
---
# --- versioning ---
schema_version: 1          # bump when these field rules change; lets tools migrate old files

# --- identity (core, required) ---
module: investments        # business module, or "shared" / "insight"
type: model                # model|service|job|controller|view|flow|overview|shared|insight
unit: Investment           # the class/concept this file documents (omit for overviews)

# --- trust & freshness (core, required) ---
confidence: verified       # verified | inferred | told
source: app/models/investment.rb#Investment   # primary path#symbol
synced_at: 7975bc77        # app SHA this file was last verified against

# --- discovery (optional) ---
status: active             # active | legacy | deprecated
tags: [money, tenancy, approval]
related: [cost, forecast, approvals/approval]   # links to sibling docs
---
```

## Field rules

| Field | Required | Values / notes |
|---|---|---|
| `schema_version` | yes | integer; current = **1** |
| `module` | yes | a module dir name, or `shared` / `insight` |
| `type` | yes | one of the enum above |
| `unit` | for unit files | class/concept; omit on `overview`/`map`/`architecture`/`glossary` |
| `confidence` | yes | `verified` checked vs code · `inferred` deduced · `told` from human |
| `source` | yes (unit files) | `path#symbol`; multiple → list the primary |
| `synced_at` | yes | app SHA; bumped by `meta/update.md` |
| `status` | no | defaults to `active` |
| `tags` | no | lowercase keywords; reuse existing tags before inventing |
| `related` | no | doc slugs/paths for navigation & future graph |

## Evolving the schema (yes, it can change)

Metadata is meant to grow. To add/change a field:
1. Decide it's worth it (does a consumer — agent, human, or RAG — actually use it?).
2. Add it here with its rule, **bump `schema_version`**.
3. New files use it immediately; old files are valid as-is.
4. **Backfill** lazily via `meta/update.md` (when a file is touched) or in a dedicated pass.

Because every file carries `schema_version`, a future migration/RAG-export script can tell
which files predate a field and handle them. **No field is ever required retroactively** —
absence is allowed; treat missing optional fields as default.
