# Reditus Engineering OS (REOS)

> **REOS — The engineering standards and practices that guide how Reditus Labs builds, delivers and maintains software.**

---

## 1. What is REOS?

Reditus Engineering OS (REOS) is the central engineering reference for Reditus Labs. It defines how we plan, architect, develop, test, secure, deploy, and maintain software across all company projects.

REOS is deliberately practical, not an enterprise compliance framework. It gives teams clear rules, reusable project templates, and actionable checklists so engineers can ship consistent, reliable software without reinventing processes on every project.

---

## 2. Who Should Use It?

- **Engineers & AI Engineers:** To follow shared coding, API, database, and AI/agent standards, and to verify work against checklists.
- **Project & Technical Leads:** To structure product requirements, architecture decisions, test plans, and handovers.
- **DevOps & Security Reviewers:** To enforce deployment, secrets management, and release readiness gates.
- **New Joiners:** To quickly understand how Reditus Labs builds software without needing a verbal walkthrough of the entire process.

---

## 3. When Should Engineers Use It?

| Stage | Tier 1 (Full Product) | Tier 2 (Small-Work Track — see [TIERS.md](./TIERS.md)) |
| :--- | :--- | :--- |
| **Starting a project** | Copy `PRD.md`, `HLD.md`, and `ADR.md`; review `project-structure.md`. | Copy `PRD.md` (1-page variant: sections 1, 3, 6, 8) and `ADR.md` only if a choice is expensive to reverse. |
| **Designing APIs & data** | Follow `api-conventions.md` & `database-conventions.md`; copy `API-SPEC.md` & `DATABASE-SCHEMA.md`. | Not required (no custom backend or customer PII). |
| **Daily development & PRs** | Follow `01-engineering-handbook/`, `03-development-standards/`, `04-ai-engineering/`, and checklists. | Same safety rules (`development-checklist.md`); solo self-review allowed when working alone. |
| **Testing & release** | Copy `TEST-PLAN.md` (major releases) & `DEPLOYMENT.md`; complete `security-checklist.md` & `release-checklist.md`. | PRD acceptance criteria serve as exit criteria; complete `security-checklist.md` when auth/data/deps change. |
| **Handover, maintenance & case studies** | Complete `HANDOVER.md` and `PRODUCT-CASE-STUDY.md` (or `FRONTEND-CASE-STUDY.md`). | Complete `HANDOVER.md` (sections 1, 2, 4, 5 + inline deploy/rollback) and `SEO-CASE-STUDY.md` (or `FRONTEND-CASE-STUDY.md`). |

---

## 4. Mandatory Standards vs. Recommendations

REOS separates **non-negotiable rules** from **helpful guidance** and **copyable templates**:

- **Mandatory Standards (`Standards` sections):** Rules every project **must** follow. Deviations require an approved exception documented via ADR or PR.
- **Recommended Practices (`Recommended Practices` sections):** Proven patterns encouraged by Reditus Labs. Teams **should** adopt them unless there is a clear reason not to.
- **Templates (uppercase filenames, e.g., `PRD.md`):** Starting documents designed to be copied into a product repository and filled in for that specific project.
- **Checklists (`*-checklist.md`):** Practical verification gates used before merging code, releasing to production, or handing over a system.

---

## 5. How Should a Project Adopt REOS?

Keep this repository independent from individual product repositories. Existing projects must never break unexpectedly when central standards evolve.

1. **Pin a version:** Reference a specific REOS release tag (e.g., `v1.0.1`) rather than tracking `main` blindly.
2. **Copy templates:** Copy the needed uppercase template files (e.g., `PRD.md`, `HANDOVER.md`) into your product repository (e.g., under `docs/`) and tailor them to your project.
3. **Reference standards:** Link to the pinned REOS version in your project's `README.md` (e.g., `REOS Baseline: v1.0.1`) and use the checklists during PR reviews and releases.
4. **Upgrade deliberately:** When a new REOS release is published, review [CHANGELOG.md](./CHANGELOG.md) and adopt updates at a planned point in your project cycle.

---

## 6. Repository Structure

```text
REOS/
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md           # Standard PR checklist and links
│   └── workflows/
│       └── docs-check.yml                 # CI workflow for relative Markdown links
├── README.md                              # Overview, adoption guide, and navigation
├── CONTRIBUTING.md                        # How to propose changes and governance rules
├── CHANGELOG.md                           # Version history and release notes
├── LICENSE                                # Proprietary Reditus Labs license
├── SECURITY.md                            # Vulnerability reporting policy
├── TIERS.md                               # Tier 1 vs. Tier 2 (small-work track) criteria
├── GLOSSARY.md                            # Definitions for release, bug, and decision gates
│
├── 01-engineering-handbook/
│   └── README.md                          # Git workflow, branching, commits, PRs, code review
│
├── 02-product-and-architecture/
│   ├── README.md                          # Guide: Product & architecture templates overview
│   ├── PRD.md                             # Template: Product Requirements Document
│   ├── HLD.md                             # Template: High-Level Design
│   └── ADR.md                             # Template: Architecture Decision Record
│
├── 03-development-standards/
│   ├── README.md                          # Guide: Development standards & templates overview
│   ├── coding-standards.md                # Standard: Code quality, naming, error handling
│   ├── frontend-conventions.md            # Standard: Web UI, accessibility & client safety
│   ├── project-structure.md               # Standard: Repository & module layout
│   ├── api-conventions.md                 # Standard: REST/API design & contracts
│   ├── database-conventions.md            # Standard: Schema, migrations, indexing
│   ├── API-SPEC.md                        # Template: API specification
│   └── DATABASE-SCHEMA.md                 # Template: Database schema & migrations
│
├── 04-ai-engineering/
│   ├── README.md                          # Guide: AI engineering standards overview
│   ├── llm-rag-guidelines.md              # Standard: LLM & RAG architecture and safety
│   ├── agent-engineering.md               # Standard: Agent workflows & tool permissions
│   └── ai-evaluation.md                   # Standard: Evals, reliability, cost & latency
│
├── 05-quality-and-security/
│   ├── README.md                          # Standard: Testing, security & release readiness
│   ├── TEST-PLAN.md                       # Template: Project test plan
│   ├── development-checklist.md           # Checklist: Pre-PR developer self-check
│   ├── code-review-checklist.md           # Checklist: Reviewer verification
│   ├── security-checklist.md              # Checklist: Security & secrets verification
│   └── release-checklist.md               # Checklist: Production release gate
│
├── 06-deployment-and-maintenance/
│   ├── README.md                          # Standard: Environments, monitoring & incidents
│   ├── DEPLOYMENT.md                      # Template: Deployment & rollback runbook
│   ├── HANDOVER.md                        # Template: Technical handover & maintenance
│   └── POST-MORTEM.md                     # Template: Blameless incident post-mortem
│
└── 07-case-studies/
    ├── README.md                          # Guide: When & how to write shipped product case studies
    ├── PRODUCT-CASE-STUDY.md              # Template: Full end-to-end shipped product case study
    ├── FRONTEND-CASE-STUDY.md             # Template: Frontend & UI engagement case study
    └── SEO-CASE-STUDY.md                  # Template: Public SEO-optimized website case study
```

---

## 7. Governance

| Responsibility | Owner |
| :--- | :--- |
| Overall direction and final approval | Rahul Balaskandan (CEO) |
| Engineering, architecture, AI, security, and deployment standards | Ronnie A Jeffrey (CTO) |
| Project delivery, operations, and adoption | John Jusvin J (COO) |
| Frontend, UX, and brand/case-study direction | Aswath S (Creative Director) |
| Improvements and suggestions | Entire team |

---

## 8. Proposing Changes

No one should silently alter a company-wide standard. All updates to REOS go through Pull Requests reviewed by the relevant owner in Section 7 (see [CONTRIBUTING.md](./CONTRIBUTING.md) for the exact workflow and solo Tier 2 path).

---

## 9. License

This repository is proprietary and confidential to Reditus Labs. See [LICENSE](./LICENSE) for full terms.
