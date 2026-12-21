# Development Standards

> **Owner:** Engineering Lead | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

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

## 3. How to Use
- Follow the `kebab-case.md` standards on every PR.
- Copy `API-SPEC.md` and `DATABASE-SCHEMA.md` into your project's `docs/` folder when designing new endpoints or data models.
