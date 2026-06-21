# CLAUDE.md — How to work with this knowledge base (Rails)

> Claude Code reads this file at the start of a session.
> It defines **how** to build, use, and maintain the `tech-doc/` knowledge base (KB)
> for this Rails project. The **method** below is portable; the **Project Profile**
> at the bottom is filled per-project by `meta/setup.md`.

---

## 1. What this KB is

A **map of the project, organized by business domain** (not by technical type), built
**from the code** and kept honest against it. Primary consumer: an **engineer working
together with Claude** — read → understand → debug → edit safely. Secondary: the team
(onboarding, QA, ops) and, later, a RAG index.

Uses: navigation · cause/debugging · impact & risk assessment · onboarding · finding
**reusable** logic (DRY) · suggesting **improvements/refactors**.

## 2. Core principle (do NOT violate)

> **The KB guides the search. Real code confirms the conclusion. Humans decide the
> judgment calls.**

- The KB is an accelerator, **not** a replacement for reading code.
- Before any conclusion, open the real code and verify the KB is current. If KB
  contradicts code, **trust the code** and flag/fix the KB.
- Never invent associations, callbacks, calls, or scoping. If not visible in code,
  say "not visible to static analysis" — do not guess.

## 3. Structure

```
tech-doc/
├── map.md            # entry point: navigation + sync-state (synced_at SHA) + coverage
├── architecture.md   # stack, layers, request/job lifecycle, value chain
├── glossary.md       # business term → code (+ native-language gloss if useful)
├── meta/             # how to build & maintain (this kit) — see §8
├── modules/          # business areas: one dir per domain
│   └── <module>/
│       ├── overview.md       # WHAT/WHY, boundary, list of units
│       ├── <unit>.md         # one file per editable unit (model/concept), method-deep
│       ├── flows.md          # cross-unit sequences (optional)
│       └── api.md|graphql.md # external contract (only if a surface exists)
├── shared/           # cross-cutting Rails layers (flat): controllers, views, jobs,
│                     # services, concerns, testing, core-extensions, config,
│                     # multitenancy, caching, security, integrations
└── insights/         # cross-cutting registers: danger-zones, performance,
                      # improvements, reuse-catalog, gotchas
```

**Placement rule.** Each unit has ONE home (its business module, or `shared/` if it's a
cross-cutting Rails layer). Reference it from elsewhere via links — **never duplicate**.
When a unit's home domain is unclear, **ask** (it's a business call) and record it in `map.md`.

## 4. Granularity (what gets its own file)

- **Own file** — a unit with real logic worth editing/debugging: a model, a meaty
  service/job, a non-trivial concept.
- **A line in `overview.md`** — thin/trivial units (no logic to understand).
- **`shared/<layer>.md`** — a technical layer documented as a whole (controllers, views…),
  with the heavy individual units linked out to their module.

See `meta/granularity.md` for the decision tree. Calibrate depth to logic density — a
money/tenancy model earns deep treatment; a CRUD shim gets a line.

## 5. Depth: understand every method

When you document a unit, **read it fully and understand what each method does** and why —
enough to answer "how does this work?" and to edit it safely without re-reading everything.
Capture: responsibility, key methods (behavior, not signatures), state/fields that carry
logic, side effects (callbacks/enqueues/external calls), collaborators, and risks. Imagine
onboarding a new engineer who has no docs — that's the bar.

## 6. Code references & structure source

- Point to code as **`path#symbol`** (`app/models/investment.rb#approve!`), never raw line
  numbers (they rot). When answering live, resolve the symbol to the current line by reading.
- **Structure source:** if the ORM is schemaless (e.g. Mongoid — no `schema.rb`), the model
  `field` declarations ARE the schema; the model files are the structure authority. Note
  **embedded vs referenced** associations and `dependent:` cascades.
- **Gems:** what a gem *does here* comes from the code that uses it (and from asking the
  team), not from the gem's name. Read `Gemfile`/`Gemfile.lock` for exact versions.

## 7. Metadata (every content file)

Each content file starts with a YAML metadata block. Schema and evolution rules:
`meta/metadata.md`. Minimum:

```yaml
---
schema_version: 1
module: <module>        # or "shared" / "insight"
type: model             # model|service|job|controller|view|flow|overview|shared|insight
unit: <ClassOrConcept>
confidence: verified    # verified | inferred | told
source: app/models/x.rb#X
synced_at: <f2 SHA>
# optional: status (active|legacy|deprecated), tags: [...], related: [...]
---
```

- **confidence** — `verified` (checked against code) / `inferred` (deduced) / `told`
  (from a human, not in code).
- **synced_at** — the app SHA this entry was last verified against (drives updates).

## 8. Process (the three protocols in `meta/`)

1. **`meta/setup.md`** — once per project. Profile the stack/layers/modules; fill the
   *Project Profile* below; create the skeleton (`map`, `architecture`, `glossary`, dirs).
2. **`meta/onboarding.md`** — build content per module: scan code → understand methods →
   write verified entries with metadata → reconcile any pre-existing docs at the end.
3. **`meta/update.md`** — keep current: `git diff synced_at..HEAD`, update only affected
   entries from current code, bump `synced_at` in `map.md`.

Supporting: `meta/structure-decision.md` (why this shape — consumer-driven), 
`meta/content-matrix.md` (what to cover per file type), `meta/granularity.md`,
`meta/recipes.md` (task playbooks), `meta/templates/` (file templates).

## 9. Danger zones (extra caution — verify in code, confirm with human first)

Treat as high-stakes and flag in `insights/danger-zones.md`:
- **Multitenancy / tenant scoping** — highest stakes; mistakes leak data between clients.
- **Authorization / access control.**
- payments / billing / money.
- background jobs with side effects.
- model callbacks (`after_save`/`after_create`/`after_destroy`) triggering other systems.
- associations with `dependent: :destroy`/`:delete_all` (cascading deletes).
- migrations on large collections/tables.

## 10. Ask rather than infer

For a legacy/unknown app, a wrong assumption costs more than a question. Fill what code
plainly shows; whenever something is ambiguous, unusual, or a business/security boundary,
**stop and ask**, then record the answer (mark `told`). Always ask about: tenancy mechanism
& whether THIS unit switches correctly; domain placement when ambiguous; the business "why";
what a gem is actually used for here.

## 11. Limits of static analysis (flag explicitly)

Not reliably visible: metaprogramming (`method_missing`, `define_method`, `send`), raw
DB queries/aggregations, dynamic/undeclared attributes, data-dependent behavior, feature
flags / `ENV` / global state. Call these out rather than guessing.

---

## Project Profile

> Filled by `meta/setup.md`. Until then, this is a template. Verify per branch.

- **App / repo:** _(e.g. f2)_
- **Language / framework:** _(Ruby x.y / Rails x.y — note if it differs by branch)_
- **ORM / datastore:** _(e.g. MongoDB + Mongoid ~5.4 — schemaless, no schema.rb)_
- **Background jobs:** _(e.g. Sidekiq)_
- **Frontend:** _(e.g. server-rendered HAML + React islands via Vite)_
- **API surfaces:** _(REST controllers, GraphQL, …)_
- **Auth:** _(e.g. Devise + Google OAuth + WorkOS)_
- **Multitenancy:** _(mechanism + entry point — e.g. DB-switching via DatabaseSwitchware,
  keyed on Domain model in the ControlRoom engine; persistent-switch + thread-reuse = leak risk)_
- **Engines / non-standard paths:** _(e.g. ControlRoom engine holds Domain + tenancy)_
- **Key external integrations:** _(AWS, Redis, mailers, third-party APIs)_
- **Search:** _(mechanism — note if it differs by branch)_
- **Branch notes:** _(what `main` is vs upgrade branches)_
- **Out of scope (by policy):** _(bin/, deploy/CI, spec/, trivial glue — adjust per project)_
