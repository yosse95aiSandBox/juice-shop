# Outdated Components

[README](../README.md) · [Technical Debt Report](../technical-debt-report.md) · [Summary](summary.md) · [Maintenance Burden](maintenance-burden.md) · [Remediation Plan](remediation-plan.md)

## Table of Contents
- [Evidence Source](#evidence-source)
- [1. Runtimes, Platforms and Base Images](#1-runtimes-platforms-and-base-images)
- [2. Production Dependencies — Backend](#2-production-dependencies--backend)
- [3. Production Dependencies — Frontend](#3-production-dependencies--frontend)
- [4. Development and Build Dependencies](#4-development-and-build-dependencies)
- [Watch List (Not Debt)](#watch-list-not-debt)

## Evidence Source
The versions below are the **resolved** versions from `npm install --package-lock-only --ignore-scripts`, run on copies of `package.json` and `frontend/package.json`. Advisories come from `npm audit --json`. Deprecation notices come from the lockfile `deprecated` field and from `npm view`. "[Intentional]" marks components that the Juice Shop hacking challenges depend on.

## 1. Runtimes, Platforms and Base Images

| Component | Current | Status | Location | Severity |
|---|---|---|---|---|
| Node.js (root image) | `node:24` builder, `gcr.io/distroless/nodejs24-debian13` runtime | Current LTS: OK | `Dockerfile` | — |
| Node.js (CI) | Matrix 22, 24, 26; default 24 | OK | `.github/workflows/ci.yml` | — |
| Node.js engines | `"node": "22 - 26"` | OK | `package.json` | — |
| **Node.js (infrastructure image)** | `node:20.19.2-bookworm-slim`, `node:20.19.2-bookworm` | **EOL (2026-04-30)** | `infrastructure/Dockerfile` L1, L6 (used by `terraform/main.tf` to build the ECR/ECS image) | 🔴 High (TD-01) |
| **MongoDB image** [Intentional] | `mongo:4.4.29` | **EOL (4.4 line, Feb 2024)** | `infrastructure/docker-compose.yml` (`vulnerableDockerImageChallenge`) | 🔴 High (TD-02) |
| **Vagrant base box** | `generic/ubuntu2110` | **EOL (Ubuntu 21.10, July 2022)**; `bootstrap.sh` L12 uses deprecated `apt-key` | `vagrant/Vagrantfile` L8, `vagrant/bootstrap.sh` | 🔴 High (TD-03) |
| Angular | 22.3.3 | Current: OK | `frontend/package.json` | — |
| TypeScript | 6.0.3 | Current: OK | both `package.json` files | — |
| Express | 4.22.3 | Maintained, no advisories: OK (Express 5 is available) | `package.json` | — |
| Nginx / Redis images | `nginx:1.28.0-alpine`, `redis:7.4.4-alpine` | Supported lines | `infrastructure/docker-compose.yml` | — |

`frontend/package.json` also declares `@types/node ^20.17.19`, which no longer matches the Node 24 runtime. AWS/nodejs-version-upgrade aligns it along with TD-01.

## 2. Production Dependencies — Backend

| ID | Package | Declared | Resolved | Advisory / status | Fixed in | Used in | Severity |
|---|---|---|---|---|---|---|---|
| TD-04 | `jsonwebtoken` [Intentional] | 0.4.0 | 0.4.0 | Critical GHSA-c7hr-j4mj-j2w6 (verification bypass), high GHSA-8cf7-32gw-wr33, moderate GHSA-hjrf-2m68-5959; **deprecated** | 9.0.3 | `lib/insecurity.ts` L11, `routes/verify.ts`, `routes/authenticatedUsers.ts` | 🔴 High |
| TD-05 | `express-jwt` [Intentional] | 0.1.3 | 0.1.3 | High GHSA-6g6m-m6h5-w9gf (authorization bypass) | 8.5.1 | `lib/insecurity.ts` L10, L52-53 | 🔴 High |
| TD-06 | `sanitize-html` [Intentional] | 1.4.2 | 1.4.2 | High GHSA-cgfm-xwp7-2cvr (ReDoS); moderate GHSA-3j7m-hmh3-9jmp, GHSA-xc6g-ggrc-qq4r (XSS), GHSA-mjxr-4v3x-q3m4, GHSA-rjqq-98f6-6j3r | 2.18.2 | `lib/insecurity.ts` L13, L58 | 🔴 High |
| TD-07 | `marsdb` [Intentional] | ^0.6.11 | 0.6.11 | Critical GHSA-5mrr-rgp6-x4gr (command injection), **no fix**; last published 2022 | none | `data/mongodb.ts` L7 | 🔴 High |
| TD-08 | `pdfkit` | ^0.11.0 | 0.11.0 | Critical via transitive `crypto-js` | 0.21.0 | `routes/order.ts` L42 | 🔴 High |
| TD-09 | `sqlite3` | ^5.1.7 | 5.1.7 | High via `node-gyp` → `tar` | 6.0.1 | `models/index.ts` L34 (Sequelize dialect) | 🔴 High |
| TD-10 | `socket.io` | ^3.1.2 | 3.1.2 | Moderate GHSA-25hc-qcg6-38wj; `engine.io` advisories | 4.8.4 | `lib/startup/registerWebsocketEvents.ts` L7, L19 | 🔴 High (with client) |
| TD-11 | `replace` | ^1.2.2 | 1.2.2 | High via `minimatch`; 1.2.2 is the latest release (no upstream fix) | none | `lib/startup/customizeApplication.ts` L10, `lib/startup/customizeEasterEgg.ts` L9, `data/datacreator.ts` L39 | 🔴 High |
| TD-12 | `ethers` | ^6.16.0 | 6.17.0 | High via transitive `ws` (DoS / memory exhaustion advisories); latest 6.x is still affected | override `ws` | `routes/web3Wallet.ts`, `routes/checkKeys.ts`, `routes/nftMint.ts` | 🔴 High |
| TD-14 | `multer` | ^1.4.5-lts.1 | 1.4.5-lts.2 | **Deprecated**: "Multer 1.x is impacted by a number of vulnerabilities, which have been patched in 2.x" | 2.5.0 | `server.ts` L11, L713 | 🟠 Medium |
| TD-15 | `notevil` [Intentional] | ^1.3.3 | 1.3.3 | **Deprecated**; moderate GHSA-8g4m-cjm2-96wq (sandbox escape), no fix | none | `routes/b2bOrder.ts` L9 | 🟠 Medium |
| TD-16 | `prom-client` | ^15.1.3 | 15.1.3 | **Deprecated**: "replaced by @prometheus-io/client" (vendor replacement 0.16.1) | migrate | `server.ts` L25, `routes/metrics.ts`, `routes/chat.ts` | 🟠 Medium |
| TD-17 | `glob` | ^10.4.5 | 10.5.0 | **Deprecated**; moderate GHSA-3g3m-2fjr-6pw4, GHSA-c6wh-w8c3-cv3g | 15.0.5 | `lib/startup/cleanupFtpFolder.ts` L6, `lib/startup/restoreOverwrittenFilesWithOriginals.ts` L10 | 🟠 Medium |
| TD-18 | `file-type` | ^16.5.4 | 16.5.4 | Moderate GHSA-5v7r-6r5c-r473 (ASF parser infinite loop) | 22.3.0 (ESM-only) | `routes/profileImageFileUpload.ts` L8, L23 | 🟠 Medium |
| TD-19 | `download` | ^8.0.0 | 8.0.0 | Moderate via `got` and `decompress`; 8.0.0 is the latest release | none, so replace | `lib/utils.ts` L10, L110 | 🟠 Medium |
| TD-20 | `hbs` | ^4.2.0 | 4.4.0 | Moderate GHSA-7f5c-rpf4-86p8, no fix | none | `server.ts` L164 | 🟠 Medium |
| TD-21 | `sequelize` | ^6.37.3 | 6.37.8 | Moderate via transitive `uuid`; audit only offers a downgrade to 3.30.0 | override `uuid` | `models/*.ts` | 🟠 Medium |

## 3. Production Dependencies — Frontend

| ID | Package | Declared | Resolved | Advisory / status | Fixed in | Severity |
|---|---|---|---|---|---|---|
| TD-10 | `socket.io-client` | ^3.1.0 | 3.1.3 | High via `engine.io-client`, `ws`, `socket.io-parser` (GHSA-677m-j7p3-52f9, GHSA-2m8v-j782-fhvr), `parseuri` ReDoS | 4.8.4 | 🔴 High |
| TD-13 | `ethers` | ^5.7.2 | 5.8.0 | Legacy v5 line; moderate via `@ethersproject/providers` / `ws`, low via `elliptic` GHSA-848j-6mx2-7j84 | 6.17.0 | 🟠 Medium |
| TD-22 | `@angular/animations` | ^22.0.1 | 22.3.3 | **Deprecated** ("Use `animate.enter` and `animate.leave` instead"); not imported anywhere in `frontend/src` | remove | 🟠 Medium |

The backend devDependency `socket.io-client ^3.1.3` (used by API tests) has the same advisories and is fixed in the same step as TD-10.

## 4. Development and Build Dependencies

| ID | Package | Resolved | Advisory / status | Remediation | Severity |
|---|---|---|---|---|---|
| TD-23 | `eslint` (root ^9.39.4, frontend ^9.33.0) | 9.39.5 | **Deprecated**: "This version is no longer supported" (latest 10.17.0) | Upgrade to 10.x, together with `@eslint/js`, `typescript-eslint`, `neostandard` and `angular-eslint` | 🟢 Low |
| TD-24 | `nyc` ^15.1.0, `@istanbuljs/nyc-config-typescript` ^1.0.2 | 15.1.0 / 1.0.2 | Moderate via `glob`, `rimraf`, `spawn-wrap`, `test-exclude`; audit only offers downgrades | Replace with `c8` or `node --test --experimental-test-coverage` | 🟢 Low |
| TD-25 | `@cyclonedx/cyclonedx-npm` `^2.0.0\|\|^3.0.0\|\|^4.00` | 4.2.1 | High GHSA-v75r-vx73-82pj and GHSA-q69g-4hcv-6jg4 (shell injection via `--workspace`); also installed globally in `Dockerfile` | Pin to a patched release when one is published; never pass untrusted `--workspace` values | 🟢 Low |
| TD-26 | `@types/sequelize` 4.28.20, `@types/glob` 7.2.0, `@types/jwt-decode` 2.2.1, `@types/socket.io-client` 1.4.36 | — | Registry deprecation: stub types; the libraries ship their own typings | Remove | 🟢 Low |

## Watch List (Not Debt)
These dependencies are behind the latest major version but have **no advisories and no deprecation** in the resolved tree. They are listed so they can be tracked, and are not counted as debt: `helmet` 4.6.0 (latest 9), `@fortawesome/fontawesome-svg-core` 1.2.36 and `free-*-svg-icons` 5.15.4 (latest 7), `@wagmi/core` 0.5.8 (latest 3), `fs-extra` 9.1.0 (latest 11), `js-yaml` 3.15.3 (latest 5), `html-entities` 1.4.0 (latest 2), `i18n` 0.11.1 (latest 0.15), `concurrently` 5.3.0 (latest 10), `express` 4.22.3 (Express 5 available), `colors` pinned to 1.4.0 on purpose after the 1.4.1 protestware incident.
