# SKYLEAX Task 10 - Secure Admin Dashboard

Task 10 hardens, tests, packages, and deploys the Task 09 full-stack administration dashboard as an independent project.

## Technology

- React 19 and TypeScript
- Vite and Chart.js
- Cloudflare Workers and Assets
- Cloudflare D1 SQLite
- Vitest and the Cloudflare Workers test runtime
- PBKDF2-SHA-256 password hashing
- HttpOnly, Secure, SameSite=Strict session cookies

## Project Structure

- `src/App.tsx` - responsive dashboard UI
- `src/api.ts` - typed frontend API client
- `src/worker/index.ts` - Worker routing and asset delivery
- `src/worker/auth.ts` - authentication, sessions, CSRF/origin protection
- `src/worker/records.ts` - authorized CRUD, filters, sorting, pagination, dashboards
- `migrations/` - D1 schema migrations
- `tests/` - Cloudflare integration tests
- `docs/` - testing, security, deployment, and final reports

## Local Development

Requirements: Node.js 20.19 or newer and npm.

```powershell
npm.cmd install
npm.cmd run typecheck
npm.cmd test
npm.cmd run build
npx.cmd wrangler dev
```

Create `.dev.vars` locally (ignored by Git):

```text
ADMIN_EMAIL=your-authorized-administrator@example.com
ADMIN_BOOTSTRAP_TOKEN=your-long-random-one-time-token
```

Apply local migrations:

```powershell
npx.cmd wrangler d1 migrations apply skyleax-task-10 --local
```

Never commit `.dev.vars`, `.env`, tokens, private keys, or database credentials.

## Testing

```powershell
npm.cmd run typecheck
npm.cmd test
npm.cmd run build
npm.cmd audit
```

The integration suite verifies bootstrap, login, logout, session cookies, login throttling, origin/referer blocking, protected routes, CRUD, validation, duplicate records, filters, sorting, pagination, dashboard queries, malformed JSON, unsupported methods, security headers, and password storage.

## Security Improvements

- Passwords use salted PBKDF2-SHA-256 with 100,000 iterations supported by the Cloudflare runtime.
- Session identifiers are stored as SHA-256 hashes, never as raw tokens.
- Sessions are HttpOnly, Secure on HTTPS, and SameSite=Strict.
- Mutations reject foreign Origin and Referer values.
- SQL statements use D1 bindings and database constraints.
- API responses disable caching and include CSP, frame, MIME-sniffing, HSTS, and permissions headers.
- The bootstrap endpoint is one-time and requires the configured email and server-side secret.
- Login attempts are rate-limited and lock out for 15 minutes.
- Error responses avoid stack traces and internal database details.

## Production Deployment

Task 10 uses the separate Worker `skyleax-task-10-admin` and D1 database `skyleax-task-10`.

```powershell
npx.cmd wrangler login
npx.cmd wrangler d1 create skyleax-task-10
npx.cmd wrangler d1 migrations apply skyleax-task-10 --remote
npx.cmd wrangler secret put ADMIN_BOOTSTRAP_TOKEN
npm.cmd run deploy
```

Set `ADMIN_EMAIL` in `wrangler.jsonc` to the intended administrator email before deployment. The bootstrap secret must be entered interactively with Wrangler, never in source code.

## API

| Method | Endpoint | Authorization |
|---|---|---|
| GET | `/api/health` | Public |
| GET | `/api/auth/status` | Public |
| POST | `/api/auth/setup` | One-time bootstrap secret |
| POST | `/api/auth/login` | Public, throttled |
| GET | `/api/auth/me` | Active administrator session |
| POST | `/api/auth/logout` | Session owner |
| POST | `/api/auth/password-reset` | Temporary reset secret |
| GET | `/api/dashboard` | Administrator |
| GET | `/api/users` | Administrator |
| POST | `/api/users` | Administrator |
| GET | `/api/users/:id` | Administrator |
| PUT | `/api/users/:id` | Administrator |
| DELETE | `/api/users/:id` | Administrator |
| GET | `/api/activities?limit=50` | Administrator |

## Administrator Password Recovery

Password recovery is available only while a temporary `ADMIN_PASSWORD_RESET_TOKEN` Cloudflare secret is configured. The operation:

- requires the configured administrator email;
- verifies the reset token through constant-time byte comparison;
- hashes the replacement password with PBKDF2-SHA-256;
- revokes existing administrator sessions;
- clears login attempt lockout state;
- records an audit activity.

The temporary secret must be deleted immediately after use. It is never documented or committed.

JSON mutation requests require same-origin Origin or Referer values.

## Known Limitations

- Cloudflare authentication and public URL availability depend on the account operator completing Wrangler authentication. No live URL is claimed until HTTP verification succeeds.

## Live Application

https://skyleax-task-10-admin.shanumiftikhar61.workers.dev
- Bootstrap setup is one-time and intentionally requires a secret only available outside source control.
- Automated tests run in Miniflare/Cloudflare test runtime and live HTTP verification is additionally required after deployment.
