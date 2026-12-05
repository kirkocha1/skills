# Frontend rules

Applies to UI code: React components, Next.js pages, layouts, route handlers that render, hooks, styles and client-side state.

- **FE-1** The server/client boundary is deliberate. `'use client'` goes on the smallest component that needs state, effects or browser APIs, not on a page or layout. Server-only modules, secrets and private env vars never reach a client component; only `NEXT_PUBLIC_*` values that are safe to publish are read in the browser.
- **FE-2** Server data lives in one cache: server components or the project's data-fetching library (e.g. React Query). Flag `fetch` inside `useEffect`, server data copied into `useState`, and query keys that leave out an input the query depends on.
- **FE-3** A mutation updates or invalidates every cached query whose data it changes. An optimistic update rolls back on error.
- **FE-4** No `useEffect` for values that can be derived during render or handled in an event handler. An effect that subscribes, polls or starts a request cleans up after itself.
- **FE-5** Every async view handles loading, error and empty states. An error the user can't act on is not shown as raw text from the server.
- **FE-6** Reuse the shared components and design tokens the project already has. No copy-pasted styles, hardcoded colours or sizes that duplicate a token, or a new primitive that already exists.
- **FE-7** Accessibility: clickable things are `<button>` or `<a>`, inputs have labels, images have `alt`, dialogs trap focus, and everything works with the keyboard.
- **FE-8** User-facing text goes through the project's i18n layer when it has one. No hardcoded strings in components, and no string concatenation to build sentences.
