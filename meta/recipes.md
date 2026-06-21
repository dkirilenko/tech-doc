# meta/recipes.md — Task playbooks

> Repeatable procedures for common KB-backed tasks. Each: start from `map.md`, drill down,
> confirm against code, link findings. Add new recipes as patterns recur.

## "How does feature X work?"
1. `map.md` → find the owning module → `overview.md`.
2. Drill into the unit files; read `flows.md` for cross-unit sequence.
3. Confirm against the real code (`path#symbol`); answer with current line refs.

## "What breaks if I change unit Y?" (impact / risk)
1. Open `Y.md` → collaborators (calls / called-by), callbacks, enqueues, `dependent:` cascades.
2. Check `insights/danger-zones.md` for Y; check `flows.md` it participates in.
3. List affected units + tests to run. Verify each edge in code — static analysis misses
   metaprogramming/raw queries; flag those.

## "Where should this new code live / is there something already?" (DRY)
1. Check `insights/reuse-catalog.md` and the relevant module overview.
2. If it exists → link/extend it. If new → place per `granularity.md` + placement rule;
   ask on ambiguous domain.

## "Debug this bug"
1. Reproduce the entry point (controller/job) → trace via `flows.md` + unit files.
2. Check `insights/gotchas.md` and tenancy (`shared/multitenancy.md`) — common root causes.
3. Confirm the suspect method in code; propose the fix; note any new gotcha back into KB.

## "Suggest improvements / refactor"
1. Read the unit + `insights/performance.md` + `improvements.md`.
2. Propose changes grounded in code; record accepted ideas in `improvements.md` with
   `path#symbol` and rationale.

## "Onboard me to module Z"
1. `modules/Z/overview.md` → units in dependency order → `flows.md`.
2. Surface its danger zones and gotchas. Answer follow-ups from the unit files, confirming
   in code.

## "Update the KB after code changes"
Follow `meta/update.md` (diff-driven, or `--full` workflow). Bump `synced_at`.
