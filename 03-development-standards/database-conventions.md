# Database Conventions

> **Owner:** Engineering Lead | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Keep database schemas clean, performant, and safe to evolve in production without data loss or downtime.

## 2. Scope
Applies to all relational databases used in Reditus Labs projects. (Document stores and vector databases follow `DATABASE-SCHEMA.md` and `04-ai-engineering/llm-rag-guidelines.md`.)

## 3. Standards
- **Naming:** Table and column names **MUST** use `snake_case` (e.g., `user_accounts`, `created_at`). Tables **MUST** use plural nouns.
- **Primary Keys & Timestamps:** Every table **MUST** have a primary key (`id`, preferring `UUIDv7`, `ULID`, or monotonic `BIGINT` to avoid random B-tree fragmentation) and audit timestamps (`created_at`, `updated_at`) stored as timezone-aware UTC timestamps.
- **Constraints & Integrity:** Foreign keys, `NOT NULL`, and `UNIQUE` constraints **MUST** be enforced at the database level, not only in application code.
- **Parameterized Queries:** All queries **MUST** use parameterized bindings or ORM query builders.
- **Migrations:**
  - Every schema change **MUST** be managed via version-controlled migration scripts—manual schema edits in staging/production are prohibited.
  - Migrations **MUST** be backward-compatible with the currently running application version during rolling deployments (use expand-and-contract for renames/drops).
- **Indexing:** Foreign keys and columns frequently used in `WHERE`, `JOIN`, or `ORDER BY` clauses **MUST** be indexed.

## 4. Recommended Practices
- Use soft deletes (`deleted_at`) for user-owned or auditable records instead of hard `DELETE`s, unless legal/GDPR erasure requires hard deletion.
- Document schemas and relationships in `DATABASE-SCHEMA.md`.
- Test migrations against a realistic data volume in staging before running in production.

## 5. Avoid
- `SELECT *` in application queries—explicitly select needed columns.
- N+1 query patterns inside loops.
- Running unbatched data backfills, blocking index builds (prefer concurrent/online index creation), or long-running transactions that hold locks during peak traffic.
- Storing unencrypted secrets or raw sensitive tokens in database columns.

## 6. Verification
- Reviewers inspect migration files, constraints, indexes, and rollback safety on every PR touching `data/` or migrations.
- Query plans (`EXPLAIN ANALYZE`) are checked for new complex or high-volume queries.

## 7. Exceptions
Analytical/OLAP warehouses or append-only event logs may omit `updated_at` or foreign keys when justified in `DATABASE-SCHEMA.md`.
