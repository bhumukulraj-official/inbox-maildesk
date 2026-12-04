# 39 — Privacy, Consent Hooks & Retention · MailDesk

**Stage:** Build
**Mode:** Agent · **Fresh chat:** no
**Run after:** `24-feature-F5.md`, `35-background-work.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S3,§S5,§S6,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden files (`20-feature-F1.md`) and `35-background-work.md` retention/worker pattern
**Gate:** `MD-06` (export/audit/data retention policy) & `MD-08` (grievance contact / acceptance owner)
**Human inputs needed:** Client legal/counsel review of notice wording and retention schedule (`MD-06`) before moving from synthetic seed to real business data
**Produces:** Privacy notice & consent recording hooks (DPDP Rule 3), user data export/correction/erasure service & operator admin view, scheduled retention cleanup job (`EXPORT_RETENTION_DAYS`, `MD-06`), data inventory doc draft (`docs/handover/DATA_INVENTORY.md` or handover input in `72`), unit + PG integration tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior backend/privacy engineer implementing MailDesk's DPDP technical hooks (inventory, notice/consent, erasure and retention) without making legal compliance claims.

## Context
- `02-STANDARDS.md §S3` (India DPDP Act 2023 & DPDP Rules 2025, core obligations noted as commencing **13 May 2027**): MailDesk handles `User` accounts (`Operator`, `Task owner`) and `EmailMessage` sender/subject/body data (synthetic in pilot, personal data if real mail is introduced per `DEPLOYMENT.md`).
- Technical measures required: (1) itemized privacy notice & un-ticked affirmative `ConsentRecord` + easy withdrawal when real user accounts are onboarded (Rule 3); (2) access, correction and erasure/anonymization of a person's data + visible grievance contact (`MD-08`); (3) scheduled retention cleanup honoring `EXPORT_RETENTION_DAYS` / `MD-06` (deleting expired private CSV files and pruning/anonymizing expired records while keeping Rule 6 1-year security logs free of personal data).
- Scope rule: `SCOPE.md` excludes full legal compliance certification — build technical hooks only and flag notice text / applicability for client's legal counsel.

## Task
1. Build a Privacy & Notice page (`/privacy`) showing itemized data collected (`User`, `EmailMessage`, `ComposedReply`, `Task`, `AuditEntry`, `ExportBatch`), purpose, processor list (hosting, PostgreSQL, private export storage — zero Gmail/LLM/messaging processors), grievance contact placeholder (`MD-08`) and explicit un-ticked consent / withdrawal controls (`ConsentRecord` table from `14`).
2. Build transactional operator/admin data-rights actions: export user's profile/assigned-task summary, correct user profile, and erase/anonymize personal identifiers on request (preserving referential integrity of business `AuditEntry` IDs without retaining deleted PII, subject to `MD-06`).
3. Build a bounded retention cleanup job honoring `EXPORT_RETENTION_DAYS` (`DEPLOYMENT.md`): deletes expired `ExportBatch` files from private storage and marks expired batches purged, logging counts only (no PII).

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md` (`MD-06`, `MD-08`), `14` `ConsentRecord`/`ExportBatch`/`AuditEntry` schema, `16` logger redaction and `24` private storage adapter.
2. **Plan:** ≤ 6 bullets naming files, consent schema/UI, erasure anonymization rules and retention job behavior. Stop if `MD-06` lacks approval.
3. **Tests first:** write unit + real-PG integration tests before code:
   - Consent requires explicit un-ticked affirmative input and records `(userId, purpose, noticeVersion, timestamp, channel)`; withdrawal updates record and blocks further non-essential processing.
   - Data erasure removes/anonymizes `User` personal identifiers without breaking FK integrity or leaking PII in logs.
   - Retention job deletes expired private CSV files past `EXPORT_RETENTION_DAYS` (using injected `Clock`) while keeping non-expired files intact.
4. **Implement:** build `/privacy`, `ConsentRecord` actions, user rights service and retention job.
5. **Verify:** run format, lint, typecheck, unit/integration tests and build.
6. **Self-review the diff:** verify zero legal-certification claims ("is compliant"), zero pre-ticked checkboxes and zero PII in job logs.

## Constraints
- Follow `AGENTS.md` and mirror `20-feature-F1` golden style.
- Standards: `02-STANDARDS.md §S1` (Operator/owner authorization on rights endpoints), `§S3` (DPDP Rules 3 & 6 technical hooks, data minimization, no pre-ticked consent), `§S5` (bounded retention job, zero PII logs), `§S7` (injected `Clock`).
- Do not build: automated legal consent-management SaaS, cookie ad-tracking banners (zero marketing/tracking cookies exist), or cross-business bulk GDPR portals.

## Acceptance (done means)
- [ ] `/privacy` displays itemized notice, zero-external-mail processor list, un-ticked consent and withdrawal control
- [ ] User access/correction/erasure actions and `EXPORT_RETENTION_DAYS` private CSV cleanup tested against real PG with injected `Clock`
- [ ] Security logs remain PII-free during erasure and retention runs
- [ ] Format, lint, typecheck and tests pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If erasure anonymization conflicts with `AuditEntry` retention (`MD-06`) after 3 attempts, stop and ask the owner to clarify `MD-06` before loosening FKs or audit integrity.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs reinforced (`S3` privacy & `MD-06` retention), (4) new dependencies (`none`), (5) assumptions, (6) open questions for client's legal counsel, (7) **human review focus** (notice wording for counsel, anonymization vs audit retention, storage deletion logic). Propose Conventional Commit `feat(privacy): add DPDP notice, consent hooks, erasure and export retention`.

## Stop and ask if
`MD-06` retention periods lack approval in `_state/SPEC-LOCK.md`, or legal wording requires client counsel sign-off before production.
