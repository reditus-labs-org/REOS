# Code Review Checklist

> **Owner:** Engineering Lead | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

**When to Use:** Reviewers use this checklist to verify every Pull Request before approving. Label blocking feedback `[Blocker]` and optional suggestions `[Nit]`.

---

## 1. Correctness & Scope
- [ ] Changes match the PR description, linked issue, or `PRD.md`/`HLD.md`.
- [ ] Edge cases, null/empty states, and failure paths are handled safely.
- [ ] No unintended side effects or breaking changes to existing contracts.

## 2. Maintainability & Standards
- [ ] Code is easy to read without verbal explanation; comments explain *why*, not *what*.
- [ ] No duplicated logic that should be extracted into a shared helper.
- [ ] Follows `project-structure.md` boundaries (transport vs. domain vs. data).
- [ ] Significant architectural or standards-exception decisions are documented in an `ADR.md`.

## 3. Security & Reliability
- [ ] All external inputs are validated at the boundary with strict schemas.
- [ ] Authorization/ownership checks are enforced server-side on every protected resource.
- [ ] No secrets, tokens, or unmasked PII in code, tests, or logs.
- [ ] External calls (HTTP, DB, LLM) have explicit timeouts and safe error handling.

## 4. Data & Migrations (If Applicable)
- [ ] Queries are parameterized and free of obvious N+1 patterns.
- [ ] Migrations are backward-compatible and have a clear rollback path.
- [ ] Appropriate indexes exist for new query filters/joins.

## 5. Tests & Verification
- [ ] Automated tests cover happy paths, edge cases, and error responses.
- [ ] CI checks (lint, typecheck, tests, vulnerability scan) are green.
- [ ] For AI changes: eval results (pass rate, latency, cost) are attached.
