# Maintenance Burden

[README](../README.md) · [Technical Debt Report](../technical-debt-report.md) · [Summary](summary.md) · [Outdated Components](outdated-components.md) · [Remediation Plan](remediation-plan.md)

## Table of Contents
- [TD-27 No Committed Lockfile](#td-27-no-committed-lockfile)
- [TD-28 Broken npm ci in infrastructure/Dockerfile](#td-28-broken-npm-ci-in-infrastructuredockerfile)
- [TD-29 Monolithic server.ts and Type-Safety Erosion](#td-29-monolithic-serverts-and-type-safety-erosion)
- [TD-30 Duplicated Terraform Trees](#td-30-duplicated-terraform-trees)
- [Dependency Churn Hotspots](#dependency-churn-hotspots)

## TD-27 No Committed Lockfile
- **Severity:** 🟢 Low
- **Evidence:** `.npmrc` contains `package-lock=false`, and neither the root nor `frontend/` has a `package-lock.json`.
- **Impact:** Each install resolves caret ranges again, so builds are not reproducible. For example, the resolved `ws`, `minimatch` and `uuid` change over time. `npm audit` and `npm ci` cannot run against the repository as it is. Supply-chain review has no pinned baseline.
- **Recommendation:** Commit lockfiles for both packages and use `npm ci` in CI and Docker builds. Moderate effort, because the `postinstall` chain must be checked.

## TD-28 Broken npm ci in infrastructure/Dockerfile
- **Severity:** 🟢 Low
- **Evidence:** `infrastructure/Dockerfile` L9-10 copies `package*.json` and runs `npm ci --ignore-scripts`. `npm ci` needs a lockfile, which does not exist (TD-27). `terraform/main.tf` L12 builds and pushes this image to ECR.
- **Impact:** The Terraform/ECS image build fails as written.
- **Recommendation:** Fix TD-27, or switch to `npm install --omit=dev`, as the root `Dockerfile` does.

## TD-29 Monolithic server.ts and Type-Safety Erosion
- **Severity:** 🟢 Low
- **Evidence:**
  - `server.ts` has 813 lines that mix middleware setup, security headers, static serving, the REST (`finale-rest`) resource registration, file-upload pipelines (`multer`, L713) and the view engine (L164).
  - Across `lib/`, `routes/`, `models/`, `data/`, `server.ts`, `app.ts` and `frontend/src`: 112 `as any` casts, 19 `@ts-expect-error` (for example missing typings for `notevil` in `routes/b2bOrder.ts` L8 and for `marsdb` in `data/mongodb.ts` L6), 20 `FIXME`, 27 `TODO` and 20 `eslint-disable` directives.
  - Large files: `data/datacreator.ts` (803 lines), `routes/verify.ts` (377 lines, challenge verification logic).
- **Impact:** High change coupling. Routing changes touch one central file, and type errors are hidden instead of caught at compile time.
- **Recommendation:** Split route registration into feature routers (`express.Router()` per domain: auth, basket, order, web3, chatbot). Add local `.d.ts` declarations for untyped libraries so the `@ts-expect-error` suppressions can go. Reduce `as any` step by step, starting with `lib/insecurity.ts`. Some of these casts are deliberate for challenges and must be reviewed one by one.

## TD-30 Duplicated Terraform Trees
- **Severity:** 🟢 Low
- **Evidence:** `terraform/` and `infrastructure/terraform/` contain the same four files (`main.tf`, `networking.tf`, `outputs.tf`, `variables.tf`). `diff -r` shows they differ only in the relative paths to the Dockerfile and compose file (`main.tf` L7-8, L12).
- **Impact:** Changes have to be made twice, and the copies drift.
- **Recommendation:** Keep one module and parameterize the Dockerfile path through a variable.

## Dependency Churn Hotspots
These source files depend on the libraries that need replacement, not just a version bump, so they carry the most migration effort:

| File | Libraries | Findings |
|---|---|---|
| `lib/insecurity.ts` | `jsonwebtoken`, `express-jwt`, `sanitize-html` | TD-04, TD-05, TD-06 |
| `data/mongodb.ts` | `marsdb` | TD-07 |
| `routes/b2bOrder.ts` | `notevil` | TD-15 |
| `lib/startup/customizeApplication.ts`, `lib/startup/customizeEasterEgg.ts`, `data/datacreator.ts` | `replace` | TD-11 |
| `lib/utils.ts` | `download` | TD-19 |
| `server.ts`, `routes/metrics.ts`, `routes/chat.ts` | `prom-client`, `multer`, `hbs` | TD-14, TD-16, TD-20 |
| `routes/profileImageFileUpload.ts` | `file-type` (ESM-only from v17) | TD-18 |
| `lib/startup/registerWebsocketEvents.ts`, `frontend/src/app/Services/socket-io.service.ts` | `socket.io`, `socket.io-client` | TD-10 |
