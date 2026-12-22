# Changelog

All notable changes to **Reditus Engineering OS (REOS)** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added
- Added proprietary and confidential `LICENSE` for Reditus Labs and linked it from `README.md`.

---

## [1.0.0] - 2026-12-21

### Added
- **Phase 1 — Foundation:**
  - Root `README.md` defining REOS purpose, scope, adoption model, mandatory vs. recommended rules, repository structure, and governance.
  - `CONTRIBUTING.md` defining PR workflow, document metadata/structure conventions, exception handling, and SemVer release policy.
  - `CHANGELOG.md` initialized.
- **Phase 2 — Core Engineering Templates:**
  - Added `02-product-and-architecture/PRD.md`, `HLD.md`, and `ADR.md`.
  - Added `03-development-standards/API-SPEC.md` and `DATABASE-SCHEMA.md`.
  - Added `05-quality-and-security/TEST-PLAN.md`.
  - Added `06-deployment-and-maintenance/DEPLOYMENT.md` and `HANDOVER.md`.
- **Phase 3 — Engineering Standards:**
  - Added `01-engineering-handbook/README.md`.
  - Added `03-development-standards/coding-standards.md`, `project-structure.md`, `api-conventions.md`, and `database-conventions.md`.
  - Added `04-ai-engineering/llm-rag-guidelines.md`, `agent-engineering.md`, and `ai-evaluation.md`.
  - Added `05-quality-and-security/README.md` and `06-deployment-and-maintenance/README.md`.
- **Phase 4 — Checklists:**
  - Added `05-quality-and-security/development-checklist.md`, `code-review-checklist.md`, `security-checklist.md`, and `release-checklist.md`.
- **Pre-v1.0.0 Enhancements:**
  - Added `.github/PULL_REQUEST_TEMPLATE.md`, `.github/CODEOWNERS`, and `.github/workflows/docs-check.yml`.
  - Added `07-case-studies/` (`README.md`, `PRODUCT-CASE-STUDY.md`, `FRONTEND-CASE-STUDY.md`, and `SEO-CASE-STUDY.md`) for shipped product, frontend, and public website case studies (replacing `PRODUCT-BLUEPRINT.md`).
  - Added folder-level `README.md` indexes for `02-product-and-architecture/`, `03-development-standards/`, and `04-ai-engineering/`, and document index tables to `05-quality-and-security/README.md` and `06-deployment-and-maintenance/README.md`.
  - Added `06-deployment-and-maintenance/POST-MORTEM.md` and `03-development-standards/frontend-conventions.md`.
  - Added starter `.env.example`/`.gitignore` snippets to `project-structure.md`, AI data-tier table to `llm-rag-guidelines.md`, and illustrative examples to `HLD.md`, `API-SPEC.md`, `TEST-PLAN.md`, `DEPLOYMENT.md`, and `HANDOVER.md`.
