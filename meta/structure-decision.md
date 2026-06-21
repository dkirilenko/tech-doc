# meta/structure-decision.md — Why this shape (consumer-driven)

> Structure must follow a **consciously chosen primary consumer** — not grow by accident.
> This file records the decision so the KB doesn't drift into an arbitrary shape. Re-read it
> before adding a new top-level kind of file.

## The decision rule

1. **Name the primary consumer.** Who reads this most, to do what?
2. **List the options.** Show at least two structural models and their trade-offs.
3. **Choose consciously**, and record the choice here.

## The options (Rails KB)

| Model | Organizes by | Best for | Cost |
|---|---|---|---|
| **Unit-by-domain** | one file per editable unit, grouped by business module | an **engineer + agent** who read→debug→**edit** specific units | more files; aspects of one unit split across its file |
| **Aspect-by-domain** | per domain: overview/logic/api/data-model/… | **RAG / Q&A** (uniform, embeddable chunks) | editing means touching several aspect files; logic gets split from the code unit |
| **By technical type** | all models / all controllers together | framework-level sweeps | business logic scatters; poor for "how does feature X work" |

## The choice (this kit)

**Primary consumer: an engineer working with Claude** to read, debug, and **edit** code —
not a Q&A chatbot. → **Unit-by-domain.** One file per editable unit so a question maps to a
file you can also change; modules group by business area so impact/onboarding follow the
product, not the framework.

**Technical layers** (controllers, views, jobs…) don't belong to one business module, so they
live **flat in `shared/`**. **Cross-cutting findings** (danger, performance, reuse,
improvements, gotchas) are registers in `insights/` — they aggregate across modules.

**RAG comes later and is *derived*, not authored.** We author for the human+agent and project
a RAG view from it (metadata + `.vectorignore` + self-contained sections are the hooks). We
do **not** contort the authoring structure to suit an embedder.

## When to add a new top-level kind
Only if a real consumer need isn't served by `modules/` (a unit's home), `shared/` (a
technical layer), or `insights/` (a cross-cutting register). Otherwise it belongs in one of
those. Record any addition here with its consumer justification.
