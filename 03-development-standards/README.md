# Development Standards

> **Owner:** Ronnie A Jeffrey (CTO) | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Define how Reditus Labs engineers structure repositories, write maintainable backend/frontend code, design HTTP APIs, and model/migrate databases.

## 2. Documents in This Section

| Document | Type | Purpose |
| :--- | :--- | :--- |
| [coding-standards.md](./coding-standards.md) | Standard | Formatting, linting, error handling, typing, timeouts, and maintainability |
| [frontend-conventions.md](./frontend-conventions.md) | Standard | Component boundaries, UI states, accessibility (a11y), and client-side security |
| [project-structure.md](./project-structure.md) | Standard | Standard repo layout, layer separation, config validation, and starter configs |
| [api-conventions.md](./api-conventions.md) | Standard | REST URLs, versioning, standard error envelope, pagination, and idempotency |
| [database-conventions.md](./database-conventions.md) | Standard | Naming, PKs/timestamps, constraints, parameterized queries, and safe migrations |
| [API-SPEC.md](./API-SPEC.md) | Template | Copyable API contract specification for service endpoints |
| [DATABASE-SCHEMA.md](./DATABASE-SCHEMA.md) | Template | Copyable database schema, ER diagram, and migration plan |

## 3. Standards & How to Use
- Follow the lowercase standard files (e.g., `coding-standards.md`, `api-conventions.md`) on every PR.
- Copy `API-SPEC.md` and `DATABASE-SCHEMA.md` into your project's `docs/` folder when designing new endpoints or data models (Tier 1).

## 4. Avoid
- Bypassing `api-conventions.md` error envelopes or `database-conventions.md` migration safety rules.
- Scattering raw environment variable lookups across business logic (`project-structure.md`).

## 5. Verification
- Automated linters, type checks, and schema/migration reviews run on every PR before merge.

## 6. Exceptions
Justified deviations from any development standard must be documented in an `ADR.md` or PR description and approved per `CONTRIBUTING.md`.
