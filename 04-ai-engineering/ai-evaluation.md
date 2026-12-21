# AI Evaluation & Reliability Standards

> **Owner:** AI Lead | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Ensure AI features are measured objectively before release and monitored continuously in production for quality, latency, and cost.

## 2. Scope
Applies to all LLM, RAG, and agentic systems shipped by Reditus Labs.

## 3. Standards
- **Evaluation Dataset:** Every production AI feature **MUST** maintain a versioned evaluation dataset (minimum 20–50 representative test cases covering happy paths, edge cases, and adversarial/injection inputs).
- **Pre-Release Eval Gate:** Changes to prompts, models, chunking, or agent tools **MUST** be evaluated against the dataset before merging or releasing, and **MUST** meet defined accuracy/groundedness thresholds.
- **Telemetry & Logging:** Every production AI request **MUST** log (without exposing raw PII):
  - Model & prompt version
  - End-to-end latency & time-to-first-token (if streaming)
  - Input/output token counts and estimated cost
  - Success/failure/fallback status
- **Cost & Rate Guardrails:** Production AI services **MUST** enforce per-user or per-tenant rate limits and monthly spend alerts.
- **Fallback Behavior:** Systems **MUST** degrade gracefully when the LLM provider is unavailable or exceeds latency budgets (e.g., secondary model fallback, cached response, or clear user-facing retry message).

## 4. Recommended Practices
- Combine deterministic checks (JSON validity, regex/exact match, tool-call correctness) with LLM-as-a-judge or human review for open-ended quality.
- Capture real production failures (anonymized) and add them to the regression eval dataset.
- Track cost per successful task (not just cost per token) to spot inefficient retry loops.

## 5. Avoid
- "Vibe-based" prompt engineering (shipping prompt tweaks after testing 2 manual examples).
- Silently upgrading underlying model versions in production without re-running evals.
- Logging full unredacted user prompts/documents in plaintext analytics dashboards.

## 6. Verification
- Eval results (pass rate, latency p95, average cost/run) are attached to PRs that modify prompts, models, or retrieval pipelines.
- Production dashboards track latency, error rate, and daily token spend.

## 7. Exceptions
Early-stage internal demos may start with a smaller manual eval checklist, provided a full eval dataset is created before external user rollout.
