# ATXDocumentation — OWASP Juice Shop (Technical Debt Analysis)

This folder holds a static technical-debt analysis of OWASP Juice Shop 20.2.0: a Node.js 24 / TypeScript Express backend with an Angular 22 frontend. This run covers only technical debt, so architecture, reference, diagram and migration documents were not generated.

**Recommended AWS transformation:** `AWS/nodejs-version-upgrade` (for the EOL Node.js 20 image in `infrastructure/Dockerfile`). See the [Technical Debt Report](technical-debt-report.md#-aws-transformation-recommendation).

## Navigation

| Document | Purpose |
|---|---|
| [technical-debt-report.md](technical-debt-report.md) | Root report: AWS transformation recommendation, executive summary, all findings by priority |
| [technical-debt/summary.md](technical-debt/summary.md) | Counts by severity and category, audit totals, intentional-debt notes |
| [technical-debt/outdated-components.md](technical-debt/outdated-components.md) | Runtimes, base images and every flagged dependency with declared and resolved versions, advisories and fix versions |
| [technical-debt/maintenance-burden.md](technical-debt/maintenance-burden.md) | Build reproducibility, code-quality and structural hotspots |
| [technical-debt/remediation-plan.md](technical-debt/remediation-plan.md) | Prioritized action items, sequencing and validation criteria |

## Quick Facts
- About 123k source lines (not a large codebase). The backend lives in `server.ts`, `app.ts`, `lib/`, `routes/`, `models/` and `data/`; the frontend lives in `frontend/src`.
- npm audit on the resolved trees: backend 53 vulnerabilities (7 critical, 22 high), frontend 19 (4 high).
- 30 findings: 12 High, 10 Medium, 8 Low.
- Several vulnerable libraries are deliberate, because Juice Shop is an intentionally insecure training application. They are marked **[Intentional]** throughout.

## Method
Static analysis only. Nothing was built, run or tested. Dependency evidence comes from `npm install --package-lock-only --ignore-scripts`, `npm audit --json`, the lockfile `deprecated` flags and `npm view`, all run on copies of the manifests outside the repository.
