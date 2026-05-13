# Stack Snapshot

Read this file before choosing file locations, abstractions, or verification commands.

## Repository Shape

- Use the workspace layout from the repo root: `apps/*` and `packages/*`.
- Treat each app as an independently deployable surface and each package as shared infrastructure.
- Expect the most active app surfaces to live in `apps/web` and `apps/quickpad`.

## Runtime and Language

- Use Node.js 18+ conventions.
- Expect CommonJS modules with `require(...)` and `module.exports`.
- Prefer small, explicit modules over framework-heavy patterns.

## Server Patterns

- Build web servers with Express.
- Use `express-handlebars` for server-rendered HTML.
- Keep security middleware in place: `helmet`, sessions, cookies, CSRF, and rate limiting where already present.
- Follow the app's existing route split instead of inventing a new layer if the current app already organizes `routes/`, `middleware/`, `lib/`, and `views/`.

## Frontend Patterns

- Prefer server-rendered `.hbs` templates first.
- Use Bootstrap 5 plus app-local CSS in `public/css/`.
- Use small page-specific scripts in `public/js/` instead of large client frameworks.
- Keep progressive enhancement in mind: render useful HTML before adding client behavior.

## Data Patterns

- Route persistent data access through `packages/db`.
- Add schema changes under `packages/db/migrations/`.
- Keep SQL and migration behavior compatible with both SQLite and MySQL/MariaDB where possible.
- Add reusable validation or utility logic to `packages/shared` only when more than one app benefits.

## Current Repo Signals

- `apps/web` is the main monitoring product and uses Express, Handlebars, sessions, CSRF, and public marketing or dashboard views.
- `apps/quickpad` is an anonymous collaborative markdown app with Express, Handlebars, websockets, and focused tests.
- `packages/db` exposes connection helpers, migrations, and query helpers.
- `packages/shared` contains validation and reusable domain helpers.

## Verification Commands

- Use `npm run dev` for the default web app workflow at the repo root when relevant.
- Use `npm run dev --workspace=apps/quickpad` for Quickpad work.
- Use `npm run migrate` when a change requires database migrations.
- Use `npm run test --workspace=apps/quickpad` for the Quickpad test suite.
- If a touched surface has no dedicated test command, say so clearly and verify with the closest practical command or targeted manual inspection.
