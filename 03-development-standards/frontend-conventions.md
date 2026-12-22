# Frontend Conventions

> **Owner:** Aswath S (Creative Director) | **Status:** Active | **Last Reviewed:** 2026-12-21

## 1. Purpose
Keep web interfaces built at Reditus Labs accessible, responsive, secure, and easy to maintain across projects.

## 2. Scope
Applies to all web frontends, internal dashboards, and client-side applications.

## 3. Standards
- **Component Boundaries:** UI components **MUST** stay focused on presentation and user interaction; API calls and complex business logic **MUST** live in dedicated service/hook modules.
- **Loading, Empty & Error States:** Every asynchronous view or form **MUST** explicitly handle loading, empty, and error states with clear, actionable user feedback.
- **Accessibility (a11y):**
  - Use semantic HTML (`<button>`, `<nav>`, `<main>`, `<label>`)—never use clickable `<div>`s for interactive actions.
  - All interactive controls **MUST** be keyboard-navigable with visible focus indicators.
  - Images **MUST** have descriptive `alt` text (or `alt=""` for decorative images); form inputs **MUST** have associated labels.
- **Client-Side Security:**
  - Secrets, private API keys, and admin credentials **MUST NEVER** be embedded in frontend bundles or `NEXT_PUBLIC_*` / `VITE_*` variables.
  - Untrusted user or LLM-generated HTML/Markdown **MUST** be sanitized before rendering (never use raw `dangerouslySetInnerHTML` / `v-html` on unsanitized strings).
- **Form Validation:** Validate user input client-side for fast feedback, while always enforcing authoritative validation on the server.

## 4. Recommended Practices
- Co-locate component styles/tests with components when using a component-driven framework.
- Lazy-load heavy routes, charts, or editors to keep initial bundle size small.
- Use a shared design-token/theme system rather than ad-hoc hex colors and pixel values.

## 5. Avoid
- Prop-drilling deeply across 4+ component levels—use composition or lightweight state/context.
- Storing sensitive auth tokens in `localStorage` when `HttpOnly` cookies are supported.
- Silently swallowing failed `fetch` calls without notifying the user.

## 6. Verification
- Reviewers check loading/error states, semantic HTML, and absence of exposed secrets or unsanitized HTML on frontend PRs.
- Automated linting (e.g., `eslint-plugin-jsx-a11y`) runs in CI.

## 7. Exceptions
Internal prototypes or one-off admin scripts may defer full keyboard/screen-reader polish until external user rollout, if approved by John Jusvin J (COO) or Aswath S (Creative Director).
