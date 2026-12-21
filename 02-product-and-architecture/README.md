# Product & Architecture

> **Owner:** Engineering Lead / CTO | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Provide copyable templates for defining *what* a product does, *how* it is architected, and *why* key technical decisions were made before implementation begins.

## 2. Documents in This Section

| Document | Type | When to Use |
| :--- | :--- | :--- |
| [PRD.md](./PRD.md) | Template | Starting a new product, major feature, or significant change |
| [HLD.md](./HLD.md) | Template | Designing system components, data flow, and integrations after PRD approval |
| [ADR.md](./ADR.md) | Template | Recording significant architectural, technology, or standards-exception decisions |

## 3. Recommended Workflow
1. Copy `PRD.md` into your project's `docs/` folder and align on problem, scope, and acceptance criteria.
2. Copy `HLD.md` to map components, external integrations, and reliability/security boundaries.
3. Create numbered `ADR`s (e.g., `docs/adr/0001-choose-postgres.md`) whenever a major trade-off is decided.
