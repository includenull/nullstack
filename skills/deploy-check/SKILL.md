---
name: deploy-check
description: Check whether a specific revision is ready to deploy.
---

# Deploy Check

- Identify the target environment and exact revision. Check the repo's deploy workflow and compare the candidate with what's running.
- Verify CI for that revision, the expected build artifact, and required configuration. Check that secrets are configured by name and keep their values private.
- Follow the diff to migrations, data changes, and service dependencies. Check rollout order, compatibility during rollout, and rollback options. Inspect current health when accessible.
- Give a verdict of ready, blocked, or unverified. Cite the evidence and list any blocker or required check you couldn't verify. Treat the readiness check as read-only by default.
