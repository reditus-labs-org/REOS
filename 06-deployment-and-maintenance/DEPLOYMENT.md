# Deployment & Rollback Runbook

> **Purpose & When to Use:** Copy this template into your product repository (e.g., `docs/DEPLOYMENT.md`) before the first staging or production deployment. Keep it up to date so any authorized engineer can deploy, verify, and roll back the system safely.

## Document Information
- **Project:** [Project Name]
- **Author:** [Name / Role]
- **Version:** 0.1.0
- **Status:** Draft | Active | Deprecated
- **Last Updated:** YYYY-MM-DD

---

## Instructions for Completing This Template
1. Never put actual secrets, tokens, or passwords in this file—reference secret manager keys only.
2. Make deployment and rollback commands copy-pasteable or link directly to CI/CD workflows.
3. Verify the rollback procedure on staging before relying on it in production.

---

## 1. Environments

| Environment | URL / Endpoint | Purpose | Branch / Trigger | Hosting / Infra |
| :--- | :--- | :--- | :--- | :--- |
| Development | `http://localhost:...` | Local dev | Local | Docker / Local |
| Staging | `https://staging...` | Pre-prod QA & validation | `main` (auto or manual) | [e.g., Cloud Run / ECS / K8s] |
| Production | `https://app...` | Live traffic | Release tag `v*` + approval | [...] |

---

## 2. Configuration & Secrets

| Variable / Secret Name | Required | Description | Where Stored |
| :--- | :--- | :--- | :--- |
| `DATABASE_URL` | Yes | Primary DB connection string | [e.g., AWS Secrets Manager / Vault] |
| `API_SIGNING_KEY` | Yes | JWT / webhook signing secret | [...] |
| `LOG_LEVEL` | No | Default `INFO` | Environment config |

---

## 3. Pre-Deployment Checklist
- [ ] `release-checklist.md` completed and approved.
- [ ] Database migrations reviewed for backward compatibility.
- [ ] Database backup / snapshot verified prior to destructive or schema-altering changes.

---

## 4. Deployment Procedure

1. **Run Database Migrations (if applicable):**
   ```bash
   # Example: replace with project-specific command
   [migration command]
   ```
2. **Deploy Application:**
   - [Trigger CI/CD workflow or run deployment command]
3. **Post-Deployment Smoke Tests:**
   - [ ] Health check endpoint (`/health` or `/ready`) returns `200 OK`.
   - [ ] Core user flow verified in target environment.
   - [ ] Error rates and latency normal in monitoring dashboard for 15 minutes.

---

## 5. Rollback Procedure
*Execute immediately if smoke tests fail, error rate spikes, or critical functionality regresses.*

1. **Revert Application:**
   - [e.g., Re-deploy previous known-good tag/image `vX.Y.Z` via CI/CD or CLI]
2. **Handle Database State (if migration ran):**
   - [If backward-compatible, leave schema as-is; otherwise run verified down-migration or restore snapshot]
3. **Verify & Communicate:**
   - [ ] Confirm health check and core flow pass.
   - [ ] Notify team in incident/release channel and open a post-mortem if production was impacted.

---

## Example (Illustrative Snippet)

> **Smoke Test:** `curl -fsS https://app.example.com/health` returns `{"status":"ok","version":"1.2.0"}`.  
> **Rollback:** Trigger GitHub Actions `deploy.yml` with `image_tag=v1.1.9`; if migration `0012` ran, no down-migration is required because `0012` only added a nullable column.

