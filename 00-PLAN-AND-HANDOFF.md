# `arch-docs-as-code` — Skill Plan & Handoff

> **Purpose of this file**: Hand off enough context for another AI session (or a human) to finish building this Claude skill. Read this first, then `SKILL.md` and `CLAUDE.md`.

---

## What this skill is

A Claude skill that helps an architect document a software project inside a Git repository so that **both humans and AI coding agents** can navigate it without drifting. It enforces one specific opinionated stack:

- **arc42 (slim, 10 chapters)** — the living architecture snapshot
- **C4 as Mermaid** — the only structural notation
- **ADR (Nygard-style, append-only)** — the decision log
- **PRD (lean, product intent only)** — the "what and why" before code
- **`CLAUDE.md` / `AGENTS.md`** at the repo root — the AI bootstrap

If a user wants a different convention (RFC-only, ArchiMate, Confluence-as-source-of-truth), this skill is the wrong tool.

---

## Why the skill is needed

Claude knows arc42 and C4 from training data, but in practice tends to:

- Mix notations (free-form boxes alongside C4) without declaring a policy
- Edit ADRs in place instead of superseding them (breaks the historical record)
- Put implementation detail in PRDs or product intent in ADRs (smears the boundaries)
- Forget the back-link discipline that makes the docs navigable
- Re-propose patterns that were rejected in earlier ADRs

The skill encodes these as hard rules with worked examples.

---

## Proposed folder structure

```
arch-docs-as-code/
├── SKILL.md                          ← orchestrator: triggers, decision tree, pointers
├── references/                       ← Claude reads on demand (rules + rationale)
│   ├── arc42-chapters.md             ← what goes in each of the 10 chapters
│   ├── adr-conventions.md            ← ADR template explained, append-only, supersession, smells
│   ├── prd-conventions.md            ← PRD scope, what does NOT belong, PRD→ADR handoff
│   ├── notation-policy.md            ← C4 + Mermaid + sequence; nothing else
│   ├── linking-conventions.md        ← PRD ↔ ADR ↔ arc42 link discipline
│   └── lifecycle-example.md          ← worked feature: PRD → ADR(s) → arc42 update with diffs
└── assets/                           ← copied into the user's repo as starting files
    ├── CLAUDE.md                     ← repo-root bootstrap for AI agents
    └── docs/
        ├── README.md                 ← human nav
        ├── architecture/
        │   ├── README.md             ← notation policy declaration
        │   ├── 01-introduction-and-goals.md
        │   ├── 02-constraints.md
        │   ├── 03-context-and-scope.md
        │   ├── 04-solution-strategy.md
        │   ├── 05-building-blocks.md
        │   ├── 06-runtime-view.md
        │   ├── 07-deployment-view.md
        │   ├── 08-crosscutting-concepts.md
        │   ├── 09-quality-requirements.md
        │   └── 10-risks-and-tech-debt.md
        ├── adr/
        │   ├── README.md
        │   ├── _template.md
        │   └── 0001-record-architecture-decisions.md
        ├── prd/
        │   ├── README.md
        │   └── _template.md
        ├── concepts/
        │   └── glossary.md
        ├── guides/
        │   └── .gitkeep
        └── api/
            └── .gitkeep
```

### Why split this way

- **`SKILL.md`** stays under ~250 lines so it always fits in context. It is a router, not a manual.
- **`references/`** holds the *rules and rationale* — read only when Claude is actually doing the relevant task (writing an ADR → load `adr-conventions.md`).
- **`assets/`** holds *files Claude copies into the user's repo* — empty templates, the bootstrap, the chapter stubs.

**Common mistake to avoid in continuation**: do **not** put the templates inside `references/`. They are not rules, they are starting files. Keeping the split clean is what stops `SKILL.md` from becoming a bloated mess.

---

## Status of this handoff package

| File | Status |
|---|---|
| `SKILL.md` | ✅ drafted (see this folder) |
| `assets/CLAUDE.md` | ✅ drafted (see this folder) |
| `references/arc42-chapters.md` | ⬜ to be written |
| `references/adr-conventions.md` | ⬜ to be written |
| `references/prd-conventions.md` | ⬜ to be written |
| `references/notation-policy.md` | ⬜ to be written |
| `references/linking-conventions.md` | ⬜ to be written |
| `references/lifecycle-example.md` | ⬜ partially drafted in source conversation (multi-currency example) |
| `assets/docs/README.md` | ⬜ to be written |
| `assets/docs/architecture/README.md` (notation policy) | ⬜ to be written |
| `assets/docs/architecture/01..10-*.md` | ⬜ stubs to be written |
| `assets/docs/adr/_template.md` | ⬜ template drafted in source conversation |
| `assets/docs/adr/0001-record-architecture-decisions.md` | ⬜ to be written (Michael Nygard's seed ADR) |
| `assets/docs/prd/_template.md` | ⬜ template drafted in source conversation |
| `assets/docs/concepts/glossary.md` | ⬜ stub to be written |

---

## Source conversation — useful drafts already produced

The conversation that led to this skill contains several drafts that should be lifted into the appropriate `references/` and `assets/` files:

1. **PRD template** — already written in conversation under "PRD template (deliberately lean)". Move to `assets/docs/prd/_template.md`.
2. **ADR template** — already written under "`docs/adr/_template.md` — ADR template (Nygard, slightly extended)". Move to `assets/docs/adr/_template.md`.
3. **arc42 §5 example** — written under "`docs/architecture/05-building-blocks.md` — example arc42 chapter". Use as a basis for `assets/docs/architecture/05-building-blocks.md` (with the example content replaced by stubs).
4. **Multi-currency lifecycle example** — partially drafted (Stages 1–3). Finish it and move to `references/lifecycle-example.md` as a worked end-to-end walkthrough.
5. **Notation policy discussion** — the "C4 vs arc42" exchange contains the rationale that should be condensed into `references/notation-policy.md`. Key conclusion: arc42 is the document template, C4 is the only structural notation, and the policy must be declared in writing in `docs/architecture/README.md`.

---

## Test prompts for skill iteration

Use these when running the skill-creator's evaluation loop:

1. *"Set up a fresh `docs/` folder for a new Spring Boot service we're starting."*
   → expects `assets/` scaffolding copied + a tailored `CLAUDE.md`.

2. *"We just decided to drop our Kafka cluster and use Postgres LISTEN/NOTIFY instead. Update the docs."*
   → expects a new ADR (superseding the Kafka ADR), arc42 §5 + §6 updated, link discipline preserved, no in-place edit of the old ADR.

3. *"Product wants multi-tenancy. Where do I put which information?"*
   → expects a PRD draft + a list of likely ADRs that will follow + warning that the PRD must not pre-specify tech.

4. *"Review my ADR-0014 and tell me what's wrong with it."* (with a deliberately bad ADR attached)
   → tests whether the skill catches editing-in-place, missing alternatives, missing PRD link, vague Context, etc.

5. *"Where should I document our retry policy?"*
   → tests cross-cutting concerns judgment: arc42 §8 (Crosscutting Concepts), with an ADR if it's a non-obvious choice. Not a PRD.

---

## Description triggering — notes for optimization

The current description in `SKILL.md` is deliberately "pushy" because Claude tends to undertrigger on documentation tasks (it thinks it can handle them with general knowledge). When optimizing the description with `run_loop.py`:

- **Positive triggers** to preserve: arc42, ADR, PRD, `CLAUDE.md`, `AGENTS.md`, docs-as-code, design records, "where should this go", "update the docs", repo setup.
- **Negative triggers** (should NOT fire): general "write me a README", code documentation (Javadoc, JSDoc), API reference generation, user-facing product documentation. These belong to other tools/skills.
- **Edge cases**: "explain this architecture to me" — could trigger this skill (if writing it down) or not (if just verbally explaining). Lean toward firing only if the user wants a written artifact.

---

## Continuation steps (recommended order)

1. Create the skill folder structure (`mkdir -p arch-docs-as-code/{references,assets/docs/{architecture,adr,prd,concepts,guides,api}}`).
2. Drop `SKILL.md` and `assets/CLAUDE.md` from this package into place.
3. Write `references/notation-policy.md` first — it's the shortest and underpins everything else.
4. Write `references/adr-conventions.md` and `references/prd-conventions.md` (the conventions are the most-used references).
5. Write `references/arc42-chapters.md` (the longest reference; can be a chapter-by-chapter checklist).
6. Write `references/linking-conventions.md` with concrete examples.
7. Write `references/lifecycle-example.md` using the multi-currency walkthrough from the source conversation.
8. Populate `assets/docs/` stubs.
9. Run the skill-creator evaluation loop with the test prompts above.
10. Optimize the description with `run_loop.py` once the skill body is stable.

---

## Open questions for the user before finalizing

- **Microservices variant?** The source conversation flagged that for microservices, each service may want its own slim arc42 + a top-level "system of systems" doc. Decide whether to ship this as a variant inside the skill (e.g. `references/variants/microservices.md`) or as a separate skill.
- **`CLAUDE.md` vs `AGENTS.md`?** Both names exist in the wild. The asset uses `CLAUDE.md`; mention both in the README so the user can rename if their tool of choice expects `AGENTS.md`.
- **Diagram tool fallback.** If a team rejects Mermaid (e.g. they want Structurizr DSL), the notation policy needs an alternative branch. Currently the skill is opinionated and refuses; consider whether to soften this.
- **adesso-specific defaults?** The originating user works at adesso. Decide whether to add an adesso-flavored variant (e.g. preferred stack, ISM classification reminders) or keep the skill vendor-neutral.
