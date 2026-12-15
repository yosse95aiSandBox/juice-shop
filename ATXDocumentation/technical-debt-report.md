# OWASP Juice Shop — Technical Debt Report

## 🎯 AWS Transformation Recommendation

### **RECOMMENDED TRANSFORMATIONS: AWS/nodejs-version-upgrade**

The container definition used by the Terraform/ECS deployment path (`infrastructure/Dockerfile`) is pinned to `node:20.19.2`, and Node.js 20 reached end-of-life on 2026-04-30. AWS/nodejs-version-upgrade (its `Dockerfile` `node:(1[0-9]|20)` matching criterion applies) can move that image to Node.js 24 LTS, which the root `Dockerfile`, CI and `engines` (`"node": "22 - 26"`) already use. No other AWS-managed transformation fits this repository's debt. Angular is already on 22.x, so AWS/angular-version-upgrade's criteria do not match. The vulnerable and deprecated npm libraries listed below need manual dependency work.

---

## Table of Contents
- [Executive Summary](#executive-summary)
- [Evidence and Method](#evidence-and-method)
- [Important Context: Intentionally Vulnerable Application](#important-context-intentionally-vulnerable-application)
- [Prioritized Findings](#prioritized-findings)
- [Detailed Sections](#detailed-sections)

## Executive Summary

| Metric | Value |
|---|---|
| Stack | Node.js 24 / TypeScript 6 / Express 4 backend, Angular 22 frontend, Sequelize + SQLite, MarsDB (in-memory NoSQL), Socket.IO |
| Source size | ~123k lines (TS/JS/HTML/SCSS/YAML/TF and others; not a large codebase) |
| Backend resolved packages (npm audit) | 1,315 packages, **53 vulnerabilities** (7 critical, 22 high, 21 moderate, 3 low) |
| Frontend resolved packages (npm audit) | 726 packages, **19 vulnerabilities** (4 high, 3 moderate, 12 low) |
| Deprecated direct dependencies (lockfile `deprecated` flag) | `jsonwebtoken`, `multer`, `notevil`, `prom-client`, `glob`, `eslint` (backend); `@angular/animations`, `eslint` (frontend) |
| EOL runtimes / base images | Node.js 20 (`infrastructure/Dockerfile`), MongoDB 4.4 (`infrastructure/docker-compose.yml`), Ubuntu 21.10 Vagrant box (`vagrant/Vagrantfile`) |

Severity legend: 🔴 **High** · 🟠 **Medium** · 🟢 **Low**

## Evidence and Method

All dependency and runtime findings come from the project's own npm tooling, run on copies of the manifests (`.npmrc` sets `package-lock=false`, so the repository has no lockfile):

1. `npm install --package-lock-only --ignore-scripts` on `package.json` and on `frontend/package.json` to resolve the exact dependency trees.
2. `npm audit --json` on the resolved trees for advisories (GHSA IDs).
3. The `deprecated` field of each resolved lockfile entry, plus `npm view <pkg> version deprecated` for registry status.
4. Static inspection of `Dockerfile`, `infrastructure/Dockerfile`, `infrastructure/docker-compose.yml`, `vagrant/`, `.github/workflows/ci.yml` and `package.json#engines`.

No code was built, executed or tested.

## Important Context: Intentionally Vulnerable Application

OWASP Juice Shop is a deliberately insecure training application. Several outdated libraries are **load-bearing for hacking challenges**: `jsonwebtoken@0.4.0` and `express-jwt@0.1.3` (JWT forgery challenges), `sanitize-html@1.4.2` (XSS challenges), `marsdb` (NoSQL injection), `notevil` (B2B order RCE/DoS), and `mongo:4.4.29` (`vulnerableDockerImageChallenge`). In the same way, `infrastructure/README.md` says all files under `infrastructure/` are intentionally insecure. These items are still reported because they are real debt as resolved by the tooling. Each one is flagged **[Intentional]**, and its remediation means changing the challenge design rather than doing a plain upgrade.

## Prioritized Findings

Order: (1) EOL/deprecated runtimes and platforms → (2) outdated or vulnerable dependencies → (3) code quality and architecture.

### 1. Runtimes and Platforms

| ID | Severity | Item | Evidence | Fix |
|---|---|---|---|---|
| TD-01 | 🔴 High | Node.js 20 (EOL 2026-04-30) in `infrastructure/Dockerfile` (`node:20.19.2-bookworm[-slim]`) [Intentional dir] | Dockerfile `FROM` lines 1 and 6; the rest of the repo uses Node 24 | **AWS/nodejs-version-upgrade** |
| TD-02 | 🔴 High | MongoDB 4.4.29 image (EOL) in `infrastructure/docker-compose.yml` [Intentional] | `image: mongo:4.4.29`, marked `vuln-code-snippet` | Manual |
| TD-03 | 🔴 High | Vagrant box `generic/ubuntu2110` (Ubuntu 21.10, EOL) and deprecated `apt-key` usage | `vagrant/Vagrantfile`, `vagrant/bootstrap.sh` | Manual |

### 2. Dependencies (production)

| ID | Severity | Package (declared → resolved) | Evidence (npm audit / lockfile) | Remediation |
|---|---|---|---|---|
| TD-04 | 🔴 High | `jsonwebtoken` 0.4.0 → 0.4.0 [Intentional] | Critical GHSA-c7hr-j4mj-j2w6 and others; deprecated | 9.0.3 (challenge redesign) |
| TD-05 | 🔴 High | `express-jwt` 0.1.3 → 0.1.3 [Intentional] | High GHSA-6g6m-m6h5-w9gf (authorization bypass) | 8.5.1 (challenge redesign) |
| TD-06 | 🔴 High | `sanitize-html` 1.4.2 → 1.4.2 [Intentional] | High GHSA-cgfm-xwp7-2cvr (ReDoS) and several XSS advisories | 2.18.2 |
| TD-07 | 🔴 High | `marsdb` ^0.6.11 → 0.6.11 [Intentional] | Critical GHSA-5mrr-rgp6-x4gr (command injection), no fix; unmaintained since 2022 | Replace |
| TD-08 | 🔴 High | `pdfkit` ^0.11.0 → 0.11.0 | Critical via `crypto-js` | 0.21.0 |
| TD-09 | 🔴 High | `sqlite3` ^5.1.7 → 5.1.7 | High via `tar` / `node-gyp` | 6.0.1 |
| TD-10 | 🔴 High | `socket.io` ^3.1.2 → 3.1.2 and `socket.io-client` ^3.1.0/^3.1.3 → 3.1.3 | Server moderate GHSA-25hc-qcg6-38wj; client high via `engine.io-client`, `ws`, `socket.io-parser` | 4.8.4 (server and client together) |
| TD-11 | 🔴 High | `replace` ^1.2.2 → 1.2.2 | High via `minimatch`; 1.2.2 is the latest release, so no upstream fix exists | Replace with `fs` + `String.replaceAll` |
| TD-12 | 🔴 High | `ethers` ^6.16.0 → 6.17.0 (backend) | High via transitive `ws`; latest 6.x is still affected | npm `overrides` for `ws` |
| TD-13 | 🟠 Medium | `ethers` ^5.7.2 → 5.8.0 (frontend) | Legacy v5 line; moderate/low via `@ethersproject/*`, `elliptic`, `ws` | 6.17.0 |
| TD-14 | 🟠 Medium | `multer` ^1.4.5-lts.1 → 1.4.5-lts.2 | Deprecated: "Multer 1.x is impacted by a number of vulnerabilities" | 2.x |
| TD-15 | 🟠 Medium | `notevil` ^1.3.3 → 1.3.3 [Intentional] | Deprecated; moderate GHSA-8g4m-cjm2-96wq (sandbox escape), no fix | Replace (challenge redesign) |
| TD-16 | 🟠 Medium | `prom-client` ^15.1.3 → 15.1.3 | Deprecated: "replaced by @prometheus-io/client" | Migrate to `@prometheus-io/client` |
| TD-17 | 🟠 Medium | `glob` ^10.4.5 → 10.5.0 | Deprecated; moderate GHSA-3g3m-2fjr-6pw4, GHSA-c6wh-w8c3-cv3g | 15.x |
| TD-18 | 🟠 Medium | `file-type` ^16.5.4 → 16.5.4 | Moderate GHSA-5v7r-6r5c-r473 | 22.3.0 (ESM-only) |
| TD-19 | 🟠 Medium | `download` ^8.0.0 → 8.0.0 | Moderate via `got` / `decompress`; 8.0.0 is the latest release | Replace with native `fetch` |
| TD-20 | 🟠 Medium | `hbs` ^4.2.0 → 4.4.0 | Moderate GHSA-7f5c-rpf4-86p8, no fix | Replace the view engine (for example `pug`, already a dependency) |
| TD-21 | 🟠 Medium | `sequelize` ^6.37.3 → 6.37.8 | Moderate via transitive `uuid`; audit only offers a downgrade | npm `overrides` for `uuid` |
| TD-22 | 🟠 Medium | `@angular/animations` ^22.0.1 → 22.3.3 (frontend) | Deprecated in Angular 22; no imports in `frontend/src` | Remove the dependency |

### 3. Dependencies (development / build)

| ID | Severity | Package | Evidence | Remediation |
|---|---|---|---|---|
| TD-23 | 🟢 Low | `eslint` ^9.39.4 / ^9.33.0 → 9.39.5 (root and frontend) | Deprecated: "This version is no longer supported" | 10.x |
| TD-24 | 🟢 Low | `nyc` ^15.1.0 and `@istanbuljs/nyc-config-typescript` | Moderate via `glob`, `rimraf`, `spawn-wrap`, `test-exclude` | Move to `c8` or Node test-runner coverage |
| TD-25 | 🟢 Low | `@cyclonedx/cyclonedx-npm` → 4.2.1 (also installed globally in `Dockerfile`) | High GHSA-v75r-vx73-82pj (shell injection via `--workspace`) | Patched release once available, or pin |
| TD-26 | 🟢 Low | Deprecated stub typings: `@types/sequelize`, `@types/glob` (root); `@types/jwt-decode`, `@types/socket.io-client` (frontend) | Registry: "stub types definition" | Remove |

### 4. Code Quality and Architecture

| ID | Severity | Item | Evidence |
|---|---|---|---|
| TD-27 | 🟢 Low | No committed lockfile (`.npmrc`: `package-lock=false`), so builds are not reproducible and `npm audit` cannot run in the repo | `.npmrc` |
| TD-28 | 🟢 Low | `infrastructure/Dockerfile` runs `npm ci`, which fails because there is no lockfile | `infrastructure/Dockerfile` line 10 |
| TD-29 | 🟢 Low | Monolithic `server.ts` (813 lines of middleware and route wiring) and eroded type safety (112 `as any`, 19 `@ts-expect-error`, 47 TODO/FIXME) | `server.ts`, `lib/`, `routes/`, `frontend/src` |
| TD-30 | 🟢 Low | Duplicated Terraform trees (`terraform/` and `infrastructure/terraform/` differ only in relative paths) | `diff -r terraform infrastructure/terraform` |

Items that were checked and are **not** debt: Node.js 24 in the root `Dockerfile` and CI (current LTS); Angular 22.3 (current); TypeScript 6.0; Express 4.22.3 (still receiving releases, no advisories); Sequelize 6.37 core. Older majors with no advisories or deprecation, such as `helmet` 4, `@fortawesome/*` 5, `@wagmi/core` 0.5, `fs-extra` 9 and `js-yaml` 3, are noted in [outdated-components.md](technical-debt/outdated-components.md#watch-list-not-debt). They are not counted as debt.

## Detailed Sections
- [Summary](technical-debt/summary.md): overview and counts
- [Outdated Components](technical-debt/outdated-components.md): per-component analysis with versions and advisories
- [Maintenance Burden](technical-debt/maintenance-burden.md): code-quality and structural hotspots
- [Remediation Plan](technical-debt/remediation-plan.md): prioritized action items
- [Back to README](README.md)
