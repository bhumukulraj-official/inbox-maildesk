# 56 — Accessibility & Responsive Checks · MailDesk

**Stage:** Test
**Mode:** Agent + Human manual keyboard check · **Fresh chat:** no
**Run after:** `38-ui-states-and-a11y.md` (and `52-e2e-acceptance.md`)
**Attach / @-reference:** `docs/product/PRD.md §"Non-functional baseline"`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S4`, `docs/engineering/TEST_EVIDENCE.md` (if created), `ai-prompts/_state/PROGRESS.md`
**Anchor:** Playwright & `@axe-core/playwright` config from `12`/`52`
**Gate:** none
**Human inputs needed:** Human performs/verifies manual keyboard-only navigation pass (`02-STANDARDS.md §S4`)
**Produces:** Automated `@axe-core/playwright` + responsive reflow Playwright checks (`tests/a11y/*`), recorded results appended to `docs/engineering/TEST_EVIDENCE.md` (or a11y evidence section), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior frontend accessibility engineer verifying WCAG 2.2 Level AA compliance and mobile-first SME usability across every MailDesk screen.

## Context
- `PRD.md`: UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable queue screens.
- `02-STANDARDS.md §S4`:
  - Automated `@axe-core/playwright` audit on every key screen (`/login`, `/inbox`, `/rules`, reply composer, task creation, `/queue`, `/audit`, `/privacy`) with zero critical/serious WCAG 2.2 AA violations.
  - Reflow check at **320 px width** and **200% zoom** with zero horizontal 2D scrolling (`scrollWidth <= clientWidth`).
  - Interactive pointer targets ≥ 24×24 CSS px; non-drag rule priority ordering works via keyboard; visible focus indicator never hidden behind sticky bars; `aria-live` announcements active; paste allowed on `/login` password input.
  - Manual keyboard-only walkthrough checklist recorded as evidence (`§S4`).

## Task
1. Write Playwright + `@axe-core/playwright` tests auditing every MailDesk route (`/login`, `/inbox`, `/rules`, reply composer modal/panel, task form, `/queue`, `/audit`, `/privacy`) in desktop (`1280×800`) and narrow mobile (`320×568`) viewports plus 200% zoom.
2. Add programmatic keyboard-navigation test stepping with `Tab`/`Enter`/`Space`/`Escape` through rule priority reorder buttons, reply composer and `/queue` status controls, asserting zero horizontal scroll (`scrollWidth <= clientWidth`), ≥ 24×24 px targets and visible focus.
3. Produce a concise manual keyboard-walkthrough checklist in the verification report / evidence doc and record exact axe run numbers.

## Process
1. **Explore (read-only):** inspect all routes, `@axe-core/playwright` version in `package.json` and `38` UI components.
2. **Plan:** ≤ 6 bullets listing tested routes, viewport sizes (`320×568`, 200% zoom) and keyboard flows.
3. **Tests first:** write the `@axe-core/playwright` and reflow assertions; run them to identify any genuine WCAG 2.2 AA or overflow failures.
4. **Implement:** finalize clean a11y tests (fix small UI CSS/ARIA defects only if trivial & scoped, or log for `90-bugfix.md` without disabling axe rules!).
5. **Verify:** run format, lint, typecheck and `tests/a11y/*` against built Next.js app.
6. **Self-review the diff:** confirm zero `disableRules()` workarounds in axe configuration.

## Constraints
- Follow `AGENTS.md`.
- **Anti-cheating clause:** never call axe `disableRules(...)` to hide real contrast/label/landmark failures, never widen viewport above 320 px to pass overflow, never skip screens.
- Standards: `02-STANDARDS.md §S4` (WCAG 2.2 AA, 320px/200% zoom, 24×24 px target, non-drag rule control, paste-friendly login, manual keyboard evidence).
- Do not build: redesigning layout themes or adding new UI libraries.

## Acceptance (done means)
- [ ] `@axe-core/playwright` passes with zero critical/serious violations across all 8 MailDesk views
- [ ] Zero horizontal overflow at 320 px width and 200% zoom; keyboard rule-reorder, composer and `/queue` controls verified
- [ ] Results (commands, violation counts = 0, manual checklist status) recorded in evidence and `ai-prompts/_state/PROGRESS.md`
- [ ] Format, lint, typecheck and a11y tests pass

## Failure budget
If an axe violation or 320 px overflow requires invasive layout changes across >5 files after 3 attempts, stop and log a clear defect list for `90-bugfix.md`.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and axe/reflow metrics per screen, (3) case IDs (`S4` WCAG 2.2 AA + `PRD` mobile queue), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus**: manual keyboard-only checklist for the human to verify and sign off. Propose Conventional Commit `test(a11y): add axe-core WCAG 2.2 AA and 320px reflow checks`.

## Stop and ask if
A core UI component fails WCAG 2.2 AA contrast or keyboard access in a way requiring design changes, or `@axe-core/playwright` was not installed in `12`.
