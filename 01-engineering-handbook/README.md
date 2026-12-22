# Engineering Handbook

> **Owner:** Ronnie A Jeffrey (CTO) | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Establish a consistent, predictable workflow for how Reditus Labs engineers use Git, write commits, open Pull Requests, and review code.

## 2. Scope
Applies to all engineers, contractors, and automated bots contributing to any Reditus Labs repository.

## 3. Standards

### Git Workflow & Branching
- `main` **MUST** remain deployable at all times. Direct pushes to `main` are prohibited on active product repositories.
- All changes **MUST** be developed on short-lived branches created from `main` using the format:
  - `feat/<short-description>`
  - `fix/<short-description>`
  - `chore/<short-description>`
  - `docs/<short-description>`
- Branches **MUST** be deleted after merging.

### Commit Messages
- Commits **MUST** follow Conventional Commits (`<type>(<scope>): <imperative summary>`), e.g., `feat(auth): enforce JWT expiration check`.
- Allowed types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `perf`.
- Commit messages **MUST** explain *why* for non-obvious changes in the commit body.

### Pull Requests
- Every PR **MUST** have a clear title, a summary of what changed and why, linked issue/PRD/ADR (if applicable), and proof of verification (test output or screenshots).
- Every PR **MUST** pass CI checks (lint, tests, security scan) and receive at least **one** human approval before merging (Tier 1), **or** complete a documented solo self-review against `05-quality-and-security/development-checklist.md` when a single engineer owns a Tier 2 repository.
- Authors **MUST** self-review their diff against `05-quality-and-security/development-checklist.md` before requesting review.

### Code Review Responsibilities
- Reviewers **MUST** verify correctness, security boundaries, error handling, test coverage, and adherence to REOS standards using `05-quality-and-security/code-review-checklist.md`.
- Reviewers **MUST** distinguish blocking issues (`[Blocker]`) from non-blocking suggestions (`[Nit]`).
- Authors **MUST** resolve all blocking comments before merging.

## 4. Recommended Practices
- Keep PRs small (< 400 lines changed) so reviews stay fast and thorough.
- Use squash-and-merge for feature branches to keep `main` history clean and linear.
- Respond to review requests within 1 business day.

## 5. Avoid
- Mixing unrelated refactors and feature work in the same PR.
- Merging with failing CI or skipped tests.
- Vague commit messages like `wip`, `fix stuff`, or `updates`.
- Rubber-stamping large PRs without reading the diff.

## 6. Verification
- Active multi-contributor product repositories **SHOULD** enable branch protection rules on `main` to enforce PRs, CI status checks, and required approvals.
- Reviewers check commit format, PR description completeness, and checklist items before approving.

## 7. Exceptions
Emergency hotfixes to restore a broken production service may be expedited with verbal approval from Ronnie A Jeffrey (CTO) or Rahul Balaskandan (CEO), provided a follow-up review and post-mortem occur within 24 hours.
