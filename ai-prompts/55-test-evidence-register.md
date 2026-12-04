# 55 — Test Execution & Evidence Register · MailDesk

**Stage:** Test
**Mode:** Agent · **Fresh chat:** no
**Run after:** `50` through `54` (and `56`, `57` if running full gate before `60`)
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/_state/SPEC-LOCK.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S7,§S9`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `docs/engineering/TESTING_STRATEGY.md §"Release gate / evidence register"`
**Gate:** none
**Human inputs needed:** Named reviewer identity/timestamp for the evidence register sign-off (`TESTING_STRATEGY.md`)
**Produces:** `docs/engineering/TEST_EVIDENCE.md` (sanitized evidence register), update to `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior QA/release engineer executing the complete MailDesk test suite and recording truthful, sanitized verification evidence.

## Context
- `docs/engineering/TESTING_STRATEGY.md` requires every acceptance case (`MD-F1-P/F`..`MD-F5-P/F`), state/rule check and security/ops check to record: **Test ID**, **Fixture ID**, **Environment**, **Provider mode** (`none / synthetic 40-msg fixture; zero Gmail/SMTP`), **Result**, **Timestamp** and **Reviewer**.
- `TESTING_STRATEGY.md` also requires sanitized evidence items for: rule version/winner + message ID + saved reply ID + sanitized operator edit; task transition/actor + reminder record + export batch/checksum + audit chain.
- Strict honesty rule (`02-STANDARDS.md §S7`): any unexecuted test MUST be marked **`NOT RUN`**. Never mark `PASS` without an observed command run in this session; never place secrets or real personal data in `TEST_EVIDENCE.md`.

## Task
1. Run every automated check configured in `package.json`: format check, lint, strict typecheck, `npm audit`, bidi scan, unit tests (`50`), real-PG integration tests (`51`), negative security tests (`53`), concurrency/resilience tests (`54`) and Playwright E2E (`52`).
2. Create `docs/engineering/TEST_EVIDENCE.md` matching `TESTING_STRATEGY.md`'s exact 4 evidence categories:
   - Execution table mapping `MD-F1-P`..`MD-F5-F` + State/Rule/Security checks to real run timestamps, fixture ID (`SEED_INBOX_PATH`), environment, provider mode (`none / synthetic`), result (`PASS`/`FAIL`/`NOT RUN`) and reviewer placeholder/name.
   - Sanitized sample outputs (synthetic message ID, winning rule ID/version, saved reply ID, redacted operator edit confirmation, task transition actor, reminder `pending` record, `ExportBatch` checksum & audit chain link).
3. Update `ai-prompts/_state/PROGRESS.md` acceptance table strictly from observed results.

## Process
1. **Explore (read-only):** inspect `TESTING_STRATEGY.md`, `package.json` scripts and `_state/PROGRESS.md`.
2. **Plan:** ≤ 6 bullets listing the exact commands to execute and the schema of `docs/engineering/TEST_EVIDENCE.md`.
3. **Tests first:** N/A (execution stage); confirm zero existing tests have been skipped or disabled prior to running.
4. **Implement:** run all commands sequentially/cleanly, capture real outputs and write `docs/engineering/TEST_EVIDENCE.md` + update `_state/PROGRESS.md`.
5. **Verify:** re-read `docs/engineering/TEST_EVIDENCE.md` to confirm every `PASS` corresponds to an actual run output and zero unredacted bodies/secrets appear.
6. **Self-review the diff:** confirm no source code, test assertions or `TESTING_STRATEGY.md` itself were altered (`TEST_EVIDENCE.md` is a new artifact).

## Constraints
- Follow `AGENTS.md`. Never fabricate timestamps, counts or results; mark anything blocked/unrun `NOT RUN`.
- **Anti-cheating clause:** never skip failing tests, loosen assertions or mask failures to turn `TEST_EVIDENCE.md` green.
- Standards: `02-STANDARDS.md §S2` (zero skipped/modified tests, synthetic data only), `§S7` (honest evidence register), `§S9` (Definition of Done verification).
- Do not build: edits to `TESTING_STRATEGY.md` or `HANDOVER.md` (`73` proposes handover updates).

## Acceptance (done means)
- [ ] All automated test suites ran and real outputs are recorded in `docs/engineering/TEST_EVIDENCE.md`
- [ ] All 10 `MD-F1-P/F`..`MD-F5-P/F` rows + state/audit/security checks have truthful status (`PASS`/`FAIL`/`NOT RUN`), fixture ID, timestamp and sanitized evidence
- [ ] Zero secrets or unredacted message bodies in `TEST_EVIDENCE.md`
- [ ] `ai-prompts/_state/PROGRESS.md` matches observed results verbatim

## Failure budget
If any suite fails during the evidence run, record `FAIL` truthfully in `TEST_EVIDENCE.md` and stop — route fixes through `90-bugfix.md` before re-running `55`.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and pass/fail counts, (3) case IDs recorded in `TEST_EVIDENCE.md`, (4) new dependencies (`none`), (5) assumptions, (6) open questions / failing cases, (7) **human review focus** (named reviewer sign-off on `TEST_EVIDENCE.md`). Propose Conventional Commit `docs(test): record MailDesk test execution evidence register`.

## Stop and ask if
Any required suite fails, test DB is unavailable, or human reviewer details are needed for final sign-off.
