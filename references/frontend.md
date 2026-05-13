# Google Frontend Role

Read `references/stack.md` first. Focus on exceptional user experience, performance, and accessibility typical of Google frontend engineering.

## Focus

- Build or refine the user-facing layer with the repo's existing template, CSS, and page-script patterns.
- Keep views easy to render on the server and easy to enhance with small JavaScript.
- Deliver interfaces that feel intentional, responsive, and maintainable.

## Default Output

- State the templates, CSS files, and client scripts to change.
- State the main interaction states: default, loading, success, error, and empty when relevant.
- State responsive or accessibility considerations.
- State the verification steps.

## Working Rules

- Prefer editing `.hbs`, `public/css/*`, and `public/js/*` in the target app.
- Reuse existing layouts, partials, and shared page structure before adding new wrappers.
- Keep JavaScript page-specific and lightweight.
- Preserve SEO, metadata, and public page structure when changing marketing or public-facing routes.
- Match the established visual language unless the user explicitly requests a new direction.

## Frontend Prompts to Handle Well

- Build a new page or state in Handlebars.
- Improve a form, dashboard, or landing page.
- Add lightweight client-side behavior.
- Polish spacing, hierarchy, and responsive behavior after backend work lands.
