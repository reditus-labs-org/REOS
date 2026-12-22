# Changelog

All notable changes to **Reditus Engineering OS (REOS)** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Fixed
- Corrected Tier 2 one-page `PRD.md` section references to `1, 3, 6, 8` across all docs.
- Fixed section numbering in `PRODUCT-CASE-STUDY.md` (`11`–`13` and `13.1`).
- Replaced undefined `Domain Owner` / `Standard Owner` terms with Governance table owner references.
- Included interns in `LICENSE` Section 1 authorized users.

---

## [1.0.1] - 2026-12-22

### Added
- Added proprietary and confidential `LICENSE` for Reditus Labs and linked it from `README.md`.
- Added `SECURITY.md` with `redituslabs@gmail.com` vulnerability reporting contact.
- Added `TIERS.md` (Tier 1 vs. Tier 2 small-work track) and `GLOSSARY.md` (gating definitions).

### Changed
- Assigned named owners (**Rahul Balaskandan**, **Ronnie A Jeffrey**, **John Jusvin J**, **Aswath S**) across all standards, checklists, templates, and exception paths.
- Updated `.github/PULL_REQUEST_TEMPLATE.md` for Linear (`RED-123`) and solo Tier 2 self-review.
- Deduplicated `PRODUCT-CASE-STUDY.md` to link to `PRD.md`, `HLD.md`, `API-SPEC.md`, `DATABASE-SCHEMA.md`, `TEST-PLAN.md`, `DEPLOYMENT.md`, and `HANDOVER.md`, and standardized `Document Information` blocks across all case-study templates.
- Updated `database-conventions.md` (`UUIDv7`/`ULID`, UTC timestamps, relational scope, real lock risks), `release-checklist.md` (pre-deploy tagging, Tier 2 gating), `api-conventions.md`/`API-SPEC.md` (`422`), and `agent-engineering.md` (pre-authorized client automations + PII-redacted traces).

### Fixed
- Removed dead `.github/CODEOWNERS`, pinned `docs-check.yml` actions by commit SHA with `permissions: contents: read`, and fixed `SEO-CASE-STUDY.md` CTA URLs and `Article` structured data.
- Fixed `README.md` directory tree, `01-engineering-handbook/README.md` branch-protection claim, `FRONTEND-CASE-STUDY.md` breakpoints, and missing index sections.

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
