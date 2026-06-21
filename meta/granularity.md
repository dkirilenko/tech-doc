# meta/granularity.md — How fine to slice (file vs line vs link)

> Calibrate depth to **logic density**. Documentation worth maintaining covers things worth
> editing/debugging; trivial glue gets a mention, not a page.

## Decision tree (per unit)

1. **Does it carry real logic** worth understanding to edit/debug safely?
   - **Yes →** its **own file** in its module (`modules/<m>/<unit>.md`).
   - **No (thin CRUD shim, value object, trivial wrapper) →** a **line in the module
     `overview.md`** (name + one-line purpose + `path#symbol`). No separate file.

2. **Is it a cross-cutting technical layer** (controllers, views, jobs, concerns, config…)
   rather than business logic?
   - Document the **layer as a whole** in `shared/<layer>.md`.
   - If an individual unit in that layer is logic-heavy, give it a file in its **business
     module** and **link** to it from the shared layer (don't duplicate).

3. **Is it cross-cutting knowledge** (a risk, a perf hotspot, reusable logic, a gotcha)
   rather than a unit?
   - It's a **register entry** in `insights/`, cross-linked from the unit.

## Depth calibration
- **Deep** (every method, fields, side effects, risks): money, tenancy, approvals, anything
  in a danger zone, anything central to a feature.
- **Medium** (responsibility + key methods + collaborators): typical services/models.
- **Shallow** (a line): CRUD shims, trivial presenters, generated boilerplate.

## Single source + links
A unit is documented in **exactly one place**. Everywhere else references it by link. If you
feel the urge to restate a unit's behavior in a second file, link instead — duplication is
how a KB goes stale in two places at once.

## Out of scope (default, adjust per project)
Build/deploy (`bin/`, CI config, Dockerfile), tests (`spec/`), and trivial presentation glue
(simple helpers, asset shims) are out of scope unless they carry real logic. Record the
project's out-of-scope policy in the `CLAUDE.md` Project Profile.
