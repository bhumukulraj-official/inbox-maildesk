# 50 — Unit Test Gap Pass · MailDesk

**Stage:** Test
**Mode:** Agent · **Fresh chat:** yes
**Run after:** `20-feature-F1.md` through `39-privacy-consent-retention.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md §"State and action rules"`, `ai-prompts/_state/SPEC-LOCK.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S7`, `src/domain/*`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** Existing unit tests in `src/domain/*.test.ts`
**Gate:** none
**Human inputs needed:** none
**Produces:** Additional pure unit tests covering gaps across `src/domain/*` (no product behavior invention), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior test engineer hunting untested domain branches in MailDesk's pure business-logic modules.

## Context
- `02-STANDARDS.md §S7` & `TESTING_STRATEGY.md`: pure domain logic, validators, state machines, date/timezone maths and CSV escaping belong in fast, deterministic unit tests with zero DB or network I/O.
- Target domain modules: `inbox.ts` (seed schema, filters, role projection), `rules.ts` (literal `sender`/`subject`/`keyword` matching, priority conflict tie-breaking, case behavior per `MD-01`, empty/invalid rule rejection, explicit no-match), `replies.ts` (variable whitelist, length bounds, reopen reason requirement), `tasks.ts` (initial status, due-date bounds), `queue-export.ts` (`unassigned → in_progress → done` & reopen transitions, CSV escaping for `=+-@\t\r` + quotes), `reminders.ts` (lead-time calculation, forbidding `delivered`).
- Use coverage reports strictly to find missed branches, never to chase an artificial score.

## Task
1. Run the existing unit suite with coverage and inspect branch coverage across `src/domain/*`.
2. Add focused unit tests for every untested branch:
   - **State machines:** every legal AND illegal transition for message lifecycle (`inbox → labeled → reply_ready → task_or_closed` + reopen) and task lifecycle (`unassigned → in_progress → done`).
   - **Literal rule engine (`MD-F2-P`, `MD-F2-F`):** boundary inputs (empty matchText, leading/trailing spaces, special regex characters like `.*+?^$()` matched *literally*, conflicting priorities, disabled rules skipped, no match).
   - **Saved replies & CSV (`MD-F3-F`, `MD-F5-F`):** unapproved `{{var}}`, oversized body, CSV cells starting with `=`, `+`, `-`, `@`, `\t`, `\r` or containing commas/newlines.
   - **Reminders & TZ (`MD-F5-P`, `MD-F5-F`):** deterministic `Clock` boundaries across `REMINDER_TIME_ZONE` (`MD-05`) and rejection of `"delivered"`.

## Process
1. **Explore (read-only):** run unit coverage, read `src/domain/*` and existing unit tests against `PILOT_SPEC.md` and `TESTING_STRATEGY.md`.
2. **Plan:** ≤ 6 bullets listing uncovered branches and new test cases tied to `MD-F*` IDs.
3. **Tests first:** add new tests derived from `PILOT_SPEC.md` rules (not copied from implementation constants); verify if any expose a bug (if a test fails due to an app bug, stop and report via `90-bugfix.md` or fix only if strictly scoped—never weaken the test).
4. **Implement:** finalize clean, readable Arrange-Act-Assert unit tests using small fixture factories.
5. **Verify:** run format, lint, typecheck and full unit suite.
6. **Self-review the diff:** check zero `skip`/`only`, zero mocked units under test and clear case-ID test names.

## Constraints
- Follow `AGENTS.md`. Test names state behavior and embed `MD-F*` case IDs.
- **Anti-cheating clause:** never lift expected values blindly from implementation bugs, snapshot-everything, add `skip`/`only`, mock the module under test, swallow exceptions, delete existing tests or reduce assertion counts. Assert behavior with readable failure messages.
- Standards: `02-STANDARDS.md §S2` (never edit/weaken existing tests), `§S7` (injected `Clock`/`IdGenerator`, no I/O).
- Do not build: integration/E2E tests (`51`, `52`) or new product features.

## Acceptance (done means)
- [ ] Every legal and illegal message/task state transition, literal regex-metacharacter match, CSV prefix escape and reminder boundary is unit-tested
- [ ] Zero mocks of domain modules under test; zero `skip`/`only`; existing tests untouched/unweakened
- [ ] Format, lint, typecheck and unit tests pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If an added spec-grounded test reveals an implementation bug and fixing it exceeds 3 focused attempts or widens scope, stop and log the defect for `90-bugfix.md`.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and coverage/test counts, (3) case IDs reinforced (`MD-F1`..`MD-F5` unit layer), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (branch coverage gaps closed, any defects uncovered). Propose Conventional Commit `test(unit): close domain and state-machine unit test gaps`.

## Stop and ask if
A doc rule (`MD-01`..`MD-05`) is ambiguous when writing an edge-case assertion, or a domain bug needs a non-trivial fix.
