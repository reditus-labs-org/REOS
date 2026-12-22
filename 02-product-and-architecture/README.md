# Product & Architecture

> **Owner:** Ronnie A Jeffrey (CTO) | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Provide copyable templates for defining *what* a product does, *how* it is architected, and *why* key technical decisions were made before implementation begins.

## 2. Documents in This Section

| Document | Type | When to Use |
| :--- | :--- | :--- |
| [PRD.md](./PRD.md) | Template | Starting a new product, major feature, or significant change |
| [HLD.md](./HLD.md) | Template | Designing system components, data flow, and integrations after PRD approval |
| [ADR.md](./ADR.md) | Template | Recording significant architectural, technology, or standards-exception decisions |

## 3. Recommended Workflow
1. Copy `PRD.md` into your project's `docs/` folder and align on problem, scope, and acceptance criteria (for **Tier 2** small-work projects, use the 1-page variant with Sections 1, 3, 6, and 8 only).
2. For **Tier 1** projects, copy `HLD.md` to map components, external integrations, and reliability/security boundaries.
3. Create numbered `ADR`s (e.g., `docs/adr/0001-choose-postgres.md`) whenever a significant trade-off is decided (or in Tier 2 only for choices expensive to reverse, such as hosting, CMS, payments, or auth).

## 4. Standards
- Every Tier 1 product **MUST** have an approved `PRD.md` and `HLD.md` before implementation begins; Tier 2 projects **MUST** use the 1-page `PRD.md` variant.
- Significant or hard-to-reverse decisions **MUST** be recorded in an `ADR.md`.

## 5. Avoid
- Writing production code before scope and acceptance criteria are agreed in `PRD.md`.
- Letting `HLD.md` and `ADR.md` go stale after major architectural pivots.

## 6. Verification
- Reviewers check for linked `PRD.md`, `HLD.md` (Tier 1), and `ADR.md` on kickoff and architectural PRs.

## 7. Exceptions
Tier 2 small-work projects follow the 1-page `PRD.md` variant and only require an `ADR.md` for choices expensive to reverse (see [TIERS.md](../TIERS.md)).
