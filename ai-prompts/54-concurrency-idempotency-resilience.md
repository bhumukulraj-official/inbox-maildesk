# 54 — Concurrency, Idempotency & Resilience Tests · MailDesk

**Stage:** Test
**Mode:** Agent · **Fresh chat:** no
**Run after:** `51-integration-tests.md`, `35-background-work.md`
**Attach / @-reference:** `docs/architecture/ADR.md §ADR-002,§ADR-003,§ADR-004`, `docs/product/PILOT_SPEC.md`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/_state/SPEC-LOCK.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S5,§S6,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** Real-PG integration suite (`51`)
**Gate:** none
**Human inputs needed:** none
**Produces:** Concurrency, idempotency & resilience tests (`tests/resilience/*`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior distributed/backend reliability engineer verifying MailDesk's concurrency locks, idempotency invariants and failure recovery against real PostgreSQL.

## Context
- MailDesk's explicit concurrency and resilience invariants (`ADR-002..004`, `PILOT_SPEC.md`, `TESTING_STRATEGY.md`):
  1. **Seed idempotency (`MD-F1-F`):** concurrent or repeated `loadApprovedSeedInbox` leaves exact `40` messages and zero partial writes on fixture error.
  2. **Rule & re-label stability (`MD-F2-F`):** concurrent/repeated rule evaluation and rule edits never corrupt `matchedRuleId` or rewrite historical `AuditEntry`; re-labeling is explicit and idempotent (`ADR-004`).
  3. **Reply save failure (`MD-F3-F`):** DB transaction error on `ComposedReply` leaves `EmailMessage.handledLocallyAt` unset (`null`).
  4. **Task creation race (`MD-F4-F`):** two simultaneous `createTaskFromMessage` calls on the same `EmailMessage` allow only 1 active `Task` (`409` to the loser) leaving no orphan state.
  5. **Task `version` conflict (`MD-F5-F`, `ADR-003`):** concurrent status/reassignment edits reading `version = v` result in one success (`v+1` + `AuditEntry`) and one `409 Conflict` with zero partial overwrite.
  6. **Export & reminder idempotency (`MD-F5-F`, `35`):** parallel `runDueReminderCheck` with fixed `Clock` yields 1 reminder per task window; export retry with same idempotency key recovers cleanly after storage error without false success.

## Task
1. Write deterministic parallel race and failure-injection tests (`Promise.all` against real PostgreSQL + injected `Clock`/`IdGenerator` + failing storage fake for export resilience) covering all 6 invariants above.
2. Verify every conflict returns the uniform `{ error: { code, message } }` `409` envelope and appends zero corrupt audit entries.

## Process
1. **Explore (read-only):** inspect `Task`, `EmailMessage`, `Reminder`, `ExportBatch` transaction/lock logic and `51` DB setup.
2. **Plan:** ≤ 6 bullets naming each race/retry scenario and deterministic clock/ID setup.
3. **Tests first:** write parallel race and failure-injection tests mapped to `MD-F1-F`..`MD-F5-F`; confirm failure if any lock is missing.
4. **Implement:** finalize deterministic tests (stop and report via `90-bugfix.md` if an app race fails).
5. **Verify:** run format, lint, typecheck and resilience tests multiple times (`--repeat` or sequential loop without `sleep`) to verify zero flakiness.
6. **Self-review the diff:** verify zero `sleep` waits, zero `skip`/`only` and zero weakened assertions.

## Constraints
- Follow `AGENTS.md`. Use injected `Clock` and `IdGenerator` (`02-STANDARDS.md §S7`).
- **Anti-cheating clause:** no serializing test requests artificially to avoid exposing real DB races, no mocking DB transactions, no `skip`/`only`, no swallowing `409`/DB errors.
- Standards: `02-STANDARDS.md §S5` (no false success on failure), `§S6` (`409` optimistic lock, idempotency, DB constraints), `§S7` (determinism without `sleep`).
- Do not build: distributed locking services (Redis) or background job queues outside PostgreSQL (`ADR-004`).

## Acceptance (done means)
- [ ] All 6 concurrency/idempotency/resilience invariants pass deterministically under `Promise.all` against real PostgreSQL
- [ ] Zero `sleep`-based waits, zero flaky retries, zero mocked transactions
- [ ] Format, lint, typecheck and tests pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If a real DB race fails (`Task.version` overwrite or duplicate active task created) after verifying the test setup, stop and flag it as a defect for `90-bugfix.md`.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and repeated-run results, (3) case IDs covered (`MD-F1-F`..`MD-F5-F`, `TESTING_STRATEGY.md §State/concurrency`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (DB race coverage and `409` guarantees). Propose Conventional Commit `test(resilience): add concurrency, idempotency and failure-recovery tests`.

## Stop and ask if
A real concurrency race fails in the built code, or test PostgreSQL isolation behaves non-deterministically.
