# Case Studies Guide

> **Owner:** Engineering Lead | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Capture a complete, structured record of every product and frontend engagement Reditus Labs ships—documenting the problem, architecture, design decisions, execution, metrics, and handover in one place.

## 2. Scope
Applies to all shipped products, client engagements, and standalone frontend builds.

## 3. Which Template to Use

| Template | When to Use |
| :--- | :--- |
| **`PRODUCT-CASE-STUDY.md`** | Full end-to-end products (discovery, PRD, UX, backend/data, security, deployment, metrics, handover). |
| **`FRONTEND-CASE-STUDY.md`** | Frontend-focused builds, web apps, dashboards, or UI/UX modernization engagements. |
| **`SEO-CASE-STUDY.md`** | Public, SEO-optimized case studies for publishing on the Reditus Labs website. |

## 4. Standards
- Every shipped product **SHOULD** have a completed case study stored in its repository (e.g., `docs/CASE-STUDY.md`) or in the company's internal case-study archive before final handover.
- Case studies **MUST NOT** expose client secrets, internal credentials, or confidential PII if shared outside the project team.
- Metrics and outcomes **MUST** cite real baselines and measured results (never fabricated numbers).

## 5. Recommended Practices
- Fill in the discovery, architecture, and design sections *during* the build, and finalize metrics, retrospective, and handover at launch.
- Link to existing ADRs, API specs, and test plans where relevant rather than duplicating raw payloads.

## 6. Verification
- Project Lead / Engineering Lead reviews the completed case study as part of project handover (`HANDOVER.md`).
