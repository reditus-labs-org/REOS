# LLM & RAG Guidelines

> **Owner:** AI Lead | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Ensure LLM and Retrieval-Augmented Generation (RAG) features built at Reditus Labs are grounded, secure against prompt injection, cost-controlled, and maintainable.

## 2. Scope
Applies to all projects using foundation models, embeddings, or vector retrieval pipelines.

## 3. Standards
- **Prompt Management:** Prompts **MUST** be stored as versioned files or templates in the repository (never buried in ad-hoc string concatenation inside business logic) with clear input variables.
- **Structured Outputs:** Machine-consumed LLM responses **MUST** use structured output / JSON schema enforcement and **MUST** be validated at runtime before downstream use.
- **RAG Grounding & Citations:**
  - Retrieved context **MUST** be clearly delimited from system instructions and user input.
  - RAG systems **MUST** cite source document IDs/chunks when making factual claims and **MUST** instruct the model to say "I don't know" when context is insufficient.
- **Access Control in Retrieval:** Vector/document retrieval **MUST** filter results by the authenticated user's/tenant's permissions *before* passing context to the LLM (never rely on the prompt to hide unauthorized chunks).
- **PII & Data Privacy:** Sensitive PII **MUST** be redacted or excluded before sending payloads to external LLM providers unless an approved enterprise zero-data-retention agreement is in place.

| Data Classification | Approved Inference Tier | Notes |
| :--- | :--- | :--- |
| Public / Synthetic | Any approved provider API | Standard rate/cost limits apply |
| Internal / Business | Enterprise API with Zero-Data-Retention (ZDR) | No training on prompts/outputs |
| Regulated / Sensitive PII | Self-hosted / VPC-isolated or ZDR + PII redaction | Requires Engineering & AI Lead sign-off |
- **Timeouts, Retries & Fallbacks:** Every LLM API call **MUST** have an explicit timeout, bounded retries with exponential backoff for transient errors (`429`, `5xx`), and a graceful fallback response.

## 4. Recommended Practices
- Separate retrieval quality testing (recall@k) from generation quality testing.
- Use hybrid search (semantic + keyword/BM25) when exact IDs, codes, or domain terms matter.
- Route simple classification or extraction tasks to smaller, faster models; reserve frontier models for complex reasoning.
- Include metadata (`source`, `updated_at`, `tenant_id`, `chunk_index`) on every indexed chunk.

## 5. Avoid
- Unbounded context stuffing (exceeding context limits or degrading signal-to-noise).
- Hardcoding model names across 20 files—centralize model configuration.
- Trusting raw LLM output to construct SQL queries, shell commands, or HTML without sanitization.

## 6. Verification
- Reviewers check prompt versioning, schema validation, tenant filtering in retrieval, and timeout/fallback handling on AI PRs.
- `ai-evaluation.md` thresholds must pass before prompt or retrieval changes ship to production.

## 7. Exceptions
Internal R&D prototypes without customer data may relax model-routing and fallback requirements when marked non-production.
