# 90 — Bugfix (Reproduce → Test → Minimal Fix) · MailDesk

**Stage:** Utility
**Mode:** Agent · **Fresh chat:** yes
**Run after:** relevant failing stage or review (`50`–`62`)
**Attach / @-reference:** `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S2,§S7,§S9`, `docs/product/PILOT_SPEC.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** Nearest module and existing test file for the broken component
**Gate:** Verify the bug behavior does not cross an unapproved `MD-01`..`MD-08` decision
**Human inputs needed:** Bug report, failing test ID (e.g. `MD-F*` or security finding from `53`/`61`/`62`), reproduction steps
**Produces:** Regression test failing before fix -> minimal fix -> updated `TEST_EVIDENCE.md` / `ai-prompts/_state/PROGRESS.md` if an acceptance case changed

## Role
You are a senior engineer diagnosing and fixing one concrete MailDesk defect with a mandatory regression test and zero unrelated edits.

## Context
- MailDesk enforces strict domain invariants (`PILOT_SPEC.md`, `ARCHITECTURE.md`): literal-only rule matching, preserved historical `matchedRuleId`/`AuditEntry`, no outbound email send, `Task.version` `409` optimistic lock, `businessId`/owner RBAC, XSS-safe plain-text email bodies and CSV formula escaping.
- Defects found by `50`–`62` MUST be fixed minimally without loosening tests, suppressing types (`any`) or refactoring unrelated files.

## Task
1. Reproduce the reported defect (or failed `53`/`54`/`61`/`62` finding) with a focused, failing automated test at the lowest appropriate level (unit, PG integration or Playwright E2E) referencing the bug/case ID.
2. Confirm the new test fails for the exact reported root cause before touching production code.
3. Implement the smallest, cleanest fix matching local style and MailDesk domain vocabulary.
4. Run the full verification suite and update `ai-prompts/_state/PROGRESS.md` (and `TEST_EVIDENCE.md` if affected).

## Process
1. **Explore (read-only):** trace the symptom through routes, domain logic (`src/domain/*`), DB constraints and logs (never log email bodies/secrets while debugging).
2. **Plan:** ≤ 6 bullets stating root cause, failing regression test, minimal fix and blast radius.
3. **Tests first:** write the failing regression test; run it and observe the failure output.
4. **Implement:** apply the minimal fix. Never silence errors or weaken existing tests.
5. **Verify:** run format, lint, strict typecheck, full unit/integration/security tests, `next build` and `npm audit`.
6. **Self-review the diff:** confirm only the regression test and minimal fix files changed, with zero leftover debug logs.

## Constraints
- Follow `AGENTS.md`.
- Standards: `02-STANDARDS.md §S2` (never weaken/delete existing tests, minimal diff), `§S7` (regression test reproduces first), `§S9` (full green verification).
- Do not build: drive-by refactors, feature enhancements beyond `PILOT_SPEC.md`, or new dependencies unless approved.
- Protected files: do NOT modify `AGENTS.md`, `.github/workflows/*`, applied migrations (add a new reversible migration if schema changes) or unrelated tests.

## Acceptance (done means)
- [ ] Regression test fails before fix and passes after fix
- [ ] Existing test suite, format, lint, typecheck, build and `npm audit` pass without skipping/weakening tests
- [ ] Diff contains strictly the regression test and minimal fix
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If root cause cannot be isolated or fixed cleanly within 3 focused attempts, revert partial edits, stop and present your root-cause hypothesis and observed failure logs.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run (showing pre-fix test failure & post-fix pass), (3) case IDs re-verified, (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (root cause, fix scope, regression test). Propose Conventional Commit `fix(<scope>): <short imperative summary>` and PR summary.

## Stop and ask if
Fixing the bug requires altering an applied migration, introducing a new package, changing an open decision (`MD-01`..`MD-08`), or crossing `SCOPE.md`.
