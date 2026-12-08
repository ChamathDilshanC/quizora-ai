# Quizora AI — Design System

| Field | Value |
|---|---|
| Document | `docs/DESIGN_SYSTEM.md` |
| Author | ChamathDilshanC |
| Created | 2026-12-09 |
| Last Modified | 2026-12-09 |
| Status | **Proposed** — no UI, tokens, or components implemented yet |

This document governs implementation-level UI: tokens, components, states, and accessibility for `quizora-frontend`. It is not a Brand Book. No Brand Book exists or is authorized (see [AGENTS.md](../AGENTS.md), Brand Book section).

All values below are proposals and must be confirmed when the frontend is scaffolded. Once implemented, the Tailwind configuration and CSS variables are the source of truth and this document must match them.

---

## 1. Product design principles

1. **Focus on learning.** One task per screen; the quiz page shows one question at a time without distractions.
2. **Trust through sources.** Every answer explanation shows where it came from in the user's own document.
3. **Clear system status.** Long-running work (processing, generating) always shows progress and what happens next.
4. **Accessible by default.** Keyboard, screen-reader, contrast, and reduced-motion support are requirements, not extras.
5. **Calm and consistent.** Neutral surfaces, one accent color, consistent spacing; color is never the only signal.

## 2. Brand and visual direction (Proposed)

- Clean, academic, friendly. Neutral backgrounds with a single indigo accent.
- No logo or approved identity exists yet; use the text wordmark "Quizora AI" in the primary font.
- Base component styling: shadcn/ui defaults, adjusted through tokens only.

## 3. Design tokens

Implement tokens as CSS variables consumed by Tailwind (shadcn/ui convention). Components use semantic tokens only, never raw palette values.

### 3.1 Semantic color tokens (Proposed)

| Token | Light | Dark | Use |
|---|---|---|---|
| `--background` | `#FFFFFF` | `#0B0F19` | Page background |
| `--foreground` | `#0F172A` | `#E2E8F0` | Primary text |
| `--muted` | `#F1F5F9` | `#1E293B` | Subtle surfaces |
| `--muted-foreground` | `#475569` | `#94A3B8` | Secondary text |
| `--card` | `#FFFFFF` | `#111827` | Cards, panels |
| `--border` | `#E2E8F0` | `#1F2937` | Borders, dividers |
| `--primary` | `#4F46E5` | `#818CF8` | Primary actions, selected option |
| `--primary-foreground` | `#FFFFFF` | `#0B0F19` | Text on primary |
| `--ring` | `#4F46E5` | `#A5B4FC` | Focus ring |
| `--success` | `#15803D` | `#4ADE80` | Correct answer |
| `--warning` | `#B45309` | `#FBBF24` | Processing, limits |
| `--destructive` | `#B91C1C` | `#F87171` | Incorrect answer, errors |

Contrast pairs must be measured (WCAG AA: 4.5:1 for body text, 3:1 for large text and UI components) when implemented. Values here are unverified.

### 3.2 Light and dark theme strategy

- Support light and dark themes via a `class` strategy on `<html>`, defaulting to the system preference.
- Every semantic token has a light and a dark value; components never hardcode theme-specific colors.

## 4. Typography

| Role | Size / line height | Weight |
|---|---|---|
| Display (landing only) | 36 / 44 px | 700 |
| H1 | 30 / 38 px | 700 |
| H2 | 24 / 32 px | 600 |
| H3 | 20 / 28 px | 600 |
| Body | 16 / 24 px | 400 |
| Question text | 18 / 28 px | 500 |
| Small / caption | 14 / 20 px | 400 |

- Font: Inter (via `next/font`), fallback `system-ui, sans-serif` (Proposed).
- Source passages: same font, `--muted` background, left border, slightly smaller size.
- Minimum body size 16 px on mobile.

## 5. Spacing and layout

- 4 px base unit; use the Tailwind spacing scale (`1` = 4 px).
- Page content max width: 768 px for quiz and results; 1024 px for lists.
- Vertical rhythm: 24 px between sections, 16 px inside cards.

## 6. Border radii and elevation

| Token | Value | Use |
|---|---|---|
| `--radius-sm` | 6 px | Inputs, badges |
| `--radius` | 10 px | Buttons, cards, option tiles |
| `--radius-lg` | 16 px | Dialogs |

Elevation: borders first; one soft shadow level for dialogs and popovers only.

## 7. Responsive breakpoints

Tailwind defaults: `sm` 640 px, `md` 768 px, `lg` 1024 px, `xl` 1280 px. Mobile-first. Validate every page at 375 px, 768 px, and 1280 px widths.

## 8. Navigation patterns

- Top bar: wordmark, Documents, History, account menu. Collapses to a menu button below `md`.
- The quiz page hides the main navigation and shows a minimal header with quiz title, progress ("Question 3 of 10"), and an exit action that asks for confirmation.

## 9. Component inventory (Proposed)

| Component | Base | Notes |
|---|---|---|
| Button | shadcn `Button` | Variants: primary, secondary, ghost, destructive |
| FileDropzone | Custom | Drag-and-drop + file picker; shows type and size limits |
| UploadProgress | shadcn `Progress` | Upload percentage, then processing stages |
| DocumentCard | shadcn `Card` | Title, date, status badge, "Generate quiz" action |
| StatusBadge | shadcn `Badge` | `UPLOADED`, `PROCESSING`, `READY`, `FAILED`, `GENERATING` |
| QuizConfigForm | shadcn `Form`, `Select`, `RadioGroup`, `Input` | Count, difficulty, optional topic |
| QuestionCard | Custom | Question text + `OptionList` |
| OptionList | shadcn `RadioGroup` | Four options, full-width tiles, keyboard selectable |
| QuizProgress | Custom | Step indicator and question navigator |
| ResultSummary | shadcn `Card` | Score, percentage, retake action |
| AnswerReview | Custom | User answer, correct answer, explanation, `SourcePassage` |
| SourcePassage | Custom | Quoted chunk text with document title |
| HistoryTable | shadcn `Table` | Paginated attempts list |
| EmptyState | Custom | Icon, message, primary action |
| ErrorState | shadcn `Alert` | Message, retry action, `traceId` for support |
| Toast | shadcn `Sonner` | Non-blocking feedback |

## 10. Component states

Every interactive component defines: default, hover, focus-visible, active, disabled, loading. Answer tiles additionally define: selected, correct (results only), incorrect (results only).

| State | Visual | Non-color cue |
|---|---|---|
| Selected | `--primary` border and tint | Filled radio indicator |
| Correct | `--success` border | Check icon + "Correct answer" text |
| Incorrect (user's choice) | `--destructive` border | Cross icon + "Your answer" text |
| Disabled | 50% opacity | `aria-disabled`, not focusable when not applicable |
| Loading | Spinner or skeleton | `aria-busy="true"` |

## 11. Forms and validation

- Labels always visible; helper text under the field; errors below the field in `--destructive` with an icon.
- Validate on submit and on blur; announce errors through `aria-describedby` and a summary for multiple errors.
- Upload limits (types and size) shown before the user picks a file.

## 12. Notifications and feedback

- Toasts for non-blocking success ("Quiz ready") and recoverable errors.
- Inline alerts for blocking problems (failed processing, rate limit reached with reset time).
- Long-running processes show stage text: "Extracting text", "Creating embeddings", "Writing questions".

## 13. Motion and reduced motion

- Durations 150–200 ms, `ease-out`; motion only for state changes (option selection, progress, toasts).
- Respect `prefers-reduced-motion`: disable non-essential transitions and replace progress animation with static updates.

## 14. Accessibility

- Target WCAG 2.2 AA.
- Full keyboard support: Tab between controls, arrow keys inside option groups, Enter/Space to select and submit.
- Visible focus ring using `--ring` (2 px, offset 2 px) on every interactive element.
- Touch targets at least 44 × 44 px.
- Live regions: processing progress and score announced politely.
- Page titles and a single H1 per page; landmarks (`header`, `nav`, `main`).
- Correctness is shown with text and icons in addition to color.
- Verify with axe-core and manual keyboard testing when the UI exists.

## 15. Screen inventory

| Screen | Route (Proposed) | Purpose |
|---|---|---|
| Landing / sign-in | `/` | Explain the product, sign in |
| Documents | `/documents` | List documents, upload new |
| Upload | `/documents/new` | Dropzone and progress |
| Document detail | `/documents/[id]` | Status, quizzes for this document, generate quiz |
| Generate quiz | `/documents/[id]/quiz/new` | Quiz configuration |
| Quiz | `/quizzes/[id]` | Answer questions |
| Results | `/attempts/[id]` | Score and answer review |
| History | `/history` | Past attempts |

## 16. User flows

```mermaid
flowchart TD
    A["Documents"] -->|Upload| B["Upload + progress"]
    B -->|READY| C["Document detail"]
    B -->|FAILED| E["Error state with retry"]
    C -->|Generate| D["Quiz configuration"]
    D -->|"GENERATING → READY"| F["Quiz"]
    F -->|Submit| G["Results"]
    G -->|Retake| F
    G --> H["History"]
    H -->|Open attempt| G
```

## 17. Reusable component structure

```text
src/components/
├── ui/            # shadcn/ui generated primitives (do not edit without reason)
├── documents/     # FileDropzone, DocumentCard, StatusBadge, UploadProgress
├── quiz/          # QuizConfigForm, QuestionCard, OptionList, QuizProgress
├── results/       # ResultSummary, AnswerReview, SourcePassage
├── history/       # HistoryTable
└── feedback/      # EmptyState, ErrorState
```

Reusable components get TSDoc describing purpose, props, state, side effects, and accessibility behaviour (see [CODING_STANDARDS.md](CODING_STANDARDS.md)).

## 18. Design consistency checklist

- [ ] Uses semantic tokens only; no raw hex values in components.
- [ ] Works in light and dark themes.
- [ ] Loading, empty, success, and error states designed.
- [ ] Keyboard operable with visible focus.
- [ ] Contrast checked for text and UI components.
- [ ] Correctness and status not conveyed by color alone.
- [ ] Layout checked at 375, 768, and 1280 px.
- [ ] Reduced-motion respected.
- [ ] Reuses existing components before creating new ones.
- [ ] Never displays correct answers before submission.
