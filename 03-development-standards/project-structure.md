# Project Structure Standards

> **Owner:** Engineering Lead | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Provide a predictable repository layout so any engineer can navigate a new Reditus Labs project in minutes and locate docs, source code, configuration, and tests immediately.

## 2. Scope
Applies to all new repositories created at Reditus Labs.

## 3. Standards
- Every repository **MUST** include at its root:
  - `README.md` (what the project does, REOS baseline version, local setup, how to run tests)
  - `.env.example` (all required environment variables with placeholder/non-secret defaults)
  - `.gitignore` (excluding `.env`, secrets, build artifacts, `node_modules`/`.venv`)
  - Lockfile for dependency management
- Project documentation copied from REOS **MUST** live in `docs/` according to the project's tier (`TIERS.md`):

  | Tier 1 (Full Product) | Tier 2 (Small-Work Track) |
  | :--- | :--- |
  | `PRD.md`, `HLD.md`, `ADR.md`, `API-SPEC.md`, `DATABASE-SCHEMA.md`, `TEST-PLAN.md`, `DEPLOYMENT.md`, `HANDOVER.md` | One-page `PRD.md` (sections 1, 3, 4, 6), conditional `ADR.md`, `HANDOVER.md` (with inline deploy/rollback), `SEO-CASE-STUDY.md` (or `FRONTEND-CASE-STUDY.md`) |
- Source code **MUST** separate entry points/transport (routes, CLI, UI) from core business logic (services/domain) and data access (repositories/clients).
- Configuration **MUST** be centralized and validated at application startup—do not scatter `process.env` / `os.getenv` calls throughout business logic.
- Tests **MUST** mirror the source structure (in `tests/` or co-located `*.test.*` files consistently within the repo).

### Starter `.env.example` & `.gitignore` Snippets
Every new repository should include baseline files like these at the root:

```dotenv
# .env.example (commit this file; never commit .env)
APP_ENV=development
PORT=8000
LOG_LEVEL=INFO
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/app_dev
LLM_API_KEY=replace-me
```

```gitignore
# .gitignore
.env
.env.local
.env.*.local
node_modules/
.venv/
__pycache__/
dist/
build/
.DS_Store
```

## 4. Recommended Practices
Use a clean, predictable top-level layout (adapt folder names to language conventions):

```text
project-name/
├── docs/                  # PRD, HLD, ADRs, API-SPEC, DEPLOYMENT, HANDOVER
├── src/                   # Application source code
│   ├── api/               # HTTP routes, controllers, request/response schemas
│   ├── domain/            # Core business logic (framework-agnostic)
│   ├── data/              # Database models, repositories, migrations
│   ├── integrations/      # External APIs, LLM clients, queues
│   └── config/            # Startup config validation & constants
├── tests/                 # Unit, integration, and E2E tests
├── scripts/               # One-off operational or seed scripts
├── .env.example
├── .gitignore
└── README.md
```

## 5. Avoid
- Dumping all code into a flat `src/` or `utils/` grab-bag directory.
- Circular imports between modules or layers (e.g., `data/` importing from `api/`).
- Mixing build/CI artifacts, local scratch files, or credentials into the repository.

## 6. Verification
- Reviewers check repository layout, presence of `README.md`, `.env.example`, and `docs/` during initial project setup and PR reviews.

## 7. Exceptions
Framework-mandated layouts (e.g., Next.js `app/` router or monorepos with `apps/` and `packages/`) are permitted when documented in the project's `README.md`.
