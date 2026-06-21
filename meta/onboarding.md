# meta/onboarding.md — Build content per module (scan → understand → verify → write)

> Run per module (and per shared layer) after `setup.md`. Goal: documentation deep enough
> that an engineer + Claude can read, debug, and edit safely **without re-reading everything**.
> Work code-first: investigate the logic fully, then write verified entries.

## Order
Do the highest-logic / highest-risk modules first (money, tenancy, approvals). Cheap CRUD
modules last. For a large codebase, one module per pass keeps context focused.

## Per-module procedure

1. **Inventory the units.** List the module's models, services, jobs, controllers, searches,
   GraphQL types — with `path#symbol`. Decide granularity per `meta/granularity.md`
   (own file vs a line in `overview.md` vs link-out to a shared layer).

2. **Read & understand every method** of each unit that earns a file (see `CLAUDE.md` §5).
   For each unit capture:
   - **Responsibility** — what it's for, in one or two sentences.
   - **Key methods** — what each meaningful method *does* and *why* (behavior, not signatures).
   - **State/fields that carry logic** — and `field` types if schemaless; embedded vs referenced.
   - **Side effects** — callbacks (`after_save`/`after_create`/`after_destroy` and the lack of
     `after_commit` if the ORM has no transactions), enqueues, external calls, cascades
     (`dependent:`).
   - **Collaborators** — what it calls / what calls it (only what's visible in code).
   - **Tenancy** — does this unit switch/scope correctly before touching data?
   - **Risks / danger-zone hits** — flag and cross-link to `insights/danger-zones.md`.
   - **Reusable logic** — note in `insights/reuse-catalog.md` if others should use it.
   - **QA notes** (branch points = test candidates) and **Ops notes** (queues, external deps)
     where relevant.

3. **Verify against code.** Every claim must be confirmed in the source. If something isn't
   visible to static analysis (metaprogramming, raw queries, dynamic attrs, ENV/flags), say
   so explicitly. Mark `confidence`: `verified` / `inferred` / `told`.

4. **Ask the human** on business "why", ambiguous domain placement, tenancy correctness, and
   what a gem is actually used for. Batch these questions at the end of the pass; record
   answers as `told`.

5. **Write the files** from `meta/templates/`, each with a metadata block. Fill the module
   `overview.md` (boundary + unit list + links), unit files, `flows.md` if there are
   cross-unit sequences, and `api.md`/`graphql.md` only if a surface exists. Single source +
   links — never duplicate a unit documented elsewhere.

6. **Update cross-cutting registers** as you go: `insights/danger-zones.md`, `performance.md`,
   `reuse-catalog.md`, `gotchas.md`, and the `glossary.md` for new business terms.

7. **Set `synced_at`** on each new file to the current app SHA; refresh coverage in `map.md`.

## Reconcile existing docs (at the very end)
After the code-derived KB exists, compare it to any pre-existing documentation. Where they
agree, optionally link/fold in. Where they disagree, **trust the code** and note the doc as
stale. Don't let old docs seed unverified claims into the KB.

## Output
A documented module: `overview.md` + unit files (+ flows/api), all with metadata, all
verified, cross-links into `shared/` and `insights/`, coverage updated in `map.md`.
