# Remediation Plan

[README](../README.md) · [Technical Debt Report](../technical-debt-report.md) · [Summary](summary.md) · [Outdated Components](outdated-components.md) · [Maintenance Burden](maintenance-burden.md)

Priority order: (1) EOL runtimes and platforms → (2) vulnerable or deprecated dependencies → (3) code quality and architecture. Effort is given in qualitative terms only.

## Priority 1 — Runtimes and Platforms (🔴 High)

| ID | Action | Tooling | Effort |
|---|---|---|---|
| TD-01 | Upgrade `infrastructure/Dockerfile` from `node:20.19.2-bookworm[-slim]` to Node 24 LTS (for example `node:24-bookworm-slim`), and align `frontend` `@types/node` with it | **AWS/nodejs-version-upgrade** | Low effort |
| TD-02 | [Intentional] Move `mongo:4.4.29` to a supported MongoDB line (7.0 or 8.0) and swap the health check from `mongo` to `mongosh`, **or** keep it and document it as challenge-only, outside any real deployment | Manual | Low effort; needs a challenge-design decision |
| TD-03 | Change `vagrant/Vagrantfile` to a supported LTS box (for example `generic/ubuntu2404`). In `vagrant/bootstrap.sh`, replace `apt-key add` with a keyring under `/etc/apt/keyrings` and `signed-by=` | Manual | Low effort |

## Priority 2 — Dependencies

### Production libraries with direct upgrade paths (🔴 High / 🟠 Medium)

| ID | Action | Notes | Effort |
|---|---|---|---|
| TD-08 | `pdfkit` 0.11.0 → 0.21.0 | Check `routes/order.ts` PDF generation output | Moderate |
| TD-09 | `sqlite3` 5.1.7 → 6.0.1 | Native module rebuild; check Sequelize compatibility | Moderate |
| TD-10 | `socket.io` 3.1.2 → 4.8.4, and `socket.io-client` 3.1.x → 4.8.4 (frontend and root dev) together | v3 → v4 protocol is compatible, but update the server `cors` options and the client typings (also drop `@types/socket.io-client`) | Moderate |
| TD-12 | Add npm `overrides` for `ws` to a patched 8.x under backend `ethers` | No upstream fix in `ethers` 6.17.0 | Low effort |
| TD-13 | Frontend `ethers` 5.8.0 → 6.17.0 | Breaking API (`providers.Web3Provider` → `BrowserProvider`, `BigNumber` → `bigint`), touches `web3-sandbox`, `wallet-web3`, `faucet` components and `@wagmi/core` 0.5 | Significant effort |
| TD-14 | `multer` 1.4.5-lts.2 → 2.x | Check `server.ts` L713 upload pipelines and file-size limits | Moderate |
| TD-16 | Move `prom-client` to the vendor replacement `@prometheus-io/client` | `server.ts`, `routes/metrics.ts`, `routes/chat.ts`; keep metric names stable for `monitoring/grafana-dashboard.json` | Moderate |
| TD-17 | `glob` 10.5.0 → 15.x | API mostly compatible (`glob`, `globSync`); drop `@types/glob` | Low effort |
| TD-18 | `file-type` 16.5.4 → 22.x | ESM-only: use dynamic `import()` in `routes/profileImageFileUpload.ts` | Moderate |
| TD-21 | Add npm `overrides` for `uuid` under `sequelize` | Do not take the audit-suggested downgrade | Low effort |
| TD-22 | Remove `@angular/animations` from `frontend/package.json` | Not imported; Angular 22 uses `animate.enter` / `animate.leave` | Low effort |

### Production libraries with no fixed release, needing replacement

| ID | Action | Effort |
|---|---|---|
| TD-11 | Replace `replace` with `fs.promises.readFile` / `writeFile` and `String.prototype.replaceAll` in the three startup/data files | Low effort |
| TD-19 | Replace `download` with Node's built-in `fetch` plus `fs.promises.writeFile` in `lib/utils.ts` `downloadToFile` | Low effort |
| TD-20 | Replace the `hbs` view engine. `pug` is already a dependency, so the Handlebars templates under `views/` would be ported | Moderate |

### Intentional challenge dependencies
TD-04 (`jsonwebtoken` 0.4.0), TD-05 (`express-jwt` 0.1.3), TD-06 (`sanitize-html` 1.4.2), TD-07 (`marsdb`) and TD-15 (`notevil`) are what make specific challenges exploitable. Recommended handling:
- Keep them **only** while Juice Shop is used as a training target, isolated from real data and networks.
- If the goal is hardening, upgrade to `jsonwebtoken` 9.0.3, `express-jwt` 8.5.1 and `sanitize-html` 2.18.2. Replace `marsdb` with a maintained in-memory store and `notevil` with no dynamic evaluation at all. Each change breaks or removes its challenge, so treat these as significant-effort design changes with high complexity.

## Priority 3 — Development Tooling (🟢 Low)

| ID | Action | Effort |
|---|---|---|
| TD-23 | Upgrade `eslint` to 10.x in root and frontend, together with `@eslint/js`, `typescript-eslint`, `neostandard` and `angular-eslint` | Moderate |
| TD-24 | Replace `nyc` and `@istanbuljs/nyc-config-typescript` with `c8` (or Node test-runner coverage) in `test:*:coverage` scripts | Low effort |
| TD-25 | Pin `@cyclonedx/cyclonedx-npm` to a patched release once published (in `package.json` and the `Dockerfile` `CYCLONEDX_NPM_VERSION`). Until then, never pass untrusted `--workspace` input | Low effort |
| TD-26 | Remove the stub packages `@types/sequelize`, `@types/glob`, `@types/jwt-decode`, `@types/socket.io-client` | Low effort |

## Priority 4 — Code Quality and Architecture (🟢 Low)

| ID | Action | Effort |
|---|---|---|
| TD-27 | Commit `package-lock.json` for root and `frontend/` and remove `package-lock=false`. Use `npm ci` in CI and Docker | Moderate |
| TD-28 | Fix `infrastructure/Dockerfile` `npm ci` (depends on TD-27), or use `npm install --omit=dev` | Low effort |
| TD-29 | Split `server.ts` into per-domain routers, add `.d.ts` typings for untyped libraries, and reduce `as any` | Significant effort |
| TD-30 | Merge `terraform/` and `infrastructure/terraform/` into one module with a Dockerfile-path variable | Low effort |

## Suggested Sequencing
1. Run **AWS/nodejs-version-upgrade** for TD-01, then make the platform fixes TD-02 and TD-03.
2. Establish lockfiles (TD-27, TD-28) so later dependency changes are reproducible and auditable.
3. Do the drop-in upgrades and overrides (TD-08, TD-09, TD-10, TD-12, TD-17, TD-21, TD-22, TD-26).
4. Do the replacements (TD-11, TD-14, TD-16, TD-18, TD-19, TD-20) and the dev tooling (TD-23, TD-24, TD-25).
5. Do the larger refactors (TD-13, TD-29, TD-30) and, if needed, the intentional-challenge decisions (TD-04 to TD-07, TD-15).

## Validation Criteria for Each Step
- `npm audit` on the regenerated lockfile shows the finding's advisories gone.
- `npm run lint`, `npm run test:server`, `npm run test:api`, `npm run test:frontend` and the Cypress e2e suite pass. For the intentional items, the challenge e2e specs show which challenges become unsolvable.
