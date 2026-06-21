---
schema_version: 1
type: overview
confidence: told
synced_at: <SHA — set by setup/update>
---

# Map — entry point

> The navigation hub. Start here, then drill down into a module / shared layer / insight.
> `meta/setup.md` populates this file; `meta/update.md` keeps `synced_at` current.

## Sync state

- **App repo:** _(e.g. f2)_
- **Branch documented:** _(e.g. main)_
- **synced_at:** `<SHA>` — the app commit this KB was last verified against.
- **Last full re-scan:** _(date / SHA)_

## Modules (business areas)

| Module | What it covers | Entry |
|---|---|---|
| _… filled by setup …_ | | `modules/<m>/overview.md` |

## Shared layers (cross-cutting Rails)

`shared/controllers.md` · `views.md` · `jobs.md` · `services.md` · `concerns.md` ·
`testing.md` · `core-extensions.md` · `config.md` · `multitenancy.md` · `caching.md` ·
`security.md` · `integrations.md`

## Insights (cross-cutting registers)

`insights/danger-zones.md` · `performance.md` · `improvements.md` · `reuse-catalog.md` · `gotchas.md`

## Coverage

| Area | Status | Notes |
|---|---|---|
| _… filled as modules are documented …_ | | |
