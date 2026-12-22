# REOS Delivery Tiers (Tier 1 vs. Tier 2)

> **Owner:** Ronnie A Jeffrey (CTO) | **Status:** Active | **Last Reviewed:** 2026-12-22

## 1. Purpose
Right-size REOS process requirements so small, fast engagements (like marketing sites and static frontends) are not blocked by full-stack enterprise ceremony, while keeping every safety and security rule non-negotiable.

---

## 2. Tier Classification Trigger

A project qualifies for **Tier 2 (Small-Work Track)** when **all three** are true:
1. **Timeline:** Under 4 weeks end-to-end.
2. **Backend:** No custom backend service or custom database.
3. **Data:** No customer PII stored or processed.

If **any** of the above is false (e.g., custom backend, database, auth, payments, AI/RAG pipeline, or customer PII), the project is **Tier 1 (Full Product Track)**.

---

## 3. Required Artifacts by Tier

| Lifecycle Stage | Tier 1 (Full Product) | Tier 2 (Small-Work Track) |
| :--- | :--- | :--- |
| **Kickoff / Scope** | Full `PRD.md` + `HLD.md` | **One-page `PRD.md`** (Sections 1, 3, 6, and 8 only: Problem, Scope, Acceptance Criteria, Approval) |
| **Decisions** | `ADR.md` for all significant decisions | **One `ADR.md` only** if a choice is expensive to reverse (hosting, CMS, payments, auth) |
| **Contracts** | `API-SPEC.md`, `DATABASE-SCHEMA.md` | Not required |
| **Testing** | `TEST-PLAN.md` (for major releases) + automated tests | No separate `TEST-PLAN.md`; PRD acceptance criteria serve as exit criteria |
| **Deployment & Handover** | `DEPLOYMENT.md` + full `HANDOVER.md` + 3 environments + `/health` | **`HANDOVER.md`** (Sections 1, 2, 4, 5, 6 [Access Checklist], and 7 [Sign-Off] + 10-line deploy & rollback steps inside handover); preview + Production |
| **Case Study** | **MUST** complete `PRODUCT-CASE-STUDY.md` (or `FRONTEND-CASE-STUDY.md`) | **SHOULD** complete `SEO-CASE-STUDY.md` (or `FRONTEND-CASE-STUDY.md`) |
| **PR Review** | 1 human approval | Solo self-review allowed against `development-checklist.md` when working alone |

---

## 4. Non-Negotiable Safety Rules (Both Tiers)

Tier 2 reduces **process** overhead, **never** safety or security controls. Both tiers **MUST** follow:
- **No secrets in Git** (`security-checklist.md`, `.env.example`, `.gitignore`)
- **Parameterized queries** (where any DB/query exists)
- **Tenant/auth filtering in retrieval & endpoints** (where applicable)
- **Human confirmation (HITL)** on irreversible or unapproved high-impact agent actions
- **Dependency lockfiles** and CI vulnerability/link checks
