# Architecture Decision Records (ADRs)

Every important project decision is recorded here. New decisions are appended as new rows.

| # | Decision | Why | Who |
|---|---|---|---|
| 1 | Protect `master` branch | Prevent direct pushes, enforce code review | P1 |
| 2 | Restructure repo (move code to `juice-shop/`) | Separate app code from DevSecOps configs | P1 & P2 |
| 3 | Use GitHub Projects (Kanban) | Visual tracking of tasks | P1 |
| 4 | Security scans report-only | Juice Shop has intentional vulnerabilities, blocking would fail pipeline | P3 |
| 5 | 2026-12-19 — Scope Dependabot to pipeline dependencies only (github-actions + container base images), not juice-shop npm deps | OWASP Juice Shop intentionally uses vulnerable packages; auto-updating them would break challenges | P1 |
| 6 | Security scan rule: fail only on `CRITICAL` vulnerabilities or confirmed leaked secrets | `HIGH` and `MEDIUM` remain report-only due to intentional Juice Shop holes | P2 & P3 |
