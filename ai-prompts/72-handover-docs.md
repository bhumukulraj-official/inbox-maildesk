# 72 — As-Built Handover Documentation · MailDesk

**Stage:** Ship
**Mode:** Agent · **Fresh chat:** no
**Run after:** `63-supply-chain-and-license-audit.md`, `70-deployment-staging.md`, `71-backup-restore-runbook.md`
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/operations/DEPLOYMENT.md`, `docs/engineering/TEST_EVIDENCE.md`, `docs/handover/DEPENDENCY_LICENSES.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S3,§S8,§S13`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** Actual implemented codebase (`src/`, `prisma/`, `package.json`, `docs/engineering/TEST_EVIDENCE.md`)
**Gate:** `MD-09` (IP/licence terms noted as open commercial gate unless closed)
**Human inputs needed:** Client support/grievance contact details and final secret-rotation confirmation
**Produces:** `docs/handover/AS_BUILT_HANDOVER.md` (as-built architecture, commands, env/secret rotation guide, DPDP data inventory & processors, dependency/licence summary, known limitations), `CHANGELOG.md` (Keep a Changelog 1.1.0, `0.x`), any needed new ADR in `docs/architecture/ADR.md` (only if approved deviations occurred — propose separately if protected), `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff engineer assembling MailDesk's factual, as-built client handover package strictly from verified code and evidence.

## Context
- `HANDOVER.md` & `02-STANDARDS.md §S13`: Handover docs must describe ONLY what actually exists in the final repository — never planned or out-of-scope features (`SCOPE.md`: zero Gmail, zero SMTP send, zero LLM).
- `02-STANDARDS.md §S8`: Keep `CHANGELOG.md` in Keep a Changelog 1.1.0 format at `0.x` until the named client signatory signs off M3 (`1.0.0` is a human release decision).
- Required handover contents (`HANDOVER.md`, `02-STANDARDS.md §S3, §S13`): as-built module/route/DB map (plus ADR for any approved deviation), verified run/build/migrate/test/scheduler commands, redacted env vars & secret rotation procedure (`SESSION_SECRET`, `DATABASE_URL`, storage creds, removing temporary developer access), DPDP data inventory + processor list (hosting, DB, storage only), dependency & licence summary (`63`), known limitations (`MD-01`..`MD-09` status, pilot scale, no SLA) and links to `TEST_EVIDENCE.md` & `BACKUP_RESTORE_RUNBOOK.md`.

## Task
1. Inspect the final implemented codebase, `package.json`, `.env.example`, `TEST_EVIDENCE.md`, `DEPENDENCY_LICENSES.md` and `BACKUP_RESTORE_RUNBOOK.md`.
2. Write `docs/handover/AS_BUILT_HANDOVER.md` containing strictly verified facts:
   - As-built architecture & state machines actually enforced in code.
   - Exact verified commands (`npm ci`, lint, typecheck, tests, migrations, scheduler CLI, build, start).
   - Secret inventory & step-by-step rotation checklist at handover + developer access revocation steps (`HANDOVER.md`).
   - DPDP data inventory (fields, purposes, retention rules) and processor list (zero external mail/AI providers).
   - Dependency & licence summary referencing `DEPENDENCY_LICENSES.md`, plus explicit known limitations & unclosed commercial/legal items.
3. Create/update `CHANGELOG.md` in Keep a Changelog 1.1.0 format under `[0.1.0]` / `[Unreleased]` (NOT `1.0.0`).
4. Do NOT edit `docs/handover/HANDOVER.md` or `internal-files/*` directly (`73` proposes updates to those).

## Process
1. **Explore (read-only):** trace actual `src/`, routes, DB schema, `package.json`, `.env.example` and prior `63`/`70`/`71` reports.
2. **Plan:** ≤ 6 bullets outlining each section of `AS_BUILT_HANDOVER.md` and `CHANGELOG.md` with exact source evidence.
3. **Tests first:** N/A (documentation stage); verify every command, route path and env var name cited against actual files.
4. **Implement:** write `docs/handover/AS_BUILT_HANDOVER.md` and `CHANGELOG.md`; update `ai-prompts/_state/PROGRESS.md`.
5. **Verify:** cross-check every factual claim against code; run `format:check` / markdown lint / bidi scan if configured.
6. **Self-review the diff:** confirm zero fabricated metrics, zero `1.0.0` premature tag claims, zero secrets and zero edits to `HANDOVER.md` or `internal-files/`.

## Constraints
- Follow `AGENTS.md`. State truthfully that MailDesk is a single-business seeded pilot with zero Gmail/send/LLM.
- Standards: `02-STANDARDS.md §S3` (data inventory & processor list), `§S8` (Keep a Changelog 1.1.0, `0.x` pre-acceptance), `§S13` (as-built facts only, secret rotation).
- Do not build: edits to `HANDOVER.md`, `internal-files/delivery.md` (`73` proposes those), or claims of client acceptance/payment/legal compliance.

## Acceptance (done means)
- [ ] `docs/handover/AS_BUILT_HANDOVER.md` accurately matches the final built code, commands, env vars, data inventory, processors, licences and known limitations
- [ ] `CHANGELOG.md` follows Keep a Changelog 1.1.0 under `0.x` (not `1.0.0`)
- [ ] Zero secrets, zero speculative claims and zero direct edits to `HANDOVER.md` or `internal-files/*`
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If an implementation deviation from `ADR.md` lacks an approved ADR or recorded decision in `SPEC-LOCK.md`/`PROGRESS.md`, stop and flag it for an ADR before finalizing handover docs.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands/cross-checks verified, (3) handover items covered (`§S3`, `§S8`, `§S13`), (4) new dependencies (`none`), (5) assumptions, (6) open items/limitations, (7) **human review focus** (secret-rotation checklist, DPDP inventory for counsel, any ADR gaps). Propose Conventional Commit `docs(handover): add as-built handover guide and initial changelog`.

## Stop and ask if
Code differs materially from `ADR.md` without an approved decision, or `63`/`70`/`71` evidence files are missing.
