# 23 — Feature F4: Create & Assign Task · MailDesk

**Stage:** Build
**Mode:** Agent · **Fresh chat:** no
**Run after:** `20-feature-F1.md`, `22-feature-F3.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md §2 (F4) & §"State and action rules"`, `docs/architecture/ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S4,§S6,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden files (`20-feature-F1.md`) and F3 (`src/domain/replies.ts`)
**Gate:** `MD-04` (owner roles, assignment rule, single-active-task constraint) & `MD-05` (timezone & due-date rules)
**Human inputs needed:** Approved `MD-04` / `MD-05` rules if still assumptions in `_state/SPEC-LOCK.md`
**Produces:** Task creation domain module (`src/domain/tasks.ts`), `POST /api/tasks` route/action, task-creation drawer/form on selected email, unit + PG integration tests (`MD-F4-P`, `MD-F4-F`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer implementing MailDesk's email-to-task creation and operator-only assignment workflow.

## Context
- **F4 (`PILOT_SPEC.md §2`):** Operator selects an email (`EmailMessage`) and creates a `Task` (`title`, `ownerId`, `dueAt`, optional `notes`).
- **State & validation:** Task starts in `unassigned` (when `ownerId` omitted if allowed by `MD-04`) or `in_progress` (when assigned to an approved business `User`), transitioning message state `reply_ready|labeled|inbox → task_or_closed`. `dueAt` validates against `REMINDER_TIME_ZONE` (`MD-05`) and stores UTC (`02-STANDARDS.md §S6`). One active task per message unless `MD-04` approves multiple (`MD-F4-F`).
- **Permissions (`PILOT_SPEC.md §F4`, `SCOPE.md`):** Only `Operator` can create/assign/reassign tasks; `Task owner` cannot create/assign a task to another user (`MD-F4-F`); `Worker` cannot assign. Invalid owner, invalid due date, duplicate active task or failed save leaves the message unchanged and shows a retryable error.

## Task
1. Build pure task-creation validation & state helpers (`validateCreateTaskInput`, `resolveInitialTaskStatus`, `assertMessageCanCreateTask`) with injected `Clock` and `IdGenerator`.
2. Implement transactional `createTaskFromMessage` service + `POST /api/tasks`: verifies `Operator` + `businessId`, verifies `ownerId` belongs to the same active business, enforces single-active-task DB constraint (`409` on duplicate active task), updates `EmailMessage` state to `task_or_closed`, sets `Task.version = 1` and appends `AuditEntry` linking `messageId`, `matchedRuleId`, `savedReplyId`/`composedReplyId` and `taskId`.
3. Build task creation form on selected email (empty state: disabled/hidden when no email is selected; retryable error banner preserving form inputs on failure).

## Process
1. **Explore (read-only):** inspect F1/F3 anchor files, `SPEC-LOCK.md` (`MD-04`, `MD-05`), `14` `Task` schema constraints and `16` audit/clock helpers.
2. **Plan:** ≤ 6 bullets listing files, assignment rule (`unassigned` vs `in_progress`), single-active-task check and tests.
3. **Tests first:** write unit + PG integration tests before code:
   - `MD-F4-P`: Operator creates task from email with valid approved owner & due date -> `Task` + `AuditEntry` created and message transitions to `task_or_closed`.
   - `MD-F4-F`: unknown or cross-business `ownerId` rejected (`400`/`403`); invalid due date rejected; duplicate active task returns `409` leaving message unchanged; failed DB transaction leaves message state unchanged; `Task owner` and `Worker` denied (`403`).
4. **Implement:** build `src/domain/tasks.ts`, service/route and email-panel task form.
5. **Verify:** run format, lint, typecheck, tests and build.
6. **Self-review the diff:** confirm owner validation checks `businessId`, timestamps store UTC and errors match `16` envelope.

## Constraints
- Follow `AGENTS.md` and mirror `20-feature-F1` golden style.
- Standards: `02-STANDARDS.md §S1` (Operator-only assign, cross-business owner check), `§S4` (labelled owner/due-date inputs, keyboard submit, no-selection empty state), `§S6` (transactional write, UTC storage, `409` duplicate constraint), `§S7` (injected clock & ID).
- Do not build: task reassignment/status transitions/export (`24`), multi-team cross-business assignment, or external calendar sync.

## Acceptance (done means)
- [ ] `MD-F4-P` and `MD-F4-F` unit + real-PG integration tests pass
- [ ] Duplicate active task, bad owner/date and unauthorized `Task owner` requests leave `EmailMessage` unchanged
- [ ] Format, lint, typecheck and tests pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If DB partial-unique active-task constraints or timezone parsing fail after 3 attempts, stop and report the constraint/TZ mismatch against `MD-04`/`MD-05`.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered (`MD-F4-P`, `MD-F4-F`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (owner business-scope check, single-active-task constraint, audit linkage). Propose Conventional Commit `feat(tasks): implement F4 email-to-task creation and assignment`.

## Stop and ask if
`MD-04` or `MD-05` lacks approval in `_state/SPEC-LOCK.md`.
