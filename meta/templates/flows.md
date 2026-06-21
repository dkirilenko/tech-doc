---
schema_version: 1
module: <module>
type: flow
confidence: verified
synced_at: <SHA>
tags: []
---

# <Module> — flows

> Cross-unit sequences. Each flow names the trigger, the ordered steps with `path#symbol`,
> where tenancy is established, and failure/partial-state behavior.

## Flow: <name>
- **Trigger:** _(request / job / callback)_ — `path#symbol`
- **Tenancy established at:** `path#symbol`
- **Steps:**
  1. `A#method` → …
  2. `B#method` → …
- **Side effects:** _(enqueues, emails, external calls)_
- **Failure / partial state:** _(what's left inconsistent if a step fails — no transactions?)_
