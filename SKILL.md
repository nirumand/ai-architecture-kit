---
name: arch-docs-as-code
description: Use this skill whenever the user is documenting software architecture in a source-code repository, especially when AI coding agents will co-read the docs. Triggers include writing or updating arc42 documentation, creating or updating ADRs (Architecture Decision Records), drafting PRDs (Product Requirement Documents), setting up a `docs/` folder, creating a `CLAUDE.md` or `AGENTS.md` bootstrap file, drawing C4 diagrams as Mermaid, deciding "PRD vs ADR vs arc42", or any mention of "docs-as-code", "design records", or "architecture documentation". Trigger even if the user mentions only one artifact (only ADRs, only arc42) — this skill ensures the whole stack stays consistent and AI-navigable. Trigger even when the user does not say the word "skill" or "documentation" — phrases like "where should I write this down?", "we just decided X, update the docs", or "set up the repo for a new service" are all in scope.
---

# Architecture Docs as Code (arc42 + C4 + ADR + PRD)

This skill helps an architect document a software project inside a Git repo so that **both humans and AI coding agents** can navigate it without drifting. It enforces one specific opinionated stack:

- **arc42 (slim, 10 chapters)** — the living architecture snapshot
- **C4 as Mermaid** — the only structural notation
- **ADR (Nygard-style, append-only)** — the decision log
- **PRD (lean, product intent only)** — the "what and why" before code
- **`CLAUDE.md` / `AGENTS.md`** at the repo root — the AI bootstrap

If the user wants a different convention (e.g. RFC-only, ArchiMate, Confluence-as-source-of-truth), this skill is the **wrong tool** — say so and stop.

---

## Core principles

These drive every decision below.

1. **Three artifacts, three questions.** PRD = *what* and *why* (product intent). ADR = *why this technical choice* (point in time). arc42 = *how it works now* (present state). Never blur them.
2. **One concept per file.** AI context is finite. A 5-file architecture you can load three of beats one 80-page doc you can't.
3. **Append-only ADRs.** Decisions are never edited — they are superseded. The history is the value.
4. **One notation policy per repo.** C4 (as Mermaid) for structure, sequence diagrams for runtime, nothing else. Declared in writing in `docs/architecture/README.md`.
5. **Code-adjacent docs stay code-adjacent.** Per-component READMEs live next to the code, not in `docs/`. `docs/` is for system-wide artifacts.

---

## Decision tree — what is the user asking for?

Before writing anything, classify the request:

- **"Set up docs for a new project / repo"** → copy the `assets/` scaffolding into the user's repo. Tailor `CLAUDE.md` and the arc42 chapter stubs to the actual stack. Read `references/arc42-chapters.md` for what to fill in vs. leave as a stub.

- **"We decided X, update the docs"** → this is an **ADR + arc42 update**, not a PRD. Read `references/adr-conventions.md` and `references/linking-conventions.md`. Write the ADR first, then update arc42 §5/§6/§9 as needed, then back-link.

- **"Product wants feature X"** → start with a **PRD draft**. Read `references/prd-conventions.md`. Identify the likely ADRs that will follow but do **not** pre-specify tech in the PRD.

- **"Where should this go — PRD or ADR or arc42?"** → consult the boundaries table in `references/prd-conventions.md` and answer with a short rationale, not just a verdict.

- **"Review this doc"** → load the relevant `references/*-conventions.md` and check against its rules. Common smells are listed in each file.

- **"Write a CLAUDE.md / AGENTS.md"** → start from `assets/CLAUDE.md` and tailor. The bootstrap must stay short — it routes, it does not document.

If the request does not fit any of these, ask the user to clarify before generating files.

---

## Folder structure (canonical)

```
repo-root/
├── CLAUDE.md                    ← AI bootstrap (asset: assets/CLAUDE.md)
└── docs/
    ├── README.md                ← human nav
    ├── architecture/            ← arc42-slim
    │   ├── README.md            ← notation policy declaration (REQUIRED)
    │   └── 01..10-*.md
    ├── adr/                     ← append-only decision log
    │   ├── _template.md
    │   └── NNNN-*.md
    ├── prd/                     ← product intent
    │   └── _template.md
    ├── concepts/                ← glossary, domain model
    ├── guides/                  ← runbooks, how-to
    └── api/                     ← contracts (often generated)
```

The full scaffolding lives in `assets/`. To set up a new repo, copy the contents of `assets/` to the repo root.

Do **not** invent additional top-level folders inside `docs/` without asking the user. If new categories appear necessary (e.g. `security/`, `compliance/`), surface this as a question — it usually means the user has a real need that should be discussed, not silently encoded.

---

## Notation policy (non-negotiable)

This stack uses arc42 as the **document template** and C4 as the **only structural notation**. They are not competing — arc42 is notation-agnostic and explicitly accepts C4 as a valid choice.

- **Structural diagrams** (chapters 3, 5, 7) → C4, written as Mermaid `C4Context` / `C4Container` / `C4Component` blocks.
- **Runtime diagrams** (chapter 6) → Mermaid `sequenceDiagram`. C4 deliberately does not cover dynamic views.
- **Anything else** → not allowed without an ADR. No free-form boxes, no PlantUML mixed in, no `.png` exports as source of truth.

This policy is declared in `docs/architecture/README.md` so it is reviewed in PRs and cannot be silently violated. Full rationale and exceptions in `references/notation-policy.md`.

---

## Linking conventions

The link discipline turns a pile of files into a knowledge graph. Read `references/linking-conventions.md` for the full rules. The mechanical core:

1. Every PRD's front-matter lists `related_adrs: [NNNN, ...]` — populated as ADRs are written, never edited again after the PRD is shipped.
2. Every ADR's *Context* section names the triggering PRD (or "no PRD — internal tech decision").
3. Every arc42 §5 building-block table has a **"Decisions"** column linking to ADR numbers — never to PRDs. PRDs get archived; ADRs are forever.
4. ADR and PRD numbers are **independent sequences**. Don't try to align them.
5. Superseding an ADR creates ADR-(N+1) with `status: accepted`, supersedes ADR-N. The old ADR's status changes to `superseded by ADR-(N+1)`. That single field change is the **only** edit ever made to an accepted ADR.

---

## Workflow — creating new content

**New PRD** → copy `assets/docs/prd/_template.md` → fill in *Problem, Goals, Non-goals, FRs, NFRs, Constraints*. Do not specify technology choices. If the user starts proposing tech, redirect them: "that belongs in an ADR, let's get the PRD right first."

**New ADR** → copy `assets/docs/adr/_template.md` → next available number (zero-padded to 4 digits). Mandatory sections: Context, Decision, Consequences, **Alternatives considered (with reasons for rejection)**, References. The rejected alternatives are the most valuable part — they prevent the AI agent from re-proposing them later.

**Update arc42** → identify which chapters are affected (usually §5 and/or §6, sometimes §8 or §9). Update the building-block table's "Decisions" column with the new ADR number. Refresh the relevant Mermaid diagram. Do **not** copy the ADR's *Consequences* into arc42 — link to it.

**New repo setup** → copy `assets/` into the repo. Tailor `CLAUDE.md` to the stack. Fill in chapters 1, 2, 3, 4 of arc42 (these are stable enough to write upfront). Leave 5–10 with placeholder text indicating they will be populated as the system grows.

---

## Common pitfalls (catch these in review)

- **Editing an accepted ADR in place.** Almost always wrong. Supersede instead.
- **PRD specifying technology** ("use Kafka", "REST API"). Push back — that's an ADR's job. PRD says "async with at-least-once delivery"; ADR picks Kafka.
- **arc42 chapters that re-state ADR rationale.** They drift. Link, don't duplicate.
- **Free-form diagrams alongside C4.** Either everything structural is C4, or nothing is. No mixing without an ADR overriding the policy.
- **Per-component documentation in `docs/`.** Belongs next to the code (`src/<module>/README.md`).
- **`CLAUDE.md` growing into a manual.** It's a router. If it exceeds ~80 lines, something needs to move into `docs/`.
- **Missing back-links.** A PRD without `related_adrs`, an ADR without a PRD reference, or an arc42 building block without a Decisions column entry — all break navigation. Treat as bugs.

---

## References

Load only when relevant — do not pre-load all of them.

- `references/arc42-chapters.md` — what goes in each of the 10 chapters; front-matter; cross-chapter rules.
- `references/adr-conventions.md` — ADR template explained; supersession; bad-ADR smells.
- `references/prd-conventions.md` — PRD scope; what does NOT belong; PRD-to-ADR handoff.
- `references/notation-policy.md` — C4 + Mermaid + sequence diagrams; rationale and exceptions.
- `references/linking-conventions.md` — full linking rules with examples.
- `references/lifecycle-example.md` — a worked feature flowing PRD → ADR(s) → arc42 update with diffs.

## Assets

Files in `assets/` are **starting files for the user's repo**, not internal docs. To set up a new repo:

1. Copy `assets/CLAUDE.md` to the repo root.
2. Copy `assets/docs/` to `<repo-root>/docs/`.
3. Tailor each file to the actual project — the templates are skeletons, not finished documents.
