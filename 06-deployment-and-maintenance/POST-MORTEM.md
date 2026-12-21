# Incident Post-Mortem

> **Purpose & When to Use:** Copy this template into your product repository (e.g., `docs/post-mortems/INC-001.md`) within 48 hours of any customer-impacting production incident or near-miss. Keep the tone **blameless**—focus on systems, safeguards, and processes, not individuals.

## Document Information
- **Project:** [Project Name]
- **Incident ID:** [e.g., INC-2026-001]
- **Severity:** SEV-1 (Critical Outage) | SEV-2 (Degraded) | SEV-3 (Minor)
- **Author:** [Name / Role]
- **Status:** Draft | Reviewed | Closed
- **Incident Date:** YYYY-MM-DD

---

## 1. Executive Summary
*2–3 sentences: what happened, who was affected, how long it lasted, and how it was resolved.*

[...]

---

## 2. Customer & Business Impact
- **Duration:** [e.g., 28 minutes (14:02 UTC – 14:30 UTC)]
- **Affected Users / Systems:** [e.g., ~15% of API requests returned 502]
- **Data Loss:** [None / Details]

---

## 3. Timeline (UTC)

| Time (UTC) | Event |
| :--- | :--- |
| 14:02 | [Deployment v1.4.2 completed] |
| 14:05 | [Alert fired: 5xx rate > 5%] |
| 14:12 | [Rollback to v1.4.1 initiated] |
| 14:30 | [Error rate returned to baseline; incident resolved] |

---

## 4. Root Cause & Contributing Factors
- **Root Cause:** [What directly triggered the failure]
- **Contributing Factors:** [Why wasn't it caught earlier? e.g., missing staging load test, missing alert]

---

## 5. What Went Well / What Could Be Improved
- **Went Well:** [e.g., Alert fired within 3 minutes; rollback runbook worked cleanly]
- **Needs Improvement:** [e.g., Migration check did not verify timeout behavior]

---

## 6. Preventive Action Items

| Action | Owner | Priority | Target Date | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| [Add integration test for empty payload edge case] | [...] | High | YYYY-MM-DD | [#123] |

---

## Example (Illustrative Snippet)

> **Summary:** Release `v1.4.2` introduced an unindexed query on `audit_logs`, saturating DB connections for 22 minutes. Rolling back to `v1.4.1` restored service.  
> **Preventive Action:** Added `EXPLAIN ANALYZE` review to `database-conventions.md` PR checks and set a 5s statement timeout on API DB connections.
