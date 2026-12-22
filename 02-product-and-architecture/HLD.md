# High-Level Design (HLD)

> **Purpose & When to Use:** Copy this template into your product repository (e.g., `docs/HLD.md`) after the PRD is drafted and before major implementation begins. Use it to align on system boundaries, components, data flow, and technology choices.

## Document Information
- **Project:** [Project Name]
- **Author:** [Name / Role]
- **Version:** 0.1.0
- **Status:** Draft | In Review | Approved | Deprecated
- **Last Updated:** YYYY-MM-DD
- **Related PRD:** [Link to PRD.md]

---

## Instructions for Completing This Template
1. Focus on system-level architecture and boundaries—do not duplicate low-level class or function code here.
2. Include at least one clear architecture or data-flow diagram (Mermaid or image).
3. Record significant technology trade-offs in separate ADRs (`ADR.md`) and link them here.
4. Remove these instructions before finalizing the document.

---

## 1. Purpose & Context
*Brief summary of what this system does, its business drivers, and key architectural constraints (budget, latency, compliance, team skills).*

- **Summary:** [...]
- **Key Constraints:** [...]

---

## 2. System Architecture & Components

```mermaid
flowchart LR
    Client["Web / API Client"] --> Gateway["API Layer"]
    Gateway --> Service["Core Service"]
    Service --> DB[("Primary Database")]
    Service --> External["External Provider / LLM"]
```

| Component | Responsibility | Technology Choice | Owner |
| :--- | :--- | :--- | :--- |
| [e.g., API Layer] | [Auth, rate limiting, request routing] | [e.g., REST / GraphQL service] | [...] |
| [e.g., Worker] | [Async job processing] | [...] | [...] |
| [e.g., Primary DB] | [Transactional state] | [...] | [...] |

---

## 3. Data Flow
*Walk through the primary end-to-end flows (e.g., happy path, async processing, failure path).*

1. **Primary Flow ([Flow Name]):**
   - Step 1: [...]
   - Step 2: [...]
2. **Async / Background Flow (if applicable):**
   - [...]

---

## 4. External Integrations

| Integration | Purpose | Protocol / Auth | Failure / Fallback Behavior |
| :--- | :--- | :--- | :--- |
| [e.g., Payment Gateway] | [Process charges] | [HTTPS + Webhook HMAC] | [Retry with exponential backoff; dead-letter queue] |

---

## 5. Security, Scalability & Reliability

- **Authentication & Authorization:** [How users/services authenticate and how permissions are enforced]
- **Data Protection:** [Encryption at rest/in transit, PII handling, retention]
- **Scaling Strategy:** [Stateless horizontal scaling, caching, read replicas, queues]
- **Failure Modes & Resilience:** [Timeouts, circuit breakers, graceful degradation, backups]

---

## 6. Related Decisions (ADRs)

- [ADR-001: Choice of primary database](./ADR.md)
- [ADR-002: Synchronous vs. asynchronous job execution](./ADR.md)

---

## 7. Open Questions & Risks

- [ ] [Open question 1]
- **Risk:** [...] → **Mitigation:** [...]

---

## 8. Approval

| Role | Name | Status | Date |
| :--- | :--- | :--- | :--- |
| Engineering Lead | [...] | Pending | YYYY-MM-DD |
| Engineering Lead / AI Lead (if applicable) | [...] | Pending | YYYY-MM-DD |

---

## Example (Illustrative Snippet)

> **Primary Flow (Invoice Extraction):** User uploads PDF via `POST /v1/invoices` → API stores file in Object Storage, creates a `pending` row in PostgreSQL, and enqueues a job → Worker extracts structured fields via LLM (30s timeout, JSON schema enforced), saves confidence score, and updates status to `ready_for_review`.

