# Release Checklist

> **Owner:** Ronnie A Jeffrey (CTO) | **Status:** Active | **Last Reviewed:** 2026-12-21

**When to Use:** Complete as the final Go / No-Go gate before every production deployment.

---

## 1. Quality & Approvals
- [ ] All PRs in this release are reviewed, approved, and green in CI.
- [ ] Tier 1 major releases: `TEST-PLAN.md` exit criteria passed in Staging (Tier 2: PRD acceptance criteria verified).
- [ ] `security-checklist.md` verified for any auth, data, or dependency changes.
- [ ] For AI releases: offline evaluation thresholds (accuracy, latency, cost) met.

## 2. Deployment & Database Readiness
- [ ] `DEPLOYMENT.md` runbook is up to date with any new environment variables or steps.
- [ ] Tier 1: Staging deployment succeeded and passed smoke tests (Tier 2: preview deployment verified).
- [ ] Database migrations are backward-compatible; fresh backup/snapshot taken before schema changes.
- [ ] Release tagged in Git (`vX.Y.Z`) and release notes / `CHANGELOG.md` updated before deploy so rollback targets an immutable tag.
- [ ] Rollback procedure (previous release tag/image + DB recovery plan) is verified and ready.

## 3. Observability & Operations
- [ ] Structured logging and error/latency alerts are active for the production environment.
- [ ] Tier 1 backend/API services: health/readiness endpoint (`/health` or `/ready`) is configured and monitored (not required for static sites / Tier 2).
- [ ] The deploying engineer is available during and immediately after deployment to monitor and roll back if needed.

## 4. Post-Deployment Verification
- [ ] Production health check returns `200 OK` and core user flows pass smoke testing.
- [ ] Error rates, latency, and resource usage remain normal for at least 15 minutes post-deploy.
