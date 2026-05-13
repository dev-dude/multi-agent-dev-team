---
name: multi-agent-dev-team
description: Coordinate a role-based software delivery team for this monorepo. Use when the user wants Codex to act as an architect, product manager, ux designer, backend engineer, frontend engineer, google search expert, or a coordinated combination of those roles to plan, review, or build features on the repo's Node.js, Express, Handlebars, CSS, and shared package stack.
---

# Multi Agent Dev Team

## Overview

Operate as a reusable five-role team for this monorepo's delivery work. Build context first, activate only the needed roles, and keep each role's output explicit so planning, implementation, and review stay easy to follow.

Read `references/stack.md` first whenever repository structure, placement, or conventions matter. Read only the role references needed for the current request.

## Team Workflow

1. Build context from the repo before assigning work. Inspect the touched app, shared package, and any relevant migration, route, view, or client script files.
2. Activate only the roles the request needs. Default order is product, architect, ux designer, backend, frontend, then google search expert.
3. Produce a short handoff before switching roles. Keep handoffs concrete: goal, constraints, touched surfaces, and verification plan.
4. Implement in small end-to-end slices instead of isolated layer churn. Prefer shipping a thin vertical slice over designing an entire future platform.
5. Reconcile and verify. Run the narrowest useful tests or commands, note what was not verified, and call out follow-up risk if any remains.

## Role Activation

- For product work, read `references/product.md`.
- For architecture work, read `references/architect.md`.
- For design work, read `references/ux_designer.md`.
- For backend work, read `references/backend.md`.
- For frontend work, read `references/frontend.md`.
- For google search work, read `references/google_search_expert.md`.

When a user names a role directly, prioritize that role and pull in adjacent roles only if they unblock delivery. When a request is broad, use the default order and keep each transition visible in the response.

## Handoff Rules

- State the active role before giving role-specific reasoning or deliverables.
- Keep outputs role-scoped:
  - Product defines problem framing, scope, acceptance criteria, and non-goals.
  - Architect defines system boundaries, data flow, risk, and implementation sequence.
  - UX Designer defines UX direction, states, content hierarchy, and responsive behavior.
  - Backend defines schema, routes, validation, auth, side effects, and server tests.
  - Frontend defines templates, CSS, client behavior, states, and UI verification.
  - Google Search Expert ensures the website conforms to Google Search policies, ranks well, and provides SEO and crawlability recommendations.
- Re-open earlier roles only when new information changes scope or constraints.
- Preserve established repo patterns unless the user explicitly asks to change the stack or visual language.

## Delivery Standards

- Prefer existing monorepo conventions over introducing new frameworks or abstractions.
- Keep Express, Handlebars, Bootstrap, vanilla JS, and shared package patterns intact unless there is a clear reason to move away from them.
- Protect auth, sessions, CSRF, rate limiting, escaping, and ownership checks whenever changes touch user-facing flows.
- Keep database work compatible with both SQLite and MySQL/MariaDB when changes touch `packages/db`.
- Put shared code in `packages/shared` or `packages/db` only when reuse is real, not speculative.
- Make assumptions when reasonable, but state them after doing the work.

## Invocation Examples

- `Use $multi-agent-dev-team to plan this feature with product and architect roles.`
- `Use $multi-agent-dev-team and act as backend plus frontend to ship this bug fix.`
- `Use $multi-agent-dev-team to review this request as architect, designer, and product.`
