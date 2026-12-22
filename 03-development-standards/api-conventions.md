# API Conventions

> **Owner:** Engineering Lead | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Ensure all HTTP APIs built at Reditus Labs are consistent, predictable, versioned, and safe for internal and external consumers.

## 2. Scope
Applies to all REST/HTTP APIs and service-to-service endpoints.

## 3. Standards
- **URL & Naming:**
  - Use plural nouns in `kebab-case` for resource paths (e.g., `/v1/work-orders`, `/v1/users/{id}`).
  - Use HTTP methods semantically (`GET` read, `POST` create/action, `PUT` full replace, `PATCH` partial update, `DELETE` remove).
- **Versioning:** Public and cross-service APIs **MUST** be explicitly versioned in the URL path (`/v1/...`). Breaking changes require a new major version (`/v2/...`).
- **Standard Error Envelope:** All non-2xx responses **MUST** return a consistent JSON structure with `error.code`, `error.message`, optional `error.details`, and `error.request_id` (see `API-SPEC.md`).
- **Input Validation:** All request bodies, path params, and query params **MUST** be validated with strict schemas, returning `400` or `422` on invalid input.
- **Pagination:** List endpoints **MUST** be paginated (`limit` with a hard max cap, e.g., 100) and **MUST NOT** return unbounded result sets.
- **Idempotency & Rate Limiting:** Mutating endpoints that handle payments, webhooks, or external side effects **MUST** support idempotency keys. Public endpoints **MUST** enforce rate limiting.
- **Timeouts & Status Codes:** Use standard HTTP status codes (`200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`, `503`). Never return `200 OK` with an error payload.

## 4. Recommended Practices
- Use `camelCase` or `snake_case` consistently across all JSON fields within a service (match the project's primary language/ecosystem and document it in `API-SPEC.md`).
- Format all timestamps in ISO-8601 UTC (`2026-12-21T06:48:00Z`).
- Include a `X-Request-ID` header in every response for log correlation.
- Maintain an `API-SPEC.md` or auto-generated OpenAPI spec alongside the code.

## 5. Avoid
- Verbs in resource URLs (e.g., `/getUsers`, `/createOrder`)—except for clear RPC-style actions on a resource (`/v1/orders/{id}/cancel`).
- Exposing raw database IDs/internal stack traces in error responses.
- Returning inconsistent response shapes for the same endpoint.

## 6. Verification
- Reviewers check `API-SPEC.md` alignment, status codes, pagination caps, and error envelopes on API PRs.
- Integration tests assert both happy-path schemas and `400`/`401`/`403`/`404` error envelopes.

## 7. Exceptions
GraphQL or gRPC services may deviate from REST URL/status conventions when justified in an ADR (`ADR.md`), while still adhering to auth, validation, pagination, and error-handling standards.
