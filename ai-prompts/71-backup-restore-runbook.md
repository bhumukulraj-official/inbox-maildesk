# 71 — Backup, Restore Drill & Incident Runbook · MailDesk

**Stage:** Ship
**Mode:** Agent + Human ops execution · **Fresh chat:** no
**Run after:** `70-deployment-staging.md`
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md`, `docs/handover/HANDOVER.md`, `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S3,§S5`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `DEPLOYMENT.md §"Backups, retention and recovery ownership" & §"Minimal incident runbook"`
**Gate:** `MD-06` (backup/export retention period approved or documented assumption)
**Human inputs needed:** Staging/isolated restore target PostgreSQL DB + private export backup artifact (`EXPORT_STORAGE_DIR` / `EXPORT_BUCKET`) + client backup owner contact
**Produces:** Executable backup/restore runbook & breach/incident guide (`docs/operations/BACKUP_RESTORE_RUNBOOK.md`) with recorded isolated restore drill evidence, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior SRE documenting MailDesk's backup/restore procedures, executing an isolated restore drill for M3 evidence and codifying incident/breach response.

## Context
- `DEPLOYMENT.md` & `TESTING_STRATEGY.md`: Baseline requires daily encrypted PostgreSQL + private-export backups (7 daily copies, stored separately from production credentials), and **at least one isolated restore drill recorded before M3** and after material schema changes. No recovery SLA (RPO/RTO) is sold at ₹34,000.
- `DEPLOYMENT.md` incident scenarios: (1) incorrect rule/label/task state, (2) message/task exposure, (3) bad deploy/migration, (4) database/storage outage.
- `02-STANDARDS.md §S3` (DPDP Rule 7 breach readiness): if real personal data is ever onboarded, the runbook must let the client notify each affected individual and the Data Protection Board without delay, with a detailed report within **72 hours**, answering *what, when, how many, which data* using `AuditEntry` and PII-free security logs.

## Task
1. Create `docs/operations/BACKUP_RESTORE_RUNBOOK.md` with exact commands and ownership for:
   - Encrypted daily PostgreSQL dump + private CSV export archive backup (`BACKUP_RETENTION_DAYS` / `MD-06`, stored outside prod credentials).
   - Step-by-step isolated restore into a clean disposable database + storage directory, followed by integrity verification (`EmailMessage = 40`, `LabelRule`, `Task`, `AuditEntry` chain, `ExportBatch` SHA-256 checksum match).
   - All 4 `DEPLOYMENT.md` incident playbooks + DPDP Rule 7 72-hour breach-intimation checklist (flagging client legal counsel ownership).
2. Execute the restore drill on an **isolated test/staging backup** (never dropping production/staging live DBs!), record actual row counts, checksums, timing and operator/timestamp in `BACKUP_RESTORE_RUNBOOK.md`, and update `ai-prompts/_state/PROGRESS.md`.

## Process
1. **Explore (read-only):** inspect `DEPLOYMENT.md`, `14` DB schema, `24` export checksum format and `39` security log structure.
2. **Plan:** ≤ 6 bullets naming backup commands, isolated restore DB target, verification queries and incident/breach sections.
3. **Tests first:** define restore verification assertions (exact row counts, foreign keys intact, CSV SHA-256 checksum verified, `/api/health/ready` green against restored DB).
4. **Implement:** write `docs/operations/BACKUP_RESTORE_RUNBOOK.md` and run the isolated restore drill (recording real output, or marking `NOT RUN` with reason if human ops hasn't provided backup target).
5. **Verify:** confirm zero production credentials or real PII in the runbook and every command tested on the isolated target succeeds.
6. **Self-review the diff:** verify clear separation between technical runbook steps and client-owned legal/RPO disclaimers (`SCOPE.md`).

## Constraints
- Follow `AGENTS.md`. Never restore onto or drop a non-isolated DB (`02-STANDARDS.md §S2`).
- Standards: `02-STANDARDS.md §S3` (DPDP Rule 7 breach readiness without claiming legal certification), `§S5` (drilled backup restore recorded, admin ops via scripts not hidden endpoints).
- Do not build: automated multi-region failover clusters or SLA guarantees excluded by `SCOPE.md`.

## Acceptance (done means)
- [ ] `docs/operations/BACKUP_RESTORE_RUNBOOK.md` covers daily encrypted PG+export backup, isolated restore steps, all 4 `DEPLOYMENT.md` incident scenarios and DPDP Rule 7 72h breach steps
- [ ] Isolated restore drill executed and verified (row counts + export SHA-256 checksum + timestamp recorded; zero unrun claims)
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If the isolated restore drill fails due to missing PostgreSQL tools (`pg_dump`/`pg_restore`) or corrupt export paths after 3 attempts, stop and report the exact failure output.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact backup/restore commands run and verified counts/checksums, (3) M3 & `§S3`/`§S5` requirements satisfied, (4) new dependencies (`none`), (5) assumptions, (6) open questions (client backup owner contact), (7) **human review focus** (restore drill evidence for M3, DPDP Rule 7 breach contacts for legal review). Propose Conventional Commit `docs(ops): add backup restore drill evidence and incident runbook`.

## Stop and ask if
Isolated restore target is unavailable, any step risks touching a live/non-test database, or `MD-06` retention ownership is unclear.
