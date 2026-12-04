# 24 — Feature F5: Work Queue, Reminders View, CSV Export & Audit · MailDesk

**Stage:** Build
**Mode:** Agent · **Fresh chat:** no
**Run after:** `23-feature-F4.md` (and `16` foundations)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md §2 (F5)`, `docs/architecture/ADR.md §ADR-003,§ADR-004`, `docs/operations/DEPLOYMENT.md`, `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S4,§S5,§S6,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden files (`20-feature-F1.md`) and F4 (`src/domain/tasks.ts`)
**Gate:** `MD-04` (task transitions/reopen), `MD-05` (timezone/reminders), `MD-06` (export columns, audit fields, retention)
**Human inputs needed:** Approved `MD-04`/`MD-05`/`MD-06` policies in `_state/SPEC-LOCK.md`; private storage target (`EXPORT_STORAGE_DIR` / `EXPORT_BUCKET`)
**Produces:** Queue transition & CSV export domain module (`src/domain/queue-export.ts`), queue/task-update/export/audit routes, private export storage adapter, `/queue` & `/audit` UI pages, unit + PG integration tests (`MD-F5-P`, `MD-F5-F`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer building MailDesk's owner work queue, optimistic-locked transitions, formula-safe CSV export and end-to-end audit chain.

## Context
- **F5 (`PILOT_SPEC.md §2`):** Queue displays `unassigned`, `in_progress`, `done` tasks plus in-app due `Reminder` records (populated by `35`). Operator can filter, reassign, change due dates, reopen (with reason) and export CSV; `Task owner` sees and updates status/notes ONLY on own assigned tasks (`unassigned → in_progress → done`). `Worker` cannot close tasks.
- **Concurrency & Idempotency (`ADR-003`, `ADR-004`):** Task status/owner/due-date mutations check `Task.version` (`409 Conflict` on stale write) and write `AuditEntry`. Export retries with identical range/idempotency key do not corrupt or claim false success on failure.
- **CSV Export (`ADR-004`, `DEPLOYMENT.md`, `02-STANDARDS.md §S1 V5`):** Synchronous CSV of tasks & handled-locally replies for approved date range (`MD-06`), stored in server-private `EXPORT_STORAGE_DIR`/`EXPORT_BUCKET` with UUID filename, SHA-256 `checksum`, `rowCount`, formula-prefix escaping (`=`, `+`, `-`, `@`, `\t`, `\r`) (`MD-F5-F`) and Operator-only download (`Content-Disposition: attachment`, path traversal blocked). `AuditEntry` chains `message → matchedRule → savedReply → composedReply → task`.

## Task
1. Build pure `src/domain/queue-export.ts`: strict `TaskStatus` state machine (`unassigned → in_progress → done`, valid reopen path per `MD-03`/`MD-04`), CSV cell serializer escaping `=+-@\t\r` prefixes and RFC-4180 quotes, bounded field truncation and deterministic checksum helper.
2. Build server endpoints/services:
   - `GET /api/queue` & `PATCH /api/tasks/[id]` (enforcing role scoping — Task owner updates own task status/notes only, Operator-only reassignment/due-date/reopen; checks `version` -> `409`; writes `AuditEntry`).
   - `POST /api/exports` & `GET /api/exports/[id]/download` & `GET /api/audit` (Operator-only + `businessId` scoped; writes `ExportBatch` + private CSV file; returns true empty state when zero rows match; never marks failed export as complete).
3. Build `/queue` (columns/tabs for unassigned/in-progress/done, due-reminder badges, completion notes, error retry banner) and `/audit` + CSV export panel.

## Process
1. **Explore (read-only):** inspect F1/F4 anchor files, `SPEC-LOCK.md` (`MD-04`..`MD-06`), `DEPLOYMENT.md` export config and `16` version/audit helpers.
2. **Plan:** ≤ 6 bullets naming files, state transition table, export columns (`MD-06`), private storage guard and `MD-F5-P`/`MD-F5-F` tests.
3. **Tests first:** write unit + PG integration tests before code:
   - `MD-F5-P`: queue shows `unassigned`/`in_progress`/`done` & due reminders; owner updates own task; operator reassigns & exports CSV linking message → matched rule → saved reply → operator edit + `AuditEntry` chain matches rows.
   - `MD-F5-F`: invalid state transition rejected; stale `Task.version` returns `409`; Task owner updating another owner's task or reassigning returns `403`; Worker close denied (`403`); anonymous/cross-business queue/export/audit returns `401`/`403`; CSV prefixes (`=CMD()`, `+1`, `-1`, `@SUM`, `\t=`) escaped cleanly; empty date range returns empty state without crash; simulated storage failure marks export retryable (`failed`) with no false download.
4. **Implement:** build domain module, private storage writer/reader, APIs and `/queue` + `/audit` UI.
5. **Verify:** run format, lint, typecheck, unit/integration tests and build.
6. **Self-review the diff:** verify private storage stays outside `public/`, path traversal is impossible and zero unredacted email bodies appear in logs.

## Constraints
- Follow `AGENTS.md` and mirror `20-feature-F1` golden style.
- Standards: `02-STANDARDS.md §S1` (role/owner scoping, private V5 download auth & path safety, CSV formula escaping), `§S5` (failed export never claims success), `§S6` (`409` optimistic lock, transactional `AuditEntry`), `§S7` (unit + real PG integration tests).
- Do not build: background cron runner (`35`), external email/WhatsApp reminder delivery, or multi-inbox/multi-business aggregated exports.

## Acceptance (done means)
- [ ] `MD-F5-P` and `MD-F5-F` unit + real-PG integration tests pass
- [ ] Task mutations enforce `version` (`409`), role rules and transactional `AuditEntry` chain (`message → rule → saved reply → edit → task`)
- [ ] CSV files live strictly in private storage, escape formula prefixes and reconcile 1:1 with DB rows
- [ ] Format, lint, typecheck and tests pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If optimistic locking, storage permissions or CSV escaping fail after 3 attempts, stop and report the exact DB transaction or serialization error.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered (`MD-F5-P`, `MD-F5-F`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (RBAC on task/export routes, CSV formula escaping, private storage path safety, audit chain). Propose Conventional Commit `feat(queue): implement F5 work queue, CSV export and audit chain`.

## Stop and ask if
`MD-04`, `MD-05` or `MD-06` lacks approval in `_state/SPEC-LOCK.md`, or `EXPORT_STORAGE_DIR`/`EXPORT_BUCKET` mode is undecided.
