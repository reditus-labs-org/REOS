# Quality & Security Standards

> **Owner:** Ronnie A Jeffrey (CTO) | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Define minimum quality, testing, and security requirements so Reditus Labs ships reliable software without preventable vulnerabilities.

## 2. Scope
Applies to all backend services, frontend applications, automation scripts, and AI workflows across Reditus Labs.

## 3. Standards

### Testing Expectations
- All new business logic and bug fixes **MUST** include automated tests (unit and/or integration).
- Critical user journeys and auth boundaries **MUST** have integration or E2E test coverage.
- Tier 1 major releases (see `GLOSSARY.md`) **MUST** be backed by a completed `TEST-PLAN.md`. Minor releases and Tier 2 projects use PR checks and PRD acceptance criteria as their exit criteria.

### Input Validation & Access Control
- All external inputs (HTTP bodies, query params, headers, webhooks, uploaded files, LLM tool arguments) **MUST** be validated at the boundary using strict schemas.
- Authorization checks **MUST** be enforced server-side on every protected endpoint and resource query (never trust client-supplied user IDs or roles).
- Database queries **MUST** use parameterized queries or ORM bindings—string interpolation in SQL is prohibited.

### Secrets Management
- Secrets, API keys, passwords, and private certificates **MUST NOT** be committed to Git, logged, or hardcoded in source files.
- Secrets **MUST** be injected via environment variables or a managed secrets manager, with `.env.example` documenting required keys without values.

### Dependency & Vulnerability Checks
- Dependencies **MUST** be pinned via lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `uv.lock`, `poetry.lock`, etc.).
- Automated vulnerability scanning **MUST** run in CI; Critical and High CVEs in production dependencies **MUST** be patched or explicitly mitigated before release.

### Release Readiness
- Every production release **MUST** pass `release-checklist.md`, and **MUST** pass `security-checklist.md` on initial launch and whenever auth, data handling, or dependencies change.

## 4. Recommended Practices
- Enable secret-scanning pre-commit hooks or GitHub push protection on all repositories.
- Separate test fixtures from production data; use synthetic or anonymized data in non-production environments.
- Rotate API keys and service credentials on a regular schedule (at least every 90 days for high-privilege keys).

## 5. Avoid
- Disabling TLS verification (`verify=False`) or CORS wildcards (`*`) with credentials in production.
- Logging raw request headers (`Authorization`, `Cookie`) or PII.
- Ignoring failing tests with `@skip` to unblock a release.

## 6. Verification
- CI runs automated tests, linters, and dependency audit checks on every PR.
- Reviewers verify input validation, auth checks, and absence of hardcoded secrets using `code-review-checklist.md` and `security-checklist.md`.

## 7. Exceptions
Temporary acceptance of a known vulnerability (e.g., no upstream patch available) requires documented mitigation and sign-off from Ronnie A Jeffrey (CTO) and Rahul Balaskandan (CEO) in an ADR or release note.

## 8. Documents in This Section

| Document | Type | Purpose |
| :--- | :--- | :--- |
| [TEST-PLAN.md](./TEST-PLAN.md) | Template | Project test strategy, cases, and release exit criteria |
| [development-checklist.md](./development-checklist.md) | Checklist | Pre-PR developer self-check |
| [code-review-checklist.md](./code-review-checklist.md) | Checklist | Reviewer verification gate |
| [security-checklist.md](./security-checklist.md) | Checklist | Auth, input validation, secrets, AI security, and dependencies |
| [release-checklist.md](./release-checklist.md) | Checklist | Production Go/No-Go and post-deploy verification |
