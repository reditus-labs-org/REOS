# REOS Glossary

Definitions for gating terms used across Reditus Engineering OS standards and checklists.

| Term | Definition | Where Used |
| :--- | :--- | :--- |
| **Major release** | A release that introduces new user-facing features, breaking API/schema changes, auth/permission changes, AI prompt/model changes, or production infrastructure changes. Routine copy, styling, or dependency patch updates are minor releases. | `05-quality-and-security/README.md`, `05-quality-and-security/TEST-PLAN.md` |
| **Critical user journey** | An end-to-end flow whose failure blocks core business value, revenue, or security (e.g., signup/login, checkout/billing, primary form submission, core AI workflow). | `05-quality-and-security/README.md` |
| **High-impact action** | An irreversible or externally visible action with material blast radius (e.g., deleting customer data, executing payments, deploying to production, or sending unapproved external messages). | `04-ai-engineering/agent-engineering.md` |
| **Significant decision** | An architectural, vendor, hosting, CMS, auth, payment, or data-model choice that is expensive or risky to reverse once implemented. | `02-product-and-architecture/ADR.md` |
| **Critical / High bug** | **Critical:** system down, data loss, or active security/PII exposure with no workaround. **High:** major feature or critical user journey broken with no acceptable workaround. | `05-quality-and-security/TEST-PLAN.md` |
