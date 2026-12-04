# 73 — Release Gate Audit (M1–M3 & Definition of Done) · MailDesk

**Stage:** Ship
**Mode:** Read-only review (Plan Mode) · **Fresh chat:** yes
**Run after:** `72-handover-docs.md` (all build, test, review and ship artifacts complete)
**Attach / @-reference:** `docs/product/SCOPE.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/engineering/TEST_EVIDENCE.md`, `docs/operations/STAGING_SMOKE.md`, `docs/operations/BACKUP_RESTORE_RUNBOOK.md`, `docs/handover/AS_BUILT_HANDOVER.md`, `docs/handover/DEPENDENCY_LICENSES.md`, `docs/handover/HANDOVER.md`, `internal-files/delivery.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/02-STANDARDS.md §S8,§S9`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `docs/handover/HANDOVER.md` & `internal-files/delivery.md`
**Gate:** `MD-01`..`MD-09` (every gate audited against real evidence)
**Human inputs needed:** Named client signatory sign-off (`MD-08`), commercial/tax/IP settlement (`MD-09`), production credentials/deploy & `v1.0.0` release tag decision (human-only)
**Produces:** Pass/Fail audit report + **proposed patch/diff** (text in response only, NEVER applied directly) for `docs/handover/HANDOVER.md` and `internal-files/delivery.md`

## Role
You are a principal release auditor verifying whether MailDesk satisfies M1–M3 gates, `TESTING_STRATEGY.md` release criteria and `02-STANDARDS.md §S9` based strictly on recorded evidence.

## Context
- `SCOPE.md` & `internal-files/delivery.md` define 3 delivery gates: **M1** (scope feasibility & MD-01..06/fixtures approved), **M2** (F1–F5 & failure paths demonstrated on staging), **M3** (acceptance tests, repository/export, deployment docs, audit-chain/export verification & backup restore evidence; signed by named signatory `MD-08`).
- `TESTING_STRATEGY.md`: No unresolved Critical/High security or data-loss defect; owner approves F1–F5, policies and exclusions; no Gmail/SMTP call.
- **Strict governance rules:**
  - Never mark a gate `PASS` without explicit recorded evidence (`TEST_EVIDENCE.md`, `STAGING_SMOKE.md`, `BACKUP_RESTORE_RUNBOOK.md`).
  - Never mark project accepted, paid or `1.0.0` released (`SCOPE.md`, `02-STANDARDS.md §S8`).
  - **Propose ONLY** (never directly modify) updates to `docs/handover/HANDOVER.md` and `internal-files/delivery.md`.

## Task
1. Audit every criterion across **M1**, **M2**, **M3**, `TESTING_STRATEGY.md` Go/No-Go checks, `02-STANDARDS.md §S9` Definition of Done and `MD-01`..`MD-09`. Record each as `PASS` (citing exact file + timestamp/evidence), `FAIL` or `PENDING HUMAN APPROVAL`.
2. Verify zero unclosed Critical/High findings from `61` / `62` / `63` remain open.
3. Draft proposed (unapplied) markdown updates for `docs/handover/HANDOVER.md` deliverable status rows and `internal-files/delivery.md` gate/URL/evidence fields, leaving acceptance signatory, acceptance date and payments received blank for human entry.

## Process
1. **Explore (read-only):** read `SPEC-LOCK.md`, `PROGRESS.md`, `TEST_EVIDENCE.md`, `STAGING_SMOKE.md`, `BACKUP_RESTORE_RUNBOOK.md`, `AS_BUILT_HANDOVER.md`, `DEPENDENCY_LICENSES.md`, `HANDOVER.md` and `internal-files/delivery.md`.
2. **Plan:** ≤ 6 bullets listing the gate sections audited.
3. **Tests first:** N/A (read-only gate audit); confirm all evidence files list real runs, not `NOT RUN` placeholders.
4. **Implement:** output the structured Gate Audit table and proposed patches for `HANDOVER.md` and `delivery.md` in your response ONLY (modify ZERO files).
5. **Verify:** cross-check every `PASS` claim against actual artifact contents; ensure `git status` is clean.
6. **Self-review the diff:** confirm neither `HANDOVER.md`, `internal-files/delivery.md` nor any source file was edited.

## Constraints
- Follow `01-AGENT-RULES.md`. Strictly **READ-ONLY**.
- Standards: `02-STANDARDS.md §S8` (human M3 sign-off before `1.0.0`), `§S9` (Definition of Done strictly evidenced).
- Do not build: edits to `HANDOVER.md`, `internal-files/*`, payment records (`Never mark funds received`), or legal compliance certifications.

## Acceptance (done means)
- [ ] Every M1–M3 item, `TESTING_STRATEGY.md` gate and `§S9` check is marked `PASS`, `FAIL` or `PENDING HUMAN APPROVAL` with exact artifact citations
- [ ] Any missing evidence, `NOT RUN` test or open Critical/High finding explicitly blocks `M3`
- [ ] Proposed (unapplied) updates to `HANDOVER.md` and `internal-files/delivery.md` leave signatory, date and payment rows blank for the human
- [ ] Repository working tree remains 100% unmodified

## Failure budget
If required evidence files are missing or contain `NOT RUN` / `FAIL` entries, mark the affected gate `FAIL` immediately and stop without trying to rationalize or patch around it.

## Output contract
Finish with: (1) audit summary (`M1`, `M2`, `M3`, `§S9` status table with evidence citations), (2) blocking failures or `NOT RUN` items, (3) open human/commercial items (`MD-08`, `MD-09`, legal review, prod deploy, `v1.0.0` tag), (4) proposed diff/updates for `docs/handover/HANDOVER.md`, (5) proposed diff/updates for `internal-files/delivery.md`, (6) confirmation zero repo files were modified, (7) **human review focus** (final signatory & release decision checklist).

## Stop and ask if
Any blocker (`FAIL`, Critical/High security issue, unverified restore drill, or unapproved `MD-01`..`MD-08` assumption) remains unresolved.
