# Database Schema Specification

> **Purpose & When to Use:** Copy this template into your product repository (e.g., `docs/DATABASE-SCHEMA.md`) when designing a new data store or making major schema changes. Review it alongside `03-development-standards/database-conventions.md` before writing migrations.

## Document Information
- **Project:** [Project Name]
- **Author:** [Name / Role]
- **Version:** 0.1.0
- **Status:** Draft | In Review | Approved | Deprecated
- **Last Updated:** YYYY-MM-DD
- **Database Engine:** [e.g., PostgreSQL 16 / MySQL 8 / DynamoDB / Vector Store]

---

## Instructions for Completing This Template
1. Align naming, primary keys, timestamps, and migration practices with `03-development-standards/database-conventions.md`.
2. Include an Entity-Relationship (ER) diagram for non-trivial schemas.
3. Explicitly note indexes, uniqueness constraints, foreign-key delete behavior, and PII fields.
4. Remove these instructions before finalizing.

---

## 1. Purpose & Data Architecture
*Summarize what data is stored, expected growth/volume, and retention requirements.*

- **Primary Workload:** [OLTP / Analytics / Hybrid / Vector Retrieval]
- **Estimated Growth:** [e.g., ~50k rows/month in `events`]
- **Retention & Archival Policy:** [e.g., Soft-delete users; purge audit logs after 365 days]

---

## 2. Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : owns
    PROJECTS ||--o{ TASKS : contains
    USERS {
        uuid id PK
        string email UK
        timestamp created_at
    }
    PROJECTS {
        uuid id PK
        uuid owner_id FK
        string name
        timestamp created_at
    }
```

---

## 3. Entities & Tables

### Table / Collection: `users`
- **Purpose:** Stores authenticated user accounts.
- **PII / Sensitive Columns:** `email` (encrypted at rest; masked in logs).

| Column / Field | Type | Nullable | Default | Constraints / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` | No | `gen_random_uuid()` | Primary Key |
| `email` | `varchar(255)` | No | — | Unique index (`idx_users_email`) |
| `status` | `varchar(32)` | No | `'active'` | Enum: `active`, `suspended`, `deleted` |
| `created_at` | `timestamptz` | No | `now()` | Immutable |
| `updated_at` | `timestamptz` | No | `now()` | Updated on row modification |

**Indexes:**
- `PRIMARY KEY (id)`
- `UNIQUE INDEX idx_users_email (email)`

---

## 4. Relationships & Integrity Rules

| Parent | Child | Cardinality | On Delete Behavior | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| `users` | `projects` | 1 : N | `RESTRICT` | Prevent accidental deletion of users with active projects |

---

## 5. Migration & Rollback Strategy

- **Migration Tool:** [e.g., Alembic / Prisma / Flyway / raw SQL]
- **Backward Compatibility:** [e.g., Expand-and-contract pattern for zero-downtime column renames/drops]
- **Seed Data Requirements:** [Default roles, lookup tables]
- **Rollback Plan:** [Every forward migration has a tested down-migration or documented recovery SQL]
