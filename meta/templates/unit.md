---
schema_version: 1
module: <module>
type: model            # model|service|job|controller|concept
unit: <ClassOrConcept>
confidence: verified
source: app/.../<file>.rb#<Symbol>
synced_at: <SHA>
status: active
tags: []
related: []
---

# <ClassOrConcept>

## Responsibility
_1–2 sentences: what it's for._

## Key methods
| Method | Does | Notes / why |
|---|---|---|
| `#method` | … | … |

## State / fields (logic-bearing)
_Fields that drive behavior (+ type if schemaless); embedded vs referenced associations._

## Associations & cascades
_belongs_to/has_many/embeds…; flag `dependent: :destroy/:delete_all`._

## Side effects
_Callbacks (after_save/create/destroy — note no after_commit if no transactions), enqueues,
external calls._

## Collaborators
_Calls → … · Called by → … (code-visible only)._

## Tenancy
_Does it switch/scope correctly before touching data? Any leak risk?_

## Risks / danger zones
_Cross-link `../../insights/danger-zones.md`._

## QA notes
_Branch points = test candidates; weak coverage._

## Ops notes
_Queues, external deps, operational gotchas._

## Not visible to static analysis
_Metaprogramming / raw queries / dynamic attrs / ENV-flags, if any._
