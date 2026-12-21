# Coding Standards

> **Owner:** Engineering Lead | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Ensure code across Reditus Labs is readable, maintainable, consistent, and safe to modify by any engineer on the team.

## 2. Scope
Applies to all application code, libraries, infrastructure scripts, and tests written at Reditus Labs, regardless of language or framework.

## 3. Standards
- **Formatting & Linting:** Every repository **MUST** configure an automated formatter and linter (e.g., Prettier/ESLint, Ruff/Black) and enforce it in CI.
- **Clarity & Single Responsibility:** Functions and modules **MUST** have a single, clear purpose. Extract shared logic instead of duplicating code blocks.
- **Explicit Error Handling:** Errors **MUST** be handled explicitly at boundaries—never swallow exceptions silently (`except: pass` or empty `catch {}`). Include actionable context without leaking internal stack traces or secrets to end users.
- **Type Safety:** Typed languages or type annotations (e.g., TypeScript `strict: true`, Python type hints on public functions) **MUST** be used for all new services.
- **Timeouts on External Calls:** Every HTTP, database, and LLM call **MUST** specify an explicit timeout.
- **Comments:** Comments **MUST** explain *why* a non-obvious decision or invariant exists, not *what* the syntax does.

## 4. Recommended Practices
- Prefer early returns / guard clauses over deeply nested `if/else` blocks.
- Keep functions small (typically < 40 lines) and files cohesive.
- Use immutable data structures and pure functions for core business logic where practical.
- Document public modules, classes, and API handlers with concise docstrings.

## 5. Avoid
- Magic numbers or hardcoded environment-specific URLs/timeouts—use named constants or config.
- Over-engineering abstractions ("speculative generality") for one-off use cases.
- Mutating shared global state.
- Leaving commented-out dead code or `TODO`s without an owner/issue reference.

## 6. Verification
- CI runs formatter, linter, and type checker on every PR.
- Reviewers check readability, error handling, timeouts, and absence of duplication using `code-review-checklist.md`.

## 7. Exceptions
Legacy repositories without strict typing may adopt type annotations incrementally on touched files, provided the plan is approved by the Engineering Lead.
