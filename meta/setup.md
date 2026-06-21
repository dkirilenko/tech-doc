# meta/setup.md — Step 0: profile the project & build the skeleton

> Run once when attaching this kit to a new Rails project. Goal: understand the project's
> shape well enough to fill the **Project Profile** in `CLAUDE.md` and lay down the
> directory skeleton. No deep per-unit documentation yet — that's `onboarding.md`.

## Inputs
- The app repo, beside this `tech-doc/`.
- `CLAUDE.md` symlinked into the app root (so Claude reads the method in app sessions).

## Steps

1. **Detect the stack.** Read `Gemfile` + `Gemfile.lock` (exact versions), `.ruby-version`,
   `config/application.rb`, `config/environments/*`, `package.json`/frontend build config.
   Determine: language/framework version (note if it differs by branch), ORM/datastore,
   background-job system, frontend approach, API surfaces, auth, search.
   - ⚠️ Verify per branch — don't assume an upgrade branch's stack is `main`'s.
   - Do **not** open secret-bearing files (`*.yml` credentials, `.env`, key files) to read
     their contents; you only need to know they exist and what they configure.

2. **Find non-standard paths.** Look beyond `app/`: Rails **engines** (`engines/`,
   `components/`, gem-path engines), `lib/`, custom autoload paths. Note where core
   concerns (e.g. tenancy, the tenant key model) actually live.

3. **Identify the tenancy mechanism (if multitenant).** What's the switch, where's its entry
   point, is it scoped (restores) or persistent (leak risk with thread reuse)? Does the app
   fail loudly or silently default if you don't switch? **Ask the human** if unclear — this
   is the top danger zone. Record in the Profile + `shared/multitenancy.md`.

4. **Draft the module list (business areas).** From routes, top-level model groupings, and
   directory names, propose the business domains. **This is a business call** — present the
   proposed list and **ask the user** to confirm/rename/merge. Record the agreed list in
   `map.md`. (Technical layers are NOT modules — they go in `shared/`.)

5. **Fill the Project Profile** in `CLAUDE.md` with verified facts (mark anything told-only).

6. **Create the skeleton:**
   - `map.md`, `architecture.md`, `glossary.md` (fill the high-level sections you now know).
   - `modules/<each-module>/overview.md` (stub from the template).
   - `shared/*.md` stubs for the layers that exist.
   - `insights/*.md` stubs.
   - Set `synced_at` in `map.md` to `git rev-parse HEAD`.

7. **Report:** the detected stack, the agreed module list, open questions for the human,
   and the recommended order for `onboarding.md` (start with the highest-logic / highest-risk
   module).

## Output
A populated Project Profile, a skeleton tree, and a confirmed module list in `map.md`.
Ready for `meta/onboarding.md`.
