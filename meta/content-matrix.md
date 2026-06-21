# meta/content-matrix.md — What each file type must cover

> A checklist to keep entries uniform and complete (anti-drift; also keeps future RAG chunks
> consistent). Not every row applies to every unit — but consciously skip, don't forget.

## `modules/<m>/overview.md`
- [ ] What the module is **for** (business purpose) and its **boundary** (what's in / out).
- [ ] The **value** it provides / where it sits in the product flow.
- [ ] **Unit list** with one-line each + links to unit files.
- [ ] Links to relevant `shared/` layers and `insights/` entries.
- [ ] Open questions / `told` business context.

## `modules/<m>/<unit>.md` (model / service / job / concept)
- [ ] **Responsibility** (1–2 sentences).
- [ ] **Key methods** — behavior + why (not signatures).
- [ ] **State/fields that carry logic** (+ types if schemaless; embedded vs referenced).
- [ ] **Associations** (and `dependent:` cascades).
- [ ] **Side effects** — callbacks, enqueues, external calls (note absence of `after_commit`
      if the ORM lacks transactions).
- [ ] **Collaborators** — calls / called-by (visible in code only).
- [ ] **Tenancy** — does it switch/scope correctly?
- [ ] **Risks** → cross-link `insights/danger-zones.md`.
- [ ] **Reuse** → note in `insights/reuse-catalog.md` if broadly useful.
- [ ] **QA notes** (branch points, weak coverage) · **Ops notes** (queues, deps).
- [ ] Metadata block, `confidence`, `synced_at`.

## `modules/<m>/flows.md`
- [ ] The cross-unit **sequence** (who calls what, in order), with `path#symbol`.
- [ ] Trigger (request? job? callback?) and where tenancy is established.
- [ ] Failure / partial-state notes.

## `modules/<m>/api.md` | `graphql.md` (only if a surface exists)
- [ ] Endpoints / types / fields exposed, with auth & tenancy gates.
- [ ] Which units back each — link, don't duplicate.

## `shared/<layer>.md`
- [ ] The layer's role + conventions in this app.
- [ ] Notable shared units; link the heavy ones to their module home.
- [ ] Gotchas / framework-version caveats.

## `insights/*.md`
- **danger-zones** — the high-stakes list with concrete `path#symbol` hits + why.
- **performance** — hotspots, N+1s, expensive queries/aggregations.
- **improvements** — refactor candidates, anti-patterns, suggestions.
- **reuse-catalog** — "this already exists, use it" registry (DRY).
- **gotchas** — tribal knowledge / surprising behavior.
