# Development Checklist

> **Owner:** Engineering Lead | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

**When to Use:** Complete this self-check **before** marking a Pull Request ready for review.

---

## 1. Branch, Commits & PR Hygiene
- [ ] Branch created from `main` using `feat/`, `fix/`, `chore/`, or `docs/` naming.
- [ ] Commits follow Conventional Commits (`<type>(<scope>): <summary>`).
- [ ] PR description explains *what* changed, *why*, and links the relevant issue/PRD/ADR.
- [ ] Diff is self-reviewed; no unrelated refactors, debug `print`/`console.log`, or dead code.

## 2. Code Quality & Architecture
- [ ] Code is formatted and passes all linter and type-checker rules locally.
- [ ] Logic is modular with no duplicated blocks; edge cases and errors are handled explicitly.
- [ ] External HTTP, database, and LLM calls have explicit timeouts.
- [ ] Configuration uses centralized startup config (no hardcoded URLs, magic numbers, or secrets).

## 3. API & Database (If Applicable)
- [ ] Endpoints follow `api-conventions.md` (versioned path, standard error envelope, pagination cap).
- [ ] Database queries use parameterized bindings/ORM (no SQL string interpolation).
- [ ] Schema changes use version-controlled, backward-compatible migrations.

## 4. AI / LLM / Agents (If Applicable)
- [ ] Prompts are versioned in the repository, not concatenated inline.
- [ ] LLM outputs used by code are schema-validated; retrieval filters by tenant/user permissions.
- [ ] Agent loops enforce `max_steps`, timeout, cost budget, and HITL gates for high-impact tools.
- [ ] Offline evals pass for any prompt, model, or retrieval change.

## 5. Testing & Security
- [ ] Unit and/or integration tests added or updated for all new behavior and bug fixes.
- [ ] All tests pass locally and in CI.
- [ ] `.env.example` updated if new environment variables were added; no secrets committed.
