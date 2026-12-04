# 52 — E2E Critical Acceptance Journeys · MailDesk

**Stage:** Test
**Mode:** Agent · **Fresh chat:** no
**Run after:** `51-integration-tests.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S4,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** Playwright setup from `12-scaffold.md`
**Gate:** none
**Human inputs needed:** none (runs against local Next.js app + disposable test PostgreSQL)
**Produces:** Concise Playwright E2E specs for critical user journeys (`MD-F1-P`..`MD-F5-P`, `MD-F3-F` UI edit preservation, `MD-F5-F` empty export state), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior QA/automation engineer verifying MailDesk's end-to-end user journeys in a real browser without duplicating lower-level unit/integration assertions.

## Context
- `02-STANDARDS.md §S7`: keep E2E strictly for critical browser journeys; do not duplicate pure rule-conflict matrices (`50`) or exhaustive role matrices (`53`).
- `PRD.md` main journey & `TESTING_STRATEGY.md`:
  1. `MD-F1-P`: Operator signs in, opens 40-message seeded `/inbox` and filters by label/status.
  2. `MD-F2-P`: Operator creates literal rule, applies rules, sees winning label & explicit no-match badge.
  3. `MD-F3-P` & `MD-F3-F`: Operator inserts saved reply, edits body, verifies persisted `"Handled locally (no email sent)"`; on simulated save failure, edited text stays intact in textarea with retryable error and unhandled state.
  4. `MD-F4-P`: Operator selects email, creates task with owner & due date.
  5. `MD-F5-P` & `MD-F5-F`: Task owner signs in, sees assigned task & due reminder on `/queue`, moves `unassigned`/`in_progress → done`; Operator sees audit chain, downloads CSV export and sees truthful empty state on empty date range.

## Task
1. Build clean Playwright page/helper setup seeding a fresh disposable test DB per spec run and using web-first assertions (`expect(locator).toBeVisible()` — zero `waitForTimeout`/`sleep`).
2. Write focused Playwright tests mapped explicitly by title to `MD-F1-P`, `MD-F2-P`, `MD-F3-P`, `MD-F3-F`, `MD-F4-P`, `MD-F5-P`, `MD-F5-F`.
3. Verify zero `console.error` / uncaught `pageerror` and zero alert/XSS execution when opening the seeded `<script>` test message (`MD-F1-F` browser smoke).

## Process
1. **Explore (read-only):** inspect Playwright config (`12`), auth login UI (`15`), `/inbox`, `/rules`, composer, `/queue` and `/audit` selectors/labels.
2. **Plan:** ≤ 6 bullets listing E2E spec files, test isolation strategy and exact `MD-F*` case mappings.
3. **Tests first:** author the Playwright specs from `PILOT_SPEC.md` and `TESTING_STRATEGY.md` acceptance definitions using accessible role/label locators (`getByRole`, `getByLabel`).
4. **Implement:** tune test fixtures/seed hooks only (do not weaken app behavior or add test-only bypasses in prod code).
5. **Verify:** run Playwright suite headless against production/staging build (`npm run build && npm run start` or configured test server), plus lint/typecheck.
6. **Self-review the diff:** verify zero `waitForTimeout`, zero `skip`/`only` and minimal E2E surface.

## Constraints
- Follow `AGENTS.md`. Use accessible semantic locators (`getByRole`, `getByLabel`), reinforcing WCAG labels (`§S4`).
- **Anti-cheating clause:** no `sleep`/`waitForTimeout`, no hard-coded flaky waits, no `skip`/`only`, no snapshot-everything, no bypassing auth in browser tests, no deleting/weakening existing tests.
- Standards: `02-STANDARDS.md §S7` (critical journeys only, deterministic seeded test DB).
- Do not build: exhaustive permission/XSS/injection matrix (`53` owns that) or axe accessibility audit (`56` owns that).

## Acceptance (done means)
- [ ] Playwright critical journeys pass for `MD-F1-P`..`MD-F5-P`, `MD-F3-F` (UI draft preserved on failed save), `MD-F5-F` (empty range) and `<script>` inert check
- [ ] Zero `waitForTimeout`/`sleep`, zero `skip`/`only`, zero uncaught browser errors
- [ ] Format, lint, typecheck and E2E suite pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If a Playwright test flakes or fails after 3 attempts, stop and report the exact trace/UI selector or race condition rather than adding `sleep` retries.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs covered (`MD-F1-P`..`MD-F5-P`, `MD-F3-F` UI, `MD-F5-F` empty range), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (test DB isolation, absence of `sleep`, UI failure verification). Propose Conventional Commit `test(e2e): add Playwright acceptance tests for F1 through F5`.

## Stop and ask if
Playwright browser binaries are missing in the environment, or a critical journey uncovers an app defect requiring `90-bugfix.md`.
