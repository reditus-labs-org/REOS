# Security Checklist

> **Owner:** Engineering Lead | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

**When to Use:** Complete before initial production launch, major architecture/auth changes, or handling new sensitive data types.

---

## 1. Authentication & Access Control
- [ ] Authentication is enforced on all non-public routes; session/token expiration is configured.
- [ ] Authorization (RBAC / tenant isolation) is verified server-side on every resource read and write.
- [ ] Rate limiting is active on auth endpoints (login, password reset, OTP) and public APIs.

## 2. Input Validation & Injection Defense
- [ ] All HTTP, webhook, file upload, and LLM tool inputs are validated against strict schemas.
- [ ] SQL/NoSQL queries are parameterized; HTML/markdown outputs are sanitized against XSS.
- [ ] File uploads validate MIME type, file size limits, and sanitize filenames.

## 3. Secrets & Data Protection
- [ ] Zero secrets, API keys, or private keys in Git history or source files.
- [ ] Secrets are stored in a managed secrets manager / encrypted environment config.
- [ ] TLS (HTTPS) is enforced for all external and internal service-to-service traffic.
- [ ] Sensitive PII is encrypted at rest and masked/redacted in logs and error responses.

## 4. AI & Agent Security (If Applicable)
- [ ] Retrieved RAG context is filtered by user/tenant permissions *before* LLM prompting.
- [ ] System instructions and untrusted user/retrieved content are clearly delimited.
- [ ] Agent tools follow least privilege; destructive or external-facing actions require HITL approval.
- [ ] PII is redacted before external LLM calls unless covered by an approved zero-retention agreement.

## 5. Dependencies & Infrastructure
- [ ] Dependency lockfiles are committed and vulnerability scans show zero unmitigated Critical/High CVEs.
- [ ] CORS is restricted to explicit allowed origins (no `*` with credentials).
- [ ] Admin/internal endpoints and database ports are not exposed to the public internet.
