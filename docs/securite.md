# Security Scans (Phase 3)

## Tools Used
- **Semgrep**: Static Application Security Testing (SAST) to find code patterns.
- **npm audit**: Software Composition Analysis (SCA) to find vulnerable libraries.
- **Gitleaks**: Scans the repository for hardcoded secrets.
- **Trivy**: Scans the container image for vulnerabilities.

## Current Status (Report-Only)
All security scans are currently running in **report-only** mode. 
They generate reports but do not fail the pipeline (continue-on-error: true).

**Why?** OWASP Juice Shop is intentionally vulnerable. A blocking pipeline would permanently fail.

## Future Rule (Blocking)
*(To be decided with P3)*
- The pipeline will fail if a `CRITICAL` vulnerability is found.
