# Project: <PROJECT_NAME>

This file is the entry point for AI coding agents (Claude Code, Cursor, Copilot Workspace, etc.). For human onboarding, see [`docs/README.md`](docs/README.md).

**Keep this file short.** It routes; it does not document. If it grows beyond ~80 lines, something needs to move into `docs/`.

---

## What this project is

<One paragraph. What it does, who uses it, what it is explicitly NOT.>

## Architecture at a glance

- **Style**: <e.g. modular monolith, event-driven, hexagonal, microservices>
- **Primary stack**: <e.g. Java 21, Spring Boot 3, Postgres 16, Kafka>
- **Full architecture**: [`docs/architecture/`](docs/architecture/)
- **Why we made the choices we did**: [`docs/adr/`](docs/adr/)
- **What we are currently building**: [`docs/prd/`](docs/prd/)

---

## Documentation flow

Read top to bottom — this is the lifecycle:

- **What we're building** (intent, product) → [`docs/prd/`](docs/prd/)
- **Why we built it that way** (decisions, append-only) → [`docs/adr/`](docs/adr/)
- **How it works now** (living architecture) → [`docs/architecture/`](docs/architecture/)

When proposing changes:

1. If product behavior changes → check `docs/prd/` for active PRDs first.
2. If an architectural pattern changes → check `docs/adr/` for prior decisions.
3. **Never propose a pattern that contradicts an accepted ADR** without explicitly suggesting a superseding ADR.

---

## Conventions you MUST follow

- **Language / stack**: <e.g. TypeScript strict, no `any`; or Java 21, no field injection>
- **Tests**: <e.g. Vitest; co-locate `*.test.ts` next to source>
- **Commits**: <e.g. Conventional Commits>
- **Diagrams**: Mermaid only. C4 (`C4Context`, `C4Container`, `C4Component`) for structural views. `sequenceDiagram` for runtime views. No other notation without an ADR. See [`docs/architecture/README.md`](docs/architecture/README.md) for the full notation policy.
- **Before adding a new dependency**: search `docs/adr/` for prior decisions on similar choices.
- **Before changing a public API**: see [`docs/api/`](docs/api/).
- **Component-level docs** live next to the code they describe (`src/<module>/README.md`), not in `docs/`.

---

## How to find things

- **Domain terms** → [`docs/concepts/glossary.md`](docs/concepts/glossary.md)
- **Why is X built this way?** → [`docs/adr/`](docs/adr/) (search by topic in front-matter `tags`)
- **How do I run / deploy?** → [`docs/guides/`](docs/guides/)
- **API contracts** → [`docs/api/`](docs/api/)

---

## Things NOT to do

- Don't add new top-level folders without an ADR.
- Don't introduce ORMs / frameworks / data stores other than those already accepted in `docs/adr/`.
- Don't write to <legacy_table_or_system> — see ADR-<NNNN> for the migration path.
- Don't edit accepted ADRs in place. Supersede them with a new ADR.
- Don't put implementation detail in PRDs, or product intent in ADRs. They have different jobs.
- Don't duplicate ADR rationale into arc42 chapters. Link instead.

---

## Project-specific notes for the agent

<Add anything that is genuinely specific to this project that the agent would otherwise get wrong. Examples:>

- <"The legacy `users_v1` table is read-only; all new code goes through the `UserService` aggregate.">
- <"Outbound HTTP must use the `HttpClient` wrapper for tracing — never `fetch` / `RestTemplate` directly.">
- <"`/internal/*` endpoints are not authenticated and must never expose user data.">

Keep this list short. If a rule is general, put it in the conventions section above. If it needs a longer explanation, write an ADR and link to it from here.
