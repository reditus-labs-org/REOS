# API Specification

> **Purpose & When to Use:** Copy this template into your product repository (e.g., `docs/API-SPEC.md`) when designing or modifying service endpoints. Complete it alongside `HLD.md` before building client integrations so frontend, backend, and QA share an explicit contract.

## Document Information
- **Project:** [Project Name]
- **Author:** [Name / Role]
- **Version:** 0.1.0
- **Status:** Draft | In Review | Approved | Deprecated
- **Last Updated:** YYYY-MM-DD
- **Base URL / Versioning:** [e.g., `https://api.example.com/v1`]

---

## Instructions for Completing This Template
1. Align endpoint naming, pagination, and error formats with `03-development-standards/api-conventions.md`.
2. Document authentication, rate limits, and idempotency expectations up front.
3. Include realistic request and response JSON payloads for each endpoint.
4. If the project generates OpenAPI/Swagger specs from code, link the spec file here and use this template for design review before implementation.

---

## 1. Overview & Authentication

- **Auth Mechanism:** [e.g., Bearer JWT / API Key / OAuth2]
- **Content-Type:** `application/json; charset=utf-8`
- **Rate Limiting:** [e.g., 100 requests/min per API key; returns `429 Too Many Requests`]
- **Pagination Convention:** [e.g., Cursor-based (`cursor`, `limit`) or Offset (`page`, `page_size`)]

---

## 2. Standard Error Format
*All non-2xx responses must follow a consistent envelope.*

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable summary of what failed.",
    "details": [
      { "field": "email", "issue": "must be a valid email address" }
    ],
    "request_id": "req_01HZX..."
  }
}
```

| HTTP Status | Error Code | Meaning |
| :--- | :--- | :--- |
| `400` | `VALIDATION_ERROR` | Invalid request syntax or parameters |
| `401` | `UNAUTHORIZED` | Missing or invalid credentials |
| `403` | `FORBIDDEN` | Authenticated user lacks permission |
| `404` | `NOT_FOUND` | Requested resource does not exist |
| `409` | `CONFLICT` | Resource state conflict (e.g., duplicate key) |
| `422` | `UNPROCESSABLE_ENTITY` | Well-formed request with semantic validation errors |
| `429` | `RATE_LIMITED` | Too many requests |
| `500` | `INTERNAL_ERROR` | Unexpected server error |

---

## 3. Endpoints

### Endpoint 1: `[METHOD] /resource`
- **Summary:** [What this endpoint does]
- **Auth / Permissions:** [Required role or scope]
- **Idempotency:** [Yes / No — e.g., requires `Idempotency-Key` header]

**Query / Path Parameters:**

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `limit` | query | integer | No | Max items to return (default 20, max 100) |

**Request Body:**
```json
{
  "name": "Example Item"
}
```

**Success Response (`200 OK` / `201 Created`):**
```json
{
  "id": "item_123",
  "name": "Example Item",
  "created_at": "2026-01-15T10:30:00Z"
}
```

**Error Responses:** `400 VALIDATION_ERROR`, `401 UNAUTHORIZED`, `409 CONFLICT`

---

## 4. Webhooks / Async Events (If Applicable)

| Event Name | Trigger | Payload Summary | Retry Policy |
| :--- | :--- | :--- | :--- |
| [e.g., `job.completed`] | [Background job finishes] | `{ "job_id": "...", "status": "completed" }` | [Exponential backoff up to 5 attempts] |

---

## 5. Changelog / Breaking Changes

| Version | Date | Change Summary |
| :--- | :--- | :--- |
| 0.1.0 | YYYY-MM-DD | Initial draft |

---

## Example (Illustrative Snippet)

> **`POST /v1/invoices` (`201 Created`):** Accepts `{ "file_url": "https://...", "vendor_id": "vnd_89" }` with `Idempotency-Key` header; returns `{ "id": "inv_402", "status": "pending", "created_at": "2026-12-21T06:00:00Z" }`. Missing `vendor_id` returns `400 VALIDATION_ERROR`.

