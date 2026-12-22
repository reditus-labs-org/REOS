# AI Engineering Standards

> **Owner:** Ronnie A Jeffrey (CTO) | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Ensure LLM, RAG, and agentic systems built at Reditus Labs are grounded, permission-safe, evaluated objectively, and protected by cost and latency guardrails.

## 2. Documents in This Section

| Document | Type | Purpose |
| :--- | :--- | :--- |
| [llm-rag-guidelines.md](./llm-rag-guidelines.md) | Standard | Prompt versioning, structured outputs, RAG grounding/tenant filtering, PII & provider tiers |
| [agent-engineering.md](./agent-engineering.md) | Standard | Least-privilege tool permissions, HITL gates, loop/budget caps, and trace logging |
| [ai-evaluation.md](./ai-evaluation.md) | Standard | Offline eval datasets, pre-release gates, telemetry, cost guardrails, and fallbacks |

## 3. Standards & How to Use
- Review `llm-rag-guidelines.md` before designing any prompt or retrieval pipeline.
- Apply `agent-engineering.md` whenever an LLM can call tools or execute multi-step loops.
- Require passing `ai-evaluation.md` checks before shipping prompt, model, or retrieval changes to production.

## 4. Avoid
- Shipping unversioned prompts, unvalidated LLM JSON outputs, or unbounded agent loops.
- Passing unauthorized tenant chunks or unredacted sensitive PII to external LLM providers.

## 5. Verification
- Reviewers check prompt versioning, tenant filtering, HITL/budget caps, and attached eval results on every AI PR.

## 6. Exceptions
Internal R&D prototypes without customer data may relax eval dataset and fallback requirements when explicitly marked non-production (see individual standards for details).
