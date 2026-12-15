# Technical Debt Summary

[README](../README.md) · [Technical Debt Report](../technical-debt-report.md) · [Outdated Components](outdated-components.md) · [Maintenance Burden](maintenance-burden.md) · [Remediation Plan](remediation-plan.md)

## Overview
OWASP Juice Shop 20.2.0 has a modern core: Node.js 24, TypeScript 6 and Angular 22. Its debt sits in three places:
1. **Secondary deployment assets** that still use EOL platforms (`infrastructure/Dockerfile` on Node 20, MongoDB 4.4, an Ubuntu 21.10 Vagrant box).
2. **A long tail of vulnerable or deprecated npm libraries.** Some are pinned on purpose to keep hacking challenges working; others (pdfkit, sqlite3, socket.io, multer, glob, prom-client and more) are plain upgrade debt.
3. **Build reproducibility and code-quality issues**: no lockfile, a broken `npm ci` in the infrastructure image, a monolithic `server.ts`, and frequent `as any` casts.

## Counts by Severity

| Severity | Count | Finding IDs |
|---|---|---|
| 🔴 High | 12 | TD-01 to TD-12 |
| 🟠 Medium | 10 | TD-13 to TD-22 |
| 🟢 Low | 8 | TD-23 to TD-30 |

## Counts by Category

| Category | Findings |
|---|---|
| Runtime / platform EOL | TD-01, TD-02, TD-03 |
| Vulnerable production dependency | TD-04 to TD-13, TD-15, TD-17 to TD-21 |
| Deprecated production dependency / vendor replacement | TD-14, TD-16, TD-22 |
| Development / build tooling | TD-23 to TD-26 |
| Build reproducibility / infrastructure | TD-27, TD-28, TD-30 |
| Code quality / architecture | TD-29 |

## Audit Totals (npm audit, resolved tree)

| Tree | Packages | Critical | High | Moderate | Low |
|---|---|---|---|---|---|
| Backend (`package.json`) | 1,315 | 7 | 22 | 21 | 3 |
| Frontend (`frontend/package.json`) | 726 | 0 | 4 | 3 | 12 |

## Intentional Debt
TD-02, TD-04, TD-05, TD-06, TD-07 and TD-15 underpin deliberate challenges (JWT forgery, XSS, NoSQL injection, sandbox escape, vulnerable Docker image). TD-01 also sits in the intentionally insecure `infrastructure/` folder. Remediating these items means redesigning the challenges, not only bumping versions. See [Remediation Plan](remediation-plan.md#intentional-challenge-dependencies).

## AWS Transformation Fit
- **AWS/nodejs-version-upgrade** fixes TD-01 (Node 20 → 24 in `infrastructure/Dockerfile`).
- No AWS-managed transformation performs the library replacements or the Docker, Vagrant or lockfile fixes. These are manual, as described in the [Remediation Plan](remediation-plan.md).
