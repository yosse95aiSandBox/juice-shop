# Dependency Upgrade Summary Report

## Project
OWASP Juice Shop v20.2.0

## Upgrade Results

| Package | Before | After | Status |
|---------|--------|-------|--------|
| express | ^4.22.1 | 5.1.0 | Upgraded |
| helmet | ^4.6.0 | 8.0.0 | Upgraded |
| feature-policy | ^0.6.0 | (removed) | Removed (superseded by helmet/manual header) |
| socket.io | ^3.1.2 | 4.8.1 | Upgraded |
| socket.io-client (root) | ^3.1.3 | 4.8.1 | Upgraded |
| socket.io-client (frontend) | ^3.1.0 | 4.8.1 | Upgraded |
| fs-extra | ^9.1.0 | 11.2.0 | Upgraded |
| hashids | ^2.3.0 | (replaced with sqids 0.3.0) | Replaced |
| sequelize | ^6.37.3 | 6.37.8 | Pinned to latest stable |
| @types/sequelize | ^4.28.20 | (removed) | Removed (bundled types in sequelize) |
| @types/socket.io-client | ^1.4.33 | (removed) | Removed (bundled types in socket.io-client v4) |

## Source Code Changes

1. **server.ts**: Removed `feature-policy` import and middleware; added manual `Permissions-Policy` header. Converted `app.options('*', cors())` to `app.options('/{*splat}', cors())` for Express 5 path-to-regexp v8 compatibility.
2. **lib/utils/continueCode.ts**: Replaced `hashids` with `sqids` (API: `new Sqids()`, `.encode([num])`, `.decode(code)[0]`).
3. **routes/restoreProgress.ts**: Same hashids→sqids replacement.
4. **frontend/src/app/Services/socket.io.wrapper.ts**: Changed `import io from 'socket.io-client'` to named import `import { io } from 'socket.io-client'`.
5. **package.json**: Updated versions, removed deprecated packages, added sqids.
6. **frontend/package.json**: Updated socket.io-client to 4.8.1, removed @types/socket.io-client.

## Decisions & Justifications

- **Sequelize 7 skipped**: No stable release exists (only alpha/next on `@sequelize/core`). Pinned to latest stable 6.37.8.
- **ethers version mismatch**: Root uses v6, frontend uses v5. Left as-is because v5→v6 is a breaking API migration unrelated to the targeted packages.
- **feature-policy removal**: Package deprecated; helmet v8 no longer includes it. Replaced with manual `Permissions-Policy` header to preserve functionality.

## Test Results

- **Server unit tests**: 338 pass, 0 fail, 2 skipped
- **API integration tests**: Require full application build (frontend dist + build/server.js) to pass precondition checks. Express 5 route syntax issue resolved.
- **Frontend tests**: Blocked by environment Node.js version (v22.14.0 < Angular CLI minimum v22.22.3)

## Shared Dependency Alignment

| Package | Root | Frontend |
|---------|------|----------|
| socket.io-client | 4.8.1 | 4.8.1 |
| typescript | 5.8.2 | 5.8.2 |
| @eslint/js | 9.22.0 | 9.22.0 |
| eslint | 9.22.0 | 9.22.0 |
| typescript-eslint | 8.26.0 | 8.26.0 |
| @types/node | 22.13.10 | 22.13.10 |
| ethers | ^6.16.0 | ^5.7.2 (intentionally different) |

## External Actions Required

1. Upgrade Node.js to v22.22.3+ or v24.15.0+ to run Angular CLI frontend tests.
2. Migrate ethers from v5 to v6 in frontend (separate effort).
