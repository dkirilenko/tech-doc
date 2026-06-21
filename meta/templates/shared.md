---
schema_version: 1
module: shared
type: shared
unit: <LayerName>      # e.g. Controllers, Views, Jobs, Multitenancy
confidence: verified
source: <primary path, e.g. app/controllers/application_controller.rb>
synced_at: <SHA>
tags: []
---

# Shared: <Layer>

## Role in this app
_What this technical layer does and the conventions it follows here._

## Conventions / base classes / mixins
_Base controllers, shared concerns, filters, helpers — with `path#symbol`._

## Notable units
| Unit | Role | Home / doc |
|---|---|---|
| `<X>` | … | logic-heavy → link to its module: `../modules/<m>/<x>.md` |

## Gotchas / version caveats
_Framework-version-specific behavior; surprising conventions._

## Cross-links
_Modules and insights that depend on this layer._
