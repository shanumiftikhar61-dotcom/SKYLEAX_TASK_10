# Deployment Guide

## Predeployment

1. Authenticate Wrangler:

   ```powershell
   npx.cmd wrangler login
   npx.cmd wrangler whoami
   ```

2. Install and verify:

   ```powershell
   npm.cmd install
   npm.cmd run typecheck
   npm.cmd test
   npm.cmd run build
   npm.cmd audit
   ```

## Separate Task 10 D1 Database

Create a database, not the Task 09 database:

```powershell
npx.cmd wrangler d1 create skyleax-task-10
```

Put the returned database ID in `wrangler.jsonc` under the `DB` binding. Apply migrations:

```powershell
npx.cmd wrangler d1 migrations apply skyleax-task-10 --remote
```

## Worker Secret

Generate a random one-time token locally and submit it only through Wrangler prompt input:

```powershell
npx.cmd wrangler secret put ADMIN_BOOTSTRAP_TOKEN
```

Set the authorized administrator email in `wrangler.jsonc` under `vars.ADMIN_EMAIL`. Do not place passwords or tokens in source files.

## Deploy

```powershell
npm.cmd run deploy
```

## Verification

Verify:

- HTTPS root page loads.
- `/api/health` returns `{ "status": "ok" }`.
- `/api/auth/status` identifies setup state.
- protected APIs reject anonymous requests.
- bootstrap/login/logout function.
- CRUD and D1 persistence function.
- security headers are present.

The live URL is to be recorded in `docs/FINAL_REPORT.md` after verified deployment.

## Actual Task 10 Deployment

- Worker: `skyleax-task-10-admin`
- D1 database: `skyleax-task-10`
- D1 database ID: `19c5f5aa-a217-41be-8db8-eb460ee72d42`
- Live URL: https://skyleax-task-10-admin.shanumiftikhar61.workers.dev
- Remote migration: `0001_initial_schema.sql` applied successfully
- Bootstrap secret: stored in Cloudflare Worker secret storage

## Administrator Password Recovery

Password recovery is performed through `POST /api/auth/password-reset` while a temporary `ADMIN_PASSWORD_RESET_TOKEN` secret is configured. The secret is deleted immediately after the live reset and login verification succeed.
