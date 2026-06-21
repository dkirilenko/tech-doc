# meta/update.md — Keep the KB current (git-diff driven)

> The KB mirrors a branch (usually `main`) and stores the last-verified app SHA as
> `synced_at` in `map.md`. Updates are driven by the diff since that SHA. Code is truth.

## Mode A — default: incremental, diff-driven

1. **Confirm the branch is pulled.** Read `synced_at` from `map.md`.
2. If `HEAD == synced_at` → nothing changed; say so and stop (unless you have pending
   opportunistic findings).
3. `git diff --name-only synced_at..HEAD -- app lib engines` (adjust paths to the project).
   For each changed code file:
   - Read the **current** code.
   - Update its KB entry to match — or create one (via `meta/templates/`) if the unit now
     matters. Ask the user on domain/business ambiguity → mark `told`.
4. **Cascade.** If associations / callbacks / enqueues / scoping / `dependent:` changed,
   update `flows.md`, `insights/danger-zones.md`, `shared/multitenancy.md`,
   `insights/gotchas.md`, `insights/performance.md` as needed.
5. **Bump** `synced_at` in `map.md` to `git rev-parse HEAD`; refresh coverage.
6. **Report:** what changed, new danger zones, what needs manual review (metaprogramming /
   raw queries / tenancy).

## Mode B — `--full`: whole-code re-scan (workflow)

Don't read all code in one context. Launch a **Workflow** fanning out one agent per module
(+ each shared layer + an "uncovered areas" agent). Each agent:
- reads its module's KB entries AND finds the corresponding code,
- verifies entries against current code,
- returns structured findings: `missing_units` (code with no KB home), `inaccuracies` (KB
  contradicts code), `gaps` (under-documented logic-heavy units) — each with `path#symbol`
  + severity.

Then the **main loop** applies findings sequentially (avoid parallel writes to one file),
asks the user on business/tenancy/security ambiguity (mark `told`), bumps `synced_at`, and
reports per-module counts + what needs human decision.

> `--full` also catches **self-introduced drift** from fast batch edits — re-verify
> line-by-line before rewriting.

## Always
- Trust current **code** over old KB. Don't touch entries the change didn't affect.
- **Branch policy:** KB mirrors the documented branch. Do not record branch-only/unmerged
  code as current — queue it as pending until merged.
- **Opportunistic:** if you spot anything the KB misses/misstates while reading (even outside
  the diff), fix that entry too, and re-verify its `synced_at`.
