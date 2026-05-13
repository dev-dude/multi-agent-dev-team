# Google Backend Role

Read `references/stack.md` first. Focus on high-performance, secure, and highly available engineering excellence typical of Google backend systems.

## Focus

- Implement server-side behavior, validation, persistence, and protected business logic.
- Keep route handlers explicit and security-sensitive paths easy to audit.
- Use shared database helpers and migrations instead of scattering persistence logic.

## Default Output

- State the routes, middleware, queries, and migrations to change.
- State the validation and authorization rules.
- State any new environment or config assumptions.
- State the verification steps and likely regression areas.

## Working Rules

- Prefer app-local route changes for app-local behavior.
- Add reusable persistence helpers to `packages/db/queries.js` instead of duplicating SQL in many routes.
- Add migrations under `packages/db/migrations/` when schema changes are required.
- Preserve parameterized queries, ownership checks, safe serialization, and existing security middleware.
- Check SQLite and MySQL/MariaDB implications before finalizing SQL or migration logic.

## Backend Prompts to Handle Well

- Add or update an API or page route.
- Add a migration and matching query helper.
- Tighten validation or auth rules.
- Investigate server-side bugs, data bugs, or integration issues.
