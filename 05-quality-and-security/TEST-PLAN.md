# Test Plan

> **Purpose & When to Use:** Copy this template into your product repository (e.g., `docs/TEST-PLAN.md`) before Tier 1 feature-complete or major release milestones (see `GLOSSARY.md` and `TIERS.md`). Tier 2 small-work projects do not require a separate `TEST-PLAN.md` and use PRD acceptance criteria as exit criteria instead.

## Document Information
- **Project:** [Project Name]
- **Author:** [Name / Role]
- **Version:** 0.1.0
- **Status:** Draft | In Review | Approved | Completed
- **Last Updated:** YYYY-MM-DD
- **Related PRD / HLD:** [Links]

---

## Instructions for Completing This Template
1. Align test levels and coverage expectations with `05-quality-and-security/README.md`.
2. Focus on high-risk workflows, edge cases, and non-functional requirements (performance, security, AI evaluation if applicable).
3. Record actual execution results before sign-off.
4. Remove these instructions before finalizing.

---

## 1. Test Scope & Strategy

### In Scope
- [Core user journeys, API endpoints, background jobs, AI pipelines]

### Out of Scope
- [Third-party internal behavior—mocked at boundary]

### Test Pyramid & Tools

| Test Level | Purpose | Tooling / Framework | Execution Frequency |
| :--- | :--- | :--- | :--- |
| Unit | Business logic, pure functions, edge cases | [e.g., pytest / Vitest] | Every commit / PR |
| Integration | DB queries, API contracts, external mocks | [e.g., Testcontainers / Supertest] | Every PR |
| End-to-End (E2E) | Critical user journeys | [e.g., Playwright] | Pre-release / Staging |
| AI Evaluation (if applicable) | Accuracy, groundedness, latency, cost | [e.g., Eval dataset + rubric] | Prompt/model changes & Pre-release |

---

## 2. Test Environment & Data

- **Environment:** [e.g., Local Docker / Staging]
- **Test Data Strategy:** [Seeded fixtures, anonymized snapshots—never production PII]
- **External Dependencies:** [Mocked vs. sandbox credentials]

---

## 3. Key Test Cases

| ID | Scenario / Workflow | Preconditions | Expected Result | Type | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC-01 | [Valid user login & token refresh] | [Active user account] | [Returns 200 with valid JWT] | Integration | Pending |
| TC-02 | [Unauthorized access to admin route] | [Standard user token] | [Returns 403 FORBIDDEN] | Integration | Pending |
| TC-03 | [Graceful handling of LLM/API timeout] | [Upstream returns 504] | [Bounded retries with exponential backoff, then returns fallback error] | Integration | Pending |

---

## 4. Non-Functional & Security Testing

- **Performance / Load:** [e.g., 100 concurrent requests; p95 < 300ms; 0% 5xx errors]
- **Security Checks:** [Input validation, auth boundaries, dependency vulnerability scan]

---

## 5. Exit Criteria (Go / No-Go)

- [ ] All automated unit and integration tests pass in CI.
- [ ] All Critical/High severity bugs are resolved.
- [ ] Security and release checklists (`05-quality-and-security/`) are completed.
- [ ] AI evaluation thresholds met (if applicable).

---

## 6. Sign-Off

| Role | Name | Decision | Date |
| :--- | :--- | :--- | :--- |
| Ronnie A Jeffrey (CTO) | [...] | Pending | YYYY-MM-DD |
| John Jusvin J (COO) | [...] | Pending | YYYY-MM-DD |

---

## Example (Illustrative Snippet)

> **TC-01 (Invoice Extraction Happy Path):** Given a valid 2-page PDF invoice, when `POST /v1/invoices` is called and the worker completes with a mocked LLM response, then `GET /v1/invoices/{id}` returns `status: "ready_for_review"` with `total_amount` matching the expected fixture.

