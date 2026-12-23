# Testing Report

## Execution Environment

- Platform: Windows
- Node.js project scripts run through `npm.cmd`
- Test runtime: Vitest with Cloudflare Workers/Miniflare
- TypeScript check: `tsc --noEmit`
- Production build: Vite

## Actual Results

| Check | Result |
|---|---|
| TypeScript typecheck | Passed |
| Vitest integration suite | 6 tests passed |
| Production build | Passed |
| Dependency production audit | 0 vulnerabilities |
| Full dependency audit after remediation | 0 vulnerabilities |

## Local HTTP Verification

- Local Worker root: HTTP 200
- `/api/health`: HTTP 200 with `{"status":"ok"}`
- `/api/auth/status`: HTTP 200 with setup-required state and setup-ready state
- Initial administrator setup: HTTP 201
- Administrator login: HTTP 200
- Authenticated `/api/dashboard`: HTTP 200
- Anonymous `/api/dashboard`: HTTP 401
- Security headers: HSTS, CSP, frame, and MIME-sniffing headers present

## Coverage

The suite covers:

- administrator bootstrap and duplicate setup protection
- setup secret, email, and password validation
- login success and failure
- login throttling
- active session checks
- session revocation on logout
- anonymous API protection
- Origin and Referer cross-site mutation blocking
- malformed JSON
- unsupported methods
- security response headers
- password hash format and plaintext-password rejection
- create/read/update/delete operations
- audit events
- duplicate email conflicts
- missing records
- role/status/name/email validation
- text, role, status, active, and date filters
- stable sorting and bounded pagination
- dashboard statistics and chart data
