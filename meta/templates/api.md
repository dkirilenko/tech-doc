---
schema_version: 1
module: <module>
type: controller       # or "flow" for GraphQL surface; rename file graphql.md if GraphQL
unit: <SurfaceName>
confidence: verified
source: app/controllers/.../<x>_controller.rb
synced_at: <SHA>
tags: [api]
---

# <Module> — API surface

> Only create if a real external surface exists (REST controllers / GraphQL types).
> Document the contract + gates; link to the units that back it — don't duplicate logic.

## Endpoints / types
| Route / Type.field | Method | Auth gate | Tenancy gate | Backed by |
|---|---|---|---|---|
| `…` | GET | … | … | [`Unit`](<unit>.md) |

## Auth & tenancy
_How access is enforced (concern/macro/in-action scope); where the tenant switch happens._

## Notes
_Serialization (e.g. Blueprinter), pagination, versioning, gotchas._
