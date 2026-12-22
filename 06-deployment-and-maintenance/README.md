# Deployment & Maintenance Standards

> **Owner:** Engineering Lead | **Version:** 1.0.0 | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Ensure every Reditus Labs system is deployed predictably, monitored in production, recoverable during incidents, and maintainable after handover.

## 2. Scope
Applies to all deployed applications, APIs, background workers, data pipelines, and AI services.

## 3. Standards

### Environment Separation
- Tier 1 projects **MUST** maintain isolated **Development**, **Staging**, and **Production** environments with separate databases, credentials, and third-party API keys. Static sites and Tier 2 projects without custom backends or customer PII may use preview deployments plus Production.
- Production data **MUST NOT** be copied directly into local development environments without anonymization.

### Deployment & Rollback
- Every project **MUST** maintain an up-to-date `DEPLOYMENT.md` runbook before its first staging or production release.
- Deployments **MUST** be automated via CI/CD or repeatable scripts—manual ad-hoc edits on production servers are prohibited.
- Every deployment **MUST** have a documented, tested rollback path (reverting application version and handling schema state).
- Every Tier 1 backend/API service **MUST** expose a health/readiness endpoint (`/health` or `/ready`) verified after deployment (not required for static sites).

### Monitoring & Logging
- Applications **MUST** emit structured logs (JSON) with timestamps, log levels, service name, and correlation/request IDs.
- Production services **MUST** have active alerting for elevated error rates (5xx), high latency, failed background jobs, and resource exhaustion.

### Incident Response
- When a production incident occurs:
  1. **Mitigate first** (rollback, disable feature flag, or failover) before deep-diving into root cause.
  2. **Communicate** status updates in the designated incident channel.
  3. **Write a blameless post-mortem** within 48 hours for customer-impacting incidents or near-misses, capturing root cause and preventive actions.

### Technical Handover
- Transitioning ownership or concluding active build **MUST** include a completed `HANDOVER.md` and a live walkthrough with the receiving owner.

## 4. Recommended Practices
- Use Infrastructure as Code (Terraform, Pulumi, CloudFormation) for reproducible cloud resources.
- Use feature flags to decouple code deployment from feature activation.
- Configure automated daily database backups with periodic restore drills.

## 5. Avoid
- Deploying to production on Fridays or right before holidays without confirming engineer availability for rollback.
- Storing application state on ephemeral local container filesystems.
- Leaving alerts unacknowledged or noisy alerts un-tuned ("alert fatigue").

## 6. Verification
- Engineering Lead verifies environment isolation, health checks (where applicable), logging, and `DEPLOYMENT.md` before production go-live (`release-checklist.md`).
- Receiving owner signs off on `HANDOVER.md` during project transition.

## 7. Exceptions
Single-environment prototypes or internal hackathons may skip Staging isolation only if they hold zero customer data and are explicitly marked non-production by the Engineering Lead.

## 8. Documents in This Section

| Document | Type | Purpose |
| :--- | :--- | :--- |
| [DEPLOYMENT.md](./DEPLOYMENT.md) | Template | Environments, secrets inventory, deploy steps, smoke tests, and rollback |
| [HANDOVER.md](./HANDOVER.md) | Template | Setup, architecture walkthrough, operations, known issues, and sign-off |
| [POST-MORTEM.md](./POST-MORTEM.md) | Template | 48-hour blameless incident post-mortem and preventive actions |
