# ADR-0008: Frontend stack — TailGrids, goey-toast, oidc-client-ts and TanStack Query

| Field | Value |
|---|---|
| Status | **Accepted** |
| Date | 2026-12-13 |
| Deciders | ChamathDilshanC |
| Implementation | Implemented in `quizora-frontend`; verified locally against the backend's Docker Compose stack (mock sign-in, S3Mock, stub model provider); not deployed |

## Context

The first design proposed Next.js with shadcn/ui and Sonner toasts. Before implementation, the maintainer chose [TailGrids](https://tailgrids.com/docs/get-started/quick-start) as the component library and [goey-toast](https://goey-toast.vercel.app/) for alerts and toasts, with a white, documentation-style look.

The frontend also needs:

- the Cognito authorization code flow with PKCE ([ADR-0005](0005-cognito-authentication.md)) without a backend-for-frontend;
- polling for long-running document and quiz jobs;
- strict separation from answers before submission.

## Decision

- **Framework:** Next.js 16 App Router with Cache Components, React 19, TypeScript strict, Tailwind CSS 4.
- **Components:** TailGrids, added through its CLI into `src/components/tailgrids/` and styled only through semantic tokens. Built on React Aria and Base UI, which provide keyboard and screen-reader behaviour. Icons from `@tailgrids/icons`.
- **Feedback:** goey-toast, wrapped by `src/lib/notify.ts`.
- **Sign-in:** `oidc-client-ts` in the browser. Tokens live in `sessionStorage` and access tokens are refreshed on demand with the refresh token. Signed-in pages render only in the browser (`use(browser())`) and opt out of Next.js instant-navigation validation (`instant = false`).
- **Server state:** TanStack Query, polling every 2 s while a document or quiz is processing.
- **Tests:** Vitest, Testing Library and jsdom.

## Alternatives considered

| Alternative | Trade-off |
|---|---|
| shadcn/ui + Sonner (original proposal) | Widely used; not the maintainer's chosen library or look. |
| Amplify Auth / NextAuth for sign-in | Amplify adds a large dependency for one flow; NextAuth issues its own session, which the API cannot verify without a backend-for-frontend. |
| Tokens in cookies via a Next.js server route | Protects against token theft through XSS, but adds a server component to deploy and CSRF handling; the API is bearer-token only. Revisit if a backend-for-frontend is added. |
| SWR or hand-written fetch hooks | SWR is fine; TanStack Query's mutation and polling controls fit the job-status flows better. |

## Consequences

- Generated TailGrids files are not edited by hand; ESLint relaxes one rule (`no-empty-object-type`) for that folder only.
- `sessionStorage` tokens are readable by any script on the page, so XSS prevention matters: no `dangerouslySetInnerHTML`, React escaping only, and security headers from `next.config.ts`. A Content-Security-Policy is still Proposed.
- Signed-in pages are not server-rendered; the first paint shows a skeleton. This is acceptable for an authenticated study tool and keeps the deployment static-friendly.
- Light theme only; a dark theme needs a second token set.
- `docs/DESIGN_SYSTEM.md` documents the implemented tokens and components.
