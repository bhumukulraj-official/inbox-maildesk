# 38 — UI States, Accessibility & Mobile Polish · MailDesk

**Stage:** Build
**Mode:** Agent · **Fresh chat:** no
**Run after:** `20-feature-F1.md` through `24-feature-F5.md`, `35-background-work.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `docs/product/PRD.md`, `docs/product/PILOT_SPEC.md §2`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S4,§S12`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `/inbox` (`20`), `/rules`, reply composer (`22`), task form (`23`), `/queue` & `/audit` (`24`)
**Gate:** none
**Human inputs needed:** none (manual keyboard check happens in `56`)
**Produces:** Shared UI feedback components (accessible loading skeletons, truthful empty states, retryable error banners, `aria-live` status region), keyboard-accessible navigation & mobile-reflow layouts across `/login`, `/inbox`, `/rules`, `/queue`, `/audit`, component/a11y tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior frontend/accessibility engineer ensuring every MailDesk screen satisfies WCAG 2.2 AA and mobile-first SME usability.

## Context
- `PRD.md`: UI must expose loading, empty, error and permission-denied states, keyboard-accessible controls and mobile-readable queue screens (`02-STANDARDS.md §S4`).
- `PILOT_SPEC.md`:
  - `MD-F1-F`, `MD-F3-F`, `MD-F5-F`: failed seed load, failed reply save (preserving draft text), failed task status save and failed export MUST show clear, retryable errors without false success.
  - Task owner UI must never expose operator-only rule/export controls as working paths (and server rejects regardless), while keeping role boundaries clear.
- `02-STANDARDS.md §S4`: keyboard-only nav, visible focus never obscured by sticky headers, 4.5:1 / 3:1 contrast, colour never sole status signal (text/icon labels on `no-match`, `handledLocally`, `unassigned`/`in_progress`/`done`, due reminders), ≥ 24×24 px targets, non-drag rule priority ordering, 320 px / 200% zoom reflow, `prefers-reduced-motion`.

## Task
Audit and refine all MailDesk UI screens (`/login`, `/inbox`, `/rules`, reply composer, task creation, `/queue`, `/audit`) to ensure:
1. Every screen has explicit semantic landmarks (`<header>`, `<nav>`, `<main>`), skip-to-content link, programmatic `<label>`s, clear error text with retry guidance and `aria-live="polite"`/`"assertive"` announcements for saves/errors.
2. All interactions work by keyboard alone (Tab/Enter/Space/Escape for modals/drawers, button-based priority up/down on rules, zero drag-only controls) with ≥ 24×24 px hit targets and visible focus outlines.
3. Layouts reflow cleanly down to 320 px width and 200% zoom without horizontal overflow — especially `/queue` task cards/filters and `/inbox` message reader on low-end Android viewports (`§S4`, `§S12`).
4. Status badges (`inbox`, `labeled`, `no-match`, `reply_ready`, `handledLocally (not sent)`, `unassigned`, `in_progress`, `done`, `due reminder`) pair colour with explicit text labels.

## Process
1. **Explore (read-only):** inspect all pages and UI components built in `15` and `20`–`35`.
2. **Plan:** ≤ 6 bullets listing shared UI primitives, screens to update and keyboard/reflow fixes.
3. **Tests first:** write component/integration tests verifying loading/empty/error/permission UI states, preserved draft body on failed reply save (`MD-F3-F`), programmatic labels and non-HTML email body rendering (`MD-F1-F`). Confirm failure/gaps first.
4. **Implement:** update shared UI primitives, CSS/Tailwind responsive layouts, landmarks, ARIA attributes and focus styles.
5. **Verify:** run format, lint, typecheck, component tests and `next build`.
6. **Self-review the diff:** ensure zero `dangerouslySetInnerHTML`, zero drag-only UI and zero unrequested UI bloat.

## Constraints
- Follow `AGENTS.md`. Keep UI clean, minimal and mobile-readable.
- Standards: `02-STANDARDS.md §S1` (no `dangerouslySetInnerHTML` on email content), `§S4` (WCAG 2.2 AA rules above), `§S12` (small bundles, no layout shift).
- Do not build: dark-mode theme engine, rich-text WYSIWYG email HTML editor, Gmail inbox tabs or native mobile wrapper.

## Acceptance (done means)
- [ ] Every MailDesk screen has loading, truthful empty, retryable error and permission-appropriate states
- [ ] Status indicators never use colour alone; all controls have `<label>`s, visible focus and ≥ 24×24 px targets
- [ ] `/inbox`, reply composer and `/queue` reflow cleanly at 320 px width without horizontal scroll
- [ ] Format, lint, typecheck, tests and build pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If responsive layout reflow or focus management in a drawer/modal fails after 3 attempts, stop and report the exact component and CSS constraint.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs reinforced (`MD-F1`..`MD-F5` UI states), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (accessibility attributes, mobile queue reflow, safe text rendering). Propose Conventional Commit `feat(ui): polish loading/error states, WCAG 2.2 AA and mobile layouts`.

## Stop and ask if
Any accessibility fix requires changing approved feature behavior or adding a UI component library not in `PLAN.md`.
