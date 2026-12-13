# Quizora AI — Design System

| Field | Value |
|---|---|
| Document | `docs/DESIGN_SYSTEM.md` |
| Author | ChamathDilshanC |
| Created | 2026-12-09 |
| Last Modified | 2026-12-13 |
| Status | **Implemented** in `quizora-frontend` (tokens, components, screens); not deployed |

This document governs implementation-level UI: tokens, components, states, and accessibility for `quizora-frontend`. It is not a Brand Book. No Brand Book exists or is authorized (see [AGENTS.md](../AGENTS.md), Brand Book section).

The source of truth for values is the frontend code: tokens in `frontend/src/app/globals.css`, components in `frontend/src/components/`. This document must match them; update both together.

---

## 1. Product design principles

1. **Focus on learning.** One task per screen; the quiz page shows one question at a time without navigation chrome.
2. **Trust through sources.** Every answer explanation shows the passage from the user's own document it came from.
3. **Clear system status.** Long-running work (processing, generating) always shows progress and what happens next.
4. **Accessible by default.** Keyboard, screen-reader, contrast, and reduced-motion support are requirements, not extras.
5. **Calm and consistent.** White surfaces, neutral greys, near-black primary actions; colour is reserved for status and never the only signal.

## 2. Visual direction (Implemented)

- White-first, documentation-style layout: thin top bar, left sidebar on large screens, a centred content column, generous whitespace. Primary actions are near-black buttons.
- No logo or approved identity exists; the text wordmark "Quizora **AI**" (the suffix muted) is used.
- Components come from [TailGrids](https://tailgrids.com/docs/get-started/quick-start) and are styled through tokens only.

## 3. Design tokens (Implemented)

CSS variables in `:root`, exposed to Tailwind CSS 4 through `@theme inline` (for example `bg-primary`, `text-muted-foreground`). Components use semantic tokens only, never raw palette values.

### 3.1 Semantic colour tokens

| Token | Value (oklch) | ≈ sRGB | Use |
|---|---|---|---|
| `--background`, `--card`, `--popover` | `1 0 0` | `#FFFFFF` | Page, cards, menus |
| `--title` | `0.145 0 0` | `#0A0A0A` | Headings, strong text |
| `--foreground` | `0.37 0 0` | `#404040` | Body text |
| `--muted` / `--secondary` | `0.97 0 0` | `#F5F5F5` | Subtle surfaces, source passages |
| `--accent` | `0.96 0 0` | `#F5F5F5` | Hover surfaces |
| `--muted-foreground` | `0.52 0 0` | `#696969` | Secondary text |
| `--border` | `0.922 0 0` | `#E5E5E5` | Borders, dividers |
| `--input` | `0.87 0 0` | `#D4D4D4` | Input and dropzone borders |
| `--primary` | `0.205 0 0` | `#171717` | Primary actions, selected option, answered question |
| `--primary-foreground` | `0.985 0 0` | `#FAFAFA` | Text on primary |
| `--ring` | `0.205 0 0` | `#171717` | Focus outline |
| `--success` | `0.527 0.154 150.069` | `#008236` | Correct answer, ready |
| `--warning` | `0.555 0.163 48.998` | `#BB4D00` | Processing, limits |
| `--destructive` | `0.505 0.213 27.518` | `#C10007` | Incorrect answer, errors |
| `--info` | `0.488 0.243 264.376` | `#1447E6` | Informational alerts |

Status colours each have a white `*-foreground` token.

### 3.2 Measured contrast (WCAG 2.2)

Computed from the token values above (oklch → sRGB, WCAG relative luminance) on 2026-12-13:

| Pair | Ratio | Requirement |
|---|---|---|
| `--foreground` on `--background` | 10.43:1 | ≥ 4.5 ✓ |
| `--title` on `--background` | 19.79:1 | ≥ 4.5 ✓ |
| `--muted-foreground` on `--background` | 5.51:1 | ≥ 4.5 ✓ |
| `--muted-foreground` on `--muted` | 5.05:1 | ≥ 4.5 ✓ |
| `--primary-foreground` on `--primary` | 17.16:1 | ≥ 4.5 ✓ |
| `--success` on `--background` | 4.94:1 | ≥ 4.5 ✓ |
| `--warning` on `--background` | 5.05:1 | ≥ 4.5 ✓ |
| `--destructive` on `--background` | 6.42:1 | ≥ 4.5 ✓ |
| `--info` on `--background` | 6.82:1 | ≥ 4.5 ✓ |
| `--ring` on `--background` | 17.91:1 | ≥ 3 ✓ |
| `--input` on `--background` | 1.48:1 | ≥ 3 ✗ — see §14 known gaps |

### 3.3 Theme strategy

- **Light theme only.** `html { color-scheme: light }`, and Tailwind's `dark:` variant is bound to an explicit `.dark` class that the app never sets, so the operating-system setting cannot switch TailGrids components to dark styles.
- A dark theme would need a `.dark` token set and a theme switch (Open Question).

## 4. Typography

- Font: **Geist** (sans) and **Geist Mono** via `next/font/google`, fallback `ui-sans-serif, system-ui, sans-serif`.

| Role | Implementation |
|---|---|
| Landing headline | `text-4xl` → `sm:text-5xl`, semibold, tight tracking |
| Page title (H1) | 28 px → `sm:text-3xl` (30 px), semibold, `--title` |
| Section heading | `text-base`–`text-lg`, semibold |
| Body | 16 px / 24 px |
| Question text | `text-lg`–`text-xl`, semibold |
| Small / caption | 14 px and 12 px, `--muted-foreground` |

- Source passages: same font, `--muted` background, preserved line breaks.

## 5. Spacing and layout

- 4 px base unit (Tailwind spacing scale).
- Signed-in shell: sticky 56 px header, 256 px sidebar from `lg`, content column `max-w-4xl` (896 px).
- Quiz player (focus layout): `max-w-3xl` (768 px) column with a minimal header.
- Landing page: `max-w-6xl` hero, `max-w-2xl` reading column.

## 6. Radii and elevation

| Token | Value | Use |
|---|---|---|
| `--radius` | 0.625 rem (10 px) | Base radius; TailGrids derives button, input and card radii |
| `rounded-lg` / `rounded-xl` / `rounded-2xl` | 8 / 12 / 16 px | Tiles, cards, dropzone and dialogs |

Elevation: borders first. `--shadow-xs`…`--shadow-3xl` are defined (from TailGrids); the UI uses `shadow-xs` on tiles and larger shadows for menus, dialogs and toasts only.

## 7. Responsive breakpoints

Tailwind defaults: `sm` 640 px, `md` 768 px, `lg` 1024 px, `xl` 1280 px. Mobile-first.

- Below `lg` the sidebar is replaced by a menu button that opens a TailGrids `Sheet`.
- Below `md` the history table becomes a list.

## 8. Navigation patterns

- Header: wordmark, Dashboard / Documents / Quizzes / History, a near-black **New** (upload) button and the account menu (initials avatar, sign out).
- Sidebar (`lg` and up): workspace links and the six most recent documents with a status dot.
- Breadcrumbs above page titles on nested pages.
- The quiz page uses the `(focus)` layout: no navigation, a header with **Exit** (confirms before leaving when answers exist), quiz title, difficulty, "n / total" and a progress bar.

## 9. Component inventory (Implemented)

TailGrids primitives in `src/components/tailgrids/` (generated by the CLI, not edited): alert, alert-dialog, avatar, badge, breadcrumbs, button, card, dialog, dropdown, field, input, label, native-select, pagination, progress, radio-input, scroll-area, separator, sheet, skeleton, spinner, table, tabs, text-area, text-field, tooltip. Icons: `@tailgrids/icons`.

| Component | Location | Base | Notes |
|---|---|---|---|
| SiteHeader, SidebarNav, UserMenu, PageHeader, Wordmark | `layout/` | Button, Sheet, Dropdown, Avatar, Breadcrumbs | Shell and navigation |
| AuthGate | `auth/` | Alert, Spinner | Browser-only; redirects to sign-in |
| FileDropzone | `documents/` | React Aria `DropZone` + `FileTrigger` | Drag and drop or picker; shows type and size limits |
| DocumentIcon | `documents/` | — | Decorative file-type tile |
| StatusBadge, StatusDot | `status/` | Badge | Icon + text for every status |
| JobProgress | `status/` | Progress, Spinner | Stage text in a polite live region |
| QuizConfigForm | `quiz/` | RadioGroup tiles, TextField | Count, difficulty, optional topic |
| QuestionCard | `quiz/` | React Aria `RadioGroup` | Four lettered tiles, arrow-key navigation |
| QuestionNavigator | `quiz/` | — | Numbered buttons with answered state in the accessible name |
| QuizPlayer | `quiz/` | AlertDialog | Draft saved per tab, keyboard shortcuts, confirm before submit |
| QuizListItem | `quiz/` | Button, StatusBadge | Start, retry or view progress |
| ScoreRing, ScorePill | `results/` | — | Score with tone (success ≥ 80 %, warning ≥ 50 %, else destructive) |
| AnswerReview, SourcePassage | `results/` | Badge | "Your answer" / "Correct answer" badges, explanation, source |
| EmptyState, ErrorState, ListSkeleton, PageSkeleton | `feedback/` | Alert, Skeleton | Every page's empty, error and loading states |
| Pager | `feedback/` | Pagination | Converts 0-based API pages to 1-based UI pages |
| Toasts | `lib/notify.ts` | goey-toast `GooeyToaster` | Bottom right, light theme, close button, no sound |

## 10. Component states

Interactive components define default, hover, focus-visible, active, disabled and loading. Answer tiles additionally define selected, correct (results only) and incorrect (results only).

| State | Visual | Non-colour cue |
|---|---|---|
| Selected | `--primary` border, filled letter tile | Screen-reader "(selected)"; radio semantics |
| Answered (navigator) | Filled `--primary` button | Accessible name "Question n, answered" |
| Current (navigator) | 2 px ring | `aria-current="step"` |
| Correct | `--success` border and tint | Check icon + "Correct answer" badge |
| Incorrect (user's choice) | `--destructive` border and tint | Cross icon + "Your answer" badge |
| Disabled | Reduced opacity | Native/React Aria disabled state |
| Loading | Spinner or skeleton | `role="status"`, labelled spinners |

## 11. Forms and validation

- Labels always visible; helper text under the field; errors below the field.
- Upload: type (PDF, DOCX, TXT, Markdown) and size (20 MB) are shown before picking and checked before any request.
- Quiz topic: optional, at most 200 characters.
- Server validation errors (Problem Details `detail`) are shown in an inline alert or toast.

## 12. Notifications and feedback

- **goey-toast** for non-blocking feedback: upload complete, document ready or failed, quiz ready, submission errors. Error toasts add "Ref: `traceId`" when the API returned one.
- Inline alerts for blocking problems: failed processing (with retry), daily limit reached (with reset time from `Retry-After`), sign-in unavailable.
- Long-running processes show the backend's stage text: "Extracting text", "Creating embeddings", "Selecting passages", "Writing questions".

## 13. Motion and reduced motion

- Short colour and opacity transitions only; toasts animate through goey-toast (`framer-motion`).
- `prefers-reduced-motion: reduce` shortens all CSS animations and transitions to ~0 ms, and `MotionConfig reducedMotion="user"` disables toast motion.

## 14. Accessibility

- Target WCAG 2.2 AA.
- Skip link to `#main`; landmarks (`header`, `nav`, `main`); one H1 per page; page titles "`<page>` · Quizora AI".
- Visible focus: an unlayered `:focus-visible, [data-focus-visible]` rule draws a 2 px `--ring` outline with 2 px offset, overriding the `outline-none` some TailGrids primitives set.
- Keyboard: Tab between controls; arrow keys inside option groups; in the quiz player `1`–`4` or `A`–`D` select an answer and `←`/`→` move between questions (ignored while typing in a text field).
- Live regions: processing progress and loading states are announced politely.
- Correctness and status are shown with text and icons in addition to colour.

**Known gaps**

- The `--input` border (1.48:1) is below the 3:1 non-text contrast target for input boundaries. Fields keep visible labels and placeholders, but the boundary itself is faint. Open Question: darken `--input` or accept the trade-off for the light visual style.
- No automated accessibility test (axe-core) and no Playwright E2E suite yet.

## 15. Screen inventory (Implemented)

| Screen | Route | Purpose |
|---|---|---|
| Landing | `/` | Explain the product, sign in |
| Sign-in callback | `/auth/callback` | Finish the OIDC redirect |
| Dashboard | `/dashboard` | Counts, recent documents and results |
| Documents | `/documents` | List documents, upload new |
| Upload | `/documents/new` | Dropzone, upload progress, cancel |
| Document detail | `/documents/[id]` | Status, retry, quizzes for this document |
| Generate quiz | `/documents/[id]/quiz/new` | Quiz configuration |
| Quizzes | `/quizzes` | All quizzes with status |
| Quiz | `/quizzes/[id]` | Generation progress, then answer questions |
| Results | `/attempts/[id]` | Score and answer review |
| History | `/history` | Past attempts |
| Not found / error | — | Friendly 404 and error boundary with retry |

## 16. User flows

```mermaid
flowchart TD
    L["Landing"] -->|Sign in| S["Identity provider"] --> DB["Dashboard"]
    DB --> A["Documents"]
    A -->|Upload| B["Upload + progress"]
    B --> C["Document detail (processing)"]
    C -->|READY| C2["Document detail"]
    C -->|FAILED| E["Error state with retry"]
    C2 -->|Generate| D["Quiz configuration"]
    D -->|"GENERATING → READY"| F["Quiz"]
    F -->|Submit| G["Results"]
    G -->|Retake| F
    G --> H["History"]
    H -->|Open attempt| G
```

## 17. Component structure

```text
src/components/
├── tailgrids/     # Generated by the TailGrids CLI — add with `npx @tailgrids/cli@latest add <name>`, do not edit
├── auth/          # AuthGate
├── documents/     # FileDropzone, DocumentIcon
├── feedback/      # EmptyState, ErrorState, skeletons, Pager
├── landing/       # Sign-in actions
├── layout/        # SiteHeader, SidebarNav, UserMenu, PageHeader, Wordmark
├── providers/     # Query client, auth, router, toaster
├── quiz/          # QuizConfigForm, QuestionCard, QuestionNavigator, QuizPlayer, QuizListItem
├── results/       # ScoreRing, AnswerReview, SourcePassage
└── status/        # StatusBadge, JobProgress
```

Reusable components have TSDoc describing purpose, props, state, side effects, and accessibility behaviour (see [CODING_STANDARDS.md](CODING_STANDARDS.md)).

## 18. Design consistency checklist

- [ ] Uses semantic tokens only; no raw hex values in components.
- [ ] Uses or composes TailGrids components before writing new primitives.
- [ ] Loading, empty, success, and error states designed.
- [ ] Keyboard operable with visible focus.
- [ ] Contrast checked for text and UI components.
- [ ] Correctness and status not conveyed by colour alone.
- [ ] Layout checked at 375, 768, and 1280 px.
- [ ] Reduced motion respected.
- [ ] Feedback goes through `notify` (goey-toast) or an inline alert.
- [ ] Never displays correct answers before submission.
