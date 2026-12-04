# 35 — Background Work: Scheduled Due Reminders & Worker Guardrails · MailDesk

**Stage:** Build
**Mode:** Agent · **Fresh chat:** no
**Run after:** `21-feature-F2.md`, `24-feature-F5.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md §2 (F2,F5)`, `docs/architecture/ADR.md §ADR-003,§ADR-004`, `docs/operations/DEPLOYMENT.md`, `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S5,§S6,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden files (`20-feature-F1.md`) and F5 (`src/domain/queue-export.ts`)
**Gate:** `MD-05` (reminder lead times, `in_app` channel, timezone & due-date rules)
**Human inputs needed:** Cron/scheduler trigger configuration in staging/production host (`DEPLOYMENT.md`)
**Produces:** Pure reminder-due evaluation logic (`src/domain/reminders.ts`), bounded scheduled reminder job & protected internal trigger/CLI runner, worker permission enforcement tests, unit + PG integration tests (`MD-F5-P`, `MD-F5-F`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior backend engineer implementing MailDesk's bounded scheduled in-app reminder generator with strict worker least privilege.

## Context
- `ADR-004` / `PILOT_SPEC.md §2`: A bounded scheduled check scans active (`unassigned` / `in_progress`) tasks and creates in-app `Reminder` records (`REMINDER_CHANNEL=in_app`) according to `REMINDER_LEAD_TIMES` and `REMINDER_TIME_ZONE` (`MD-05`).
- **Critical rules (`PILOT_SPEC.md §F5`, `TESTING_STRATEGY.md`):**
  - Never send email, SMS or WhatsApp (`SCOPE.md`).
  - Never mark a `Reminder` as `"delivered"` because no external delivery channel exists (`MD-F5-F`; valid statuses e.g. `pending` / `acknowledged` / `dismissed`, never `delivered`).
  - `Worker/service` evaluates literal rules (`21`) and creates due `Reminder` records, and MUST be blocked from editing rules, assigning/reassigning tasks or closing tasks (`done`).
- Scheduled execution must be idempotent (re-running in the same reminder window does not duplicate rows), bounded in batch size, and record failure metrics/retry state without false success.

## Task
1. Build pure `src/domain/reminders.ts` using injected `Clock` (`16`): determine which non-`done` tasks qualify for due reminders given `REMINDER_LEAD_TIMES` and `REMINDER_TIME_ZONE`, enforcing valid `in_app` status enum (explicitly forbidding `delivered`).
2. Build transactional `runDueReminderCheck` worker job (`workerContext` only): scans a bounded batch of active tasks per `businessId`, inserts `Reminder` rows idempotently (unique `(taskId, reminderWindowKey)` or equivalent), writes `AuditEntry` (`action: "reminder.created"`), retries transient DB errors with bounded exponential backoff + jitter and marks failures visibly (`failed` batch log without leaking task notes/email bodies).
3. Wire one-off CLI/protected cron endpoint (shared secret or server script per `02-STANDARDS.md §S5`, never a public unauthenticated URL) and surface due reminders in `/queue` (`24`).

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md` (`MD-05`), `14` `Reminder` table, `15` `workerContext`, `16` clock/audit helpers and `24` `/queue`.
2. **Plan:** ≤ 6 bullets naming files, idempotency key (`(taskId, windowKey)`), status values and worker boundary tests. Stop if `MD-05` lacks approval.
3. **Tests first:** write unit + PG integration tests before code:
   - `MD-F5-P`: task approaching/past `dueAt` gets an in-app `Reminder` (`status: pending`, never `delivered`) visible in `/queue` + `AuditEntry`; re-running check for same window creates zero duplicates.
   - `MD-F5-F`: `done` tasks get no reminders; `Reminder` status `"delivered"` is rejected at validation/DB layer; `workerContext` attempting `editRule`, `assignTask`, or `closeTask` fails authorization (`403`); transient DB failure logs structured error and exits retryably without false success.
4. **Implement:** write `src/domain/reminders.ts`, idempotent worker runner and `/queue` reminder query integration.
5. **Verify:** run format, lint, typecheck, tests and build.
6. **Self-review the diff:** verify zero outbound email/HTTP notification imports and zero unauthenticated trigger URLs.

## Constraints
- Follow `AGENTS.md` and mirror `20-feature-F1` golden style.
- Standards: `02-STANDARDS.md §S1` (worker least privilege, protected trigger), `§S5` (bounded retries + jitter, structured logs without task payloads), `§S6` (idempotent key, UTC timestamps), `§S7` (injected `Clock`, no `sleep`-based tests).
- Do not build: email/WhatsApp/push reminder adapters, background Redis/BullMQ infrastructure (`ADR-004`: bounded scheduled check only), or auto-closing overdue tasks.

## Acceptance (done means)
- [ ] Scheduled check idempotently creates in-app `Reminder` records for active due tasks (`MD-F5-P`)
- [ ] `"delivered"` reminder status is impossible in domain/schema; `Worker` cannot close tasks, assign tasks or edit rules (`MD-F5-F`)
- [ ] Bounded batch + retry/backoff + non-public trigger verified with injected `Clock`
- [ ] Format, lint, typecheck and tests pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If timezone lead-time calculation or unique reminder-window idempotency fails after 3 attempts, stop and report the exact `Clock`/DB issue.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered (`MD-F5-P`, `MD-F5-F` reminder & worker checks), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (worker permission cap, zero `delivered` state, cron trigger protection). Propose Conventional Commit `feat(reminders): implement bounded scheduled in-app reminder check`.

## Stop and ask if
`MD-05` lacks approval in `_state/SPEC-LOCK.md`, or staging cron invocation requires hosting details not yet known.
