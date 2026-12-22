# Contributing to REOS

REOS is a living engineering standard owned by the Reditus Labs team. Everyone is encouraged to propose improvements based on real project experience, and changes should go through a Pull Request (or direct commit by a Governance owner for REOS maintenance) so standards remain intentional and well-reviewed.

---

## 1. Governance & Ownership

Every standard and checklist has an assigned owner responsible for reviewing changes in their domain:

| Area | Owner |
| :--- | :--- |
| Overall direction, scope, and releases | Rahul Balaskandan (CEO) |
| `01-engineering-handbook/`, `02-product-and-architecture/`, `03-development-standards/`, `04-ai-engineering/`, `05-quality-and-security/`, `06-deployment-and-maintenance/` | Ronnie A Jeffrey (CTO) |
| Project delivery, operations, and `07-case-studies/` | John Jusvin J (COO) |
| Frontend/UX standards (`frontend-conventions.md`) and public case studies | Aswath S (Creative Director) |

---

## 2. How to Propose a Change

1. **Create a branch** from `main` using a descriptive name:
   - `docs/<short-topic>` for clarifications or typo fixes
   - `feat/<short-topic>` for new standards, templates, or checklists
   - `fix/<short-topic>` for correcting broken or overly restrictive rules
2. **Make focused edits:** Keep changes scoped to the specific standard or template you are improving.
3. **Update metadata:** Update the `Last Reviewed` date in the modified standard's header.
4. **Update `CHANGELOG.md`:** Add a concise entry under `[Unreleased]`.
5. **Open a Pull Request:**
   - Explain **why** the change is needed (cite real project friction or incidents when possible).
   - State what projects or teams are affected.
   - Request review from the relevant owner in the Governance table above (or follow the solo/Tier 2 self-review path in `01-engineering-handbook/README.md` when working alone on a small-work repo).

---

## 3. Document Conventions

### Standards (kebab-case filenames or section `README.md`)
Every standard must include a metadata block at the top:

```markdown
> **Owner:** [Role] | **Status:** Draft | **Last Reviewed:** YYYY-MM-DD
```

And follow this general structure (adapted to fit the topic):
1. **Purpose** — Why this standard exists.
2. **Scope** — Which projects and roles it applies to.
3. **Standards** — Mandatory rules (`MUST` / `MUST NOT`).
4. **Recommended Practices** — Encouraged patterns (`SHOULD`).
5. **Avoid** — Common mistakes and anti-patterns.
6. **Verification** — How reviewers check compliance.
7. **Exceptions** — How to request and document justified deviations.

### Templates (uppercase filenames, e.g., `PRD.md`)
Templates are copied into product repositories. Every template must include:
- A **Document Information** block (`Project`, `Author`, `Status`, `Last Updated`).
- Clear **Purpose & When to Use** guidance.
- **Instructions** for completing the document.
- Fillable sections and a concise **Example** where helpful.
- Technology-neutral wording unless the template is explicitly stack-specific.

---

## 4. Requesting Exceptions in Projects

Standards are designed for the 90% case. If a project has a valid technical reason to deviate from a mandatory rule:
1. Document the exception, rationale, and mitigation in an **ADR** (`ADR.md`) or in the **PR description**.
2. Get sign-off from **John Jusvin J (COO)** and the relevant area owner from the Governance table above (or **Ronnie A Jeffrey (CTO)** / **Rahul Balaskandan (CEO)** for cross-cutting exceptions).
3. If the same exception comes up repeatedly, open a PR in REOS to revise the standard.

---

## 5. Versioning Policy

REOS uses Semantic Versioning (`MAJOR.MINOR.PATCH`) via Git tags:
- **PATCH (`v1.0.x`):** Clarifications, typo fixes, and non-breaking improvements to examples.
- **MINOR (`v1.x.0`):** New templates, checklists, or backward-compatible standard additions.
- **MAJOR (`vx.0.0`):** Breaking changes to mandatory standards or repository structure.
