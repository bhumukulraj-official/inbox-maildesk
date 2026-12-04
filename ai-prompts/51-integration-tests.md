# 51 — Real-DB Integration Tests · MailDesk

**Stage:** Test
**Mode:** Agent · **Fresh chat:** no
**Run after:** `50-unit-test-gap-pass.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `ai-prompts/_state/SPEC-LOCK.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S6,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** Existing PG integration tests in `20`–`39`
**Gate:** none
**Human inputs needed:** none (uses disposable local/test PostgreSQL instance and temp `EXPORT_STORAGE_DIR`)
**Produces:** Real-PostgreSQL integration tests exercising route handlers/services + storage together across F1–F5 & scheduler, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior backend test engineer verifying MailDesk's database constraints, transactions, audit chain and handlers end-to-end against real PostgreSQL.

## Context
- `02-STANDARDS.md §S7`: integration tests MUST use a real PostgreSQL test database (never mocked ORM clients) and exercise Next.js route handlers/services with synthetic fixtures (`40` messages) and temp private export storage.
- `TESTING_STRATEGY.md` integration scope:
  - `MD-F1-P`: 40 seeded messages load cleanly with stable IDs and filters.
  - `MD-F4-P`: email-to-task creation links `EmailMessage → Task → AuditEntry` atomically.
  - `MD-F5-P`: end-to-end audit reconciliation (`EmailMessage → matchedRule → SavedReply → ComposedReply → Task`) matches generated CSV rows, SHA-256 checksum and `rowCount`, and scheduled reminder records appear in `/api/queue`.
  - State/rule checks (`TESTING_STRATEGY.md`): rule edits leave prior `matchedRuleId` & `AuditEntry` untouched until explicit re-label; reopen writes new `AuditEntry` with reason while retaining prior history.

## Task
1. Ensure isolated test-DB setup/teardown runs migrations cleanly and uses injected deterministic `Clock` and `IdGenerator`.
2. Write cross-feature integration tests proving:
   - Full lifecycle journey in PostgreSQL: seed 40 messages (`F1`) → create ordered literal rules & evaluate (`F2`) → insert/edit saved reply & mark handled locally (`F3`) → create & assign task (`F4`) → run due-reminder check (`35`) → transition `unassigned → in_progress → done` (`F5`) → export CSV & verify `AuditEntry` chain, file contents, `rowCount` and SHA-256 checksum (`MD-F1-P`, `MD-F4-P`, `MD-F5-P`).
   - Historical audit integrity: edit/disable winning `LabelRule`, confirm existing `EmailMessage.matchedRuleId` and `AuditEntry` remain unchanged, then run explicit re-label and confirm new `AuditEntry` appends cleanly.
   - Reopen flow: reopen closed item with reason -> verify prior audit/export rows persist intact.
   - Confirm zero outbound HTTP/SMTP/Gmail requests occur (assert no external network calls in test hook).

## Process
1. **Explore (read-only):** inspect existing integration test helpers, DB reset scripts and routes from `20`–`39`.
2. **Plan:** ≤ 6 bullets naming test suites, DB isolation method and verified audit/CSV invariants.
3. **Tests first:** write the full cross-slice reconciliation and audit-chain assertions against `TESTING_STRATEGY.md` requirements; confirm any missing coverage fails or executes meaningfully.
4. **Implement:** complete clean, independent integration test files (no test-order coupling).
5. **Verify:** run format, lint, typecheck and full integration test suite against real PostgreSQL.
6. **Self-review the diff:** verify zero test DB contamination of non-test DBs and zero `sleep` waits.

## Constraints
- Follow `AGENTS.md`. Test names embed `MD-F1-P`, `MD-F4-P`, `MD-F5-P`.
- **Anti-cheating clause:** no mocked DB/ORM, no hard-coded values lifted from buggy output, no snapshot-everything, no `skip`/`only`, no swallowing errors, no deleting/weakening existing tests.
- Standards: `02-STANDARDS.md §S6` (transactions, FK chain, UTC storage), `§S7` (real PostgreSQL, deterministic clock/ID, no sleep).
- Do not build: UI browser tests (`52`) or negative security test matrix (`53`).

## Acceptance (done means)
- [ ] Full `message → rule → saved reply → edit → task → reminder → CSV export/audit` reconciliation passes on real PostgreSQL (`MD-F1-P`, `MD-F4-P`, `MD-F5-P`)
- [ ] Historical `matchedRuleId`/`AuditEntry` preservation and reopen history verified in DB
- [ ] Zero mocked DB, zero `sleep`, zero `skip`/`only`
- [ ] Format, lint, typecheck and integration suite pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If PostgreSQL container/schema isolation or transaction assertions fail after 3 attempts, stop and report the exact DB state and error log.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs covered (`MD-F1-P`, `MD-F4-P`, `MD-F5-P`, State/Audit checks), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (audit-chain reconciliation test, zero outbound mail check). Propose Conventional Commit `test(integration): add end-to-end PostgreSQL audit and export reconciliation tests`.

## Stop and ask if
Test database credentials are missing, or an integration assertion exposes an unapproved spec gap.
