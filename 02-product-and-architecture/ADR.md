# Architecture Decision Record (ADR)

> **Purpose & When to Use:** Copy this template for every significant architectural, technology, or standards-exception decision (see [GLOSSARY.md](../GLOSSARY.md), e.g., `docs/adr/0001-choose-postgres.md`). ADRs are immutable once accepted—if a decision changes later, create a new ADR that supersedes the old one.

## Document Information
- **Project:** [Project Name]
- **Author:** [Name / Role]
- **ADR Number:** [e.g., ADR-001]
- **Status:** Proposed | Accepted | Deprecated | Superseded by [ADR-XXX]
- **Last Updated:** YYYY-MM-DD

---

## Instructions for Completing This Template
1. Keep each ADR focused on **one** decision.
2. Document at least two realistic options and explain why the chosen option won.
3. Be honest about trade-offs and negative consequences.
4. Remove these instructions before finalizing.

---

## 1. Context
*What problem, constraint, or requirement forces us to make a decision now?*

[...]

---

## 2. Options Considered

### Option A: [Name]
- **Pros:** [...]
- **Cons:** [...]

### Option B: [Name]
- **Pros:** [...]
- **Cons:** [...]

### Option C: Do Nothing / Defer (if applicable)
- **Pros:** [...]
- **Cons:** [...]

---

## 3. Decision
*State the chosen option clearly and concisely.*

We will adopt **[Option X]** because [key reasons].

---

## 4. Consequences

### Positive
- [...]

### Negative / Trade-offs
- [...]

### Follow-up Actions
- [ ] [Action item or migration step]

---

## Example (Illustrative Snippet)

> **Context:** Our document-processing service needs a queue for async PDF extraction jobs (5k–20k jobs/day) with retry support and dead-letter inspection.  
> **Options Considered:** Option A: Managed message queue; Option B: Database-backed job table.  
> **Decision:** Adopt Option B (Database-backed job table) for v1.0 because job volume is low, our primary relational DB is already managed, and it avoids operating a separate broker.  
> **Consequences:** Simpler deployment and transactions; if volume exceeds ~200 jobs/sec, we will migrate to a dedicated queue (tracked in follow-up).
