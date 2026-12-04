# 10 — Discovery & Spec Lock · MailDesk

**Stage:** Start
**Mode:** Plan then Agent (read-only on product repo) · **Fresh chat:** yes
**Run after:** none (first prompt in the suite)
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `docs/handover/HANDOVER.md`, `internal-files/quote-and-cost.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** `MD-01`, `MD-02`, `MD-03`, `MD-04`, `MD-05`, `MD-06`, `MD-08`, `MD-09`
**Human inputs needed:** Owner answers (or explicit sign-off on proposed conservative defaults) for `MD-01`..`MD-06`, `MD-08`, and stack choices (ORM, auth library, CSV storage mode)
**Produces:** `ai-prompts/_state/SPEC-LOCK.md`, update to `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff engineer locking the MailDesk specification before any architecture or code is written for this Next.js + PostgreSQL pilot.

## Context
- MailDesk is a ₹34,000 single-business pilot: 40 seeded messages, ordered literal rules, local saved-reply edits, owned task queue, in-app reminders, CSV export and audit chain (`docs/product/PILOT_SPEC.md`).
- No source code exists yet (`docs/architecture/ARCHITECTURE.md`). `DEPLOYMENT.md` proposes Prisma and `EXPORT_STORAGE_DIR`/`EXPORT_BUCKET`, while `ADR-003` leaves the auth library open.
- `MD-07` (queue + export/audit in ₹34k scope) is resolved; `MD-01`..`MD-06` and `MD-08` block build/acceptance; `MD-09` blocks quote/contract (`PILOT_SPEC.md §3`).
- Doc tensions to lock explicitly: (1) `PILOT_SPEC.md §F2` assigns rule eval to Worker while `ADR-004` makes it synchronous; (2) `PILOT_SPEC.md §F1/F3` mentions Task-owner "permitted fields" and "another owner's composed reply" vs Operator-only F3; (3) reopen target state after `task_or_closed` / `done` is unspecified.

## Task
Inspect all planning docs and write `ai-prompts/_state/SPEC-LOCK.md` containing:
1. **Open-Decision Ledger (`MD-01`..`MD-09` + open stack decisions):** ID, owner, impact, and a conservative default marked `ASSUMPTION — needs owner approval` (e.g., first-match-wins priority order & case-insensitive literal match; strict single active task per message; `Asia/Kolkata` timezone; Prisma + maintained session auth; `EXPORT_STORAGE_DIR` outside web root).
2. **Doc-Tension Resolutions:** proposed defaults for synchronous worker-context rule evaluation, Task-owner read visibility (linked task messages only, no `SavedReply` edits), and reopen target state.
3. **Confirmed Risk Flags & Data Classification:** verify `PERSONAL_DATA=YES`, `SCHEDULER=YES`, `UI=YES`, `PAYMENTS=NO`, `LLM=NO`, `FILE_UPLOAD=NO`, `EXTERNAL_FETCH=NO`, `INBOUND_WEBHOOK=NO`, `MULTI_TENANT=NO`, `REALTIME=NO`, `PDF_OR_DOCX_EXPORT=NO`, `PUBLIC_UI=NO` (`02-STANDARDS.md`).
4. **Owner Decision Questionnaire:** at most **7 sharp questions** covering `MD-01`..`MD-06`, `MD-08` and stack choices so the human can unblock `11`–`24`.

## Process
1. **Explore (read-only):** read every attached planning document and verify no source code or hidden config contradicts them.
2. **Plan:** reply with at most 6 bullets summarizing the decisions, contradictions and risk flags found. Wait if docs are inaccessible.
3. **Tests first:** N/A for read-only discovery; verify instead that every `MD-01`..`MD-09` ID, role (`Operator`, `Task owner`, `Worker`) and `MD-F1`..`MD-F5` ID appears accurately.
4. **Implement:** write `ai-prompts/_state/SPEC-LOCK.md` and mark `10` as `DONE` (with open assumptions noted) in `ai-prompts/_state/PROGRESS.md`.
5. **Verify:** re-read `SPEC-LOCK.md` against `PILOT_SPEC.md`, `SCOPE.md` and `02-STANDARDS.md`; confirm zero edits outside `ai-prompts/_state/`.
6. **Self-review the diff:** check `git status` / file list to guarantee no docs, `internal-files/` or source files were modified.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Keep every default aligned with `SCOPE.md` (single business, 40 messages, no Gmail, no send, no LLM).
- Standards for this stage: `02-STANDARDS.md §S1` (confirm role/data boundary), `§S3` (confirm DPDP data classification & synthetic boundary), `§S9` (no unapproved hidden assumptions).
- Do not build: application code, migrations, `package.json`, or any Gmail/send/multi-tenant spec expansion.
- Never silently resolve an open decision without marking it `ASSUMPTION — needs owner approval`.
- Do not edit protected files or any file outside `ai-prompts/_state/SPEC-LOCK.md` and `ai-prompts/_state/PROGRESS.md`.

## Acceptance (done means)
- [ ] `ai-prompts/_state/SPEC-LOCK.md` covers `MD-01`..`MD-09`, all 3 doc tensions, stack choices (ORM, auth, export storage), all risk flags and data classification
- [ ] Conservative defaults are clearly marked `ASSUMPTION — needs owner approval`
- [ ] Owner questionnaire has ≤ 7 sharp, answerable questions
- [ ] Zero files outside `ai-prompts/_state/` modified
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If doc reading reveals missing files or unresolvable ambiguity after 3 passes, stop and report the exact missing doc or contradiction rather than inventing requirements.

## Output contract
Finish with a **verification report**: (1) files changed, (2) checks run, (3) case IDs mapped (`N/A` discovery), (4) new dependencies (`none`), (5) assumptions marked for owner approval, (6) up to 7 sharp owner questions, (7) **human review focus** (owner sign-off needed on `SPEC-LOCK.md` before `11-plan.md`). Do not propose a code commit unless requested.

## Stop and ask if
Any planning document is missing or unreadable, or the owner rejects all proposed defaults before `11-plan.md` starts.
