# VisionHack Submission Portal

**VisionHack 2026** · React Router 7 · Node.js · SQLite

[Local setup](#local-setup) · [Configuration](#configuration) · [CI and deployment](#deployment) · [Schema](sqlite/schema.sql)

The portal takes a team from its first invitation to a reviewed submission. Admins invite campus leads, campus leads invite team leads, and coordinators review entries across institutions.

Admins open and close event phases from a single configuration screen.

![VisionHack 2026 submission portal sign-in page, rendered locally](docs/sign-in.webp)

## Roles

| Role | Can do |
| --- | --- |
| `admin` | Everything: invite campus leads, shortlist, transition teams, export, open and close phases |
| `coordinator` | Review and shortlist teams across institutions, filterable by district |
| `institution` | Campus-scoped oversight of its own teams and shortlisting |
| `lead` | Register their team, submit the questionnaire and the idea, track status |

Every route loader and action checks the role server-side. The team detail route is shared and scoped by loader, not by hiding UI.

## Phases

The event runs as four gated phases, toggled from `admin/config` and enforced server-side:

1. **Registration** — campus leads invite team leads
2. **Questionnaire** — teams submit their questionnaire
3. **Nomination** — campus leads shortlist teams
4. **Submission** — teams submit their idea

A team moves `invited → registered → shortlisted → submitted → selected | rejected | withdrawn`. The allowed transitions and the roles permitted to make them live in one state machine (`app/lib/transitions.ts`), so a lead cannot shortlist their own team and a coordinator cannot submit on a team's behalf.

## Stack

- **React Router v7** in framework mode (SSR, nested layouts, resource routes for the API)
- **React 19**, **Tailwind v4**, Radix UI, `lucide-react`
- **SQLite** via `better-sqlite3` for application records; uploaded documents live on a separate filesystem volume
- **Zod** + `react-hook-form` for every form, validated again on the server
- **Sentry** for server errors, **Resend** for status-change email
- **Biome** for lint and format, **Vitest** for unit tests, **Playwright** for end-to-end

## Local setup

Use Node.js **22.18.0 or newer** and npm. No external database service is required.

```bash
npm ci
cp .env.example .env          # edit the copy before starting
# Set APP_JWT_SECRET to a fresh value and UPLOADS_DIR to a writable directory.
npm run dev                   # http://localhost:5173
```

The [database layer](app/lib/db.server.ts) creates the parent directory and applies [the SQLite schema](sqlite/schema.sql) on first access. An empty database does not contain event accounts. Use `npm run seed:test` only with disposable test data: it clears tables.

> **Migrating an older installation?** `postgres/` and the PocketBase → PostgreSQL → SQLite scripts are historical migration material. They are not startup steps. Rehearse migrations on a separate copy and verify both records and files.

## Configuration

| Variable | Purpose |
| --- | --- |
| `SQLITE_PATH` | SQLite file, default `./data/portal.db`. Use persistent storage outside development. |
| `APP_JWT_SECRET` | HS256 signing key for session and password-reset tokens, at least 32 bytes |
| `UPLOADS_DIR` | Required root of the submission-file volume |
| `APP_URL` | Public base URL, used to build absolute links in email. **Required in production** |
| `ALLOWED_ORIGINS` | Comma-separated allowed `Origin` values. **Required in production** |
| `RESEND_API_KEY` | Transactional email; skipped with a console warning when unset |
| `SENTRY_DSN` | Optional error reporting |
| `TRUST_PROXY_HEADERS` | **Required in production.** Set to `1` behind a trusted proxy so per-IP rate limiting can read the client address |

## Tests

```bash
npm run typecheck     # react-router typegen + tsc -b
npm test              # Vitest
npm run test:integration  # real SQLite in a temporary directory
npm run lint          # Biome
npm run test:e2e      # Playwright
```

The [CI workflow](.github/workflows/ci.yml) also exercises the SQLite data layer and starts the container to check `/api/health`, the server-rendered login page and its stylesheet.

## Deployment

The [Dockerfile](Dockerfile) builds a Node 22 SSR image. The [Compose example](docker-compose.yml) mounts the database directory at `/app/data` and documents at `/app/uploads`. Adjust both host paths for your installation. Keep the database and uploads together when moving or restoring an event.

- **Delivery:** the [deploy workflow](.github/workflows/deploy.yml) requests a Dokploy deployment after successful CI on an eligible branch. A webhook acknowledgement is not a check of which revision is live. Verify the running release separately.
- **Recovery:** pause submissions for a consistent snapshot of both stores. Use SQLite online backup or `VACUUM INTO`, not a file copy of a live WAL database. Restore into isolated paths, check database integrity and confirm a known submission opens with its attachment before switching over.

## Security notes

- Sessions are an httpOnly cookie with a one-hour lifetime; the role is read from the JWT claims and re-checked against the live user row on every request.
- Every mutating action goes through a `secureAction` wrapper that validates the request origin, parses and validates the form against a Zod schema, and re-checks the session and role before the handler runs.
- Login and password reset are rate-limited per account and, when the client address is known, per IP. `TRUST_PROXY_HEADERS=1` is required in production: without it the per-IP bucket is skipped rather than shared by every client.
- A completed password reset invalidates every other session, because session tokens are bound to the current password hash.
- Uploads are restricted to PDF and PowerPoint, capped at 10 MB, and validated server-side before they are written to the uploads volume.

## License

[MIT](LICENSE) © 2026 Sourav P Bijoy
