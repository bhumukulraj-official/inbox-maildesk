# 11 — Implementation Plan · MailDesk

**Stage:** Start
**Mode:** Plan then Agent · **Fresh chat:** no
**Run after:** `10-discovery-spec-lock.md` (`ai-prompts/_state/SPEC-LOCK.md` exists and owner answered or approved assumptions for `11`)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/product/PILOT_SPEC.md`, `docs/product/SCOPE.md`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** `SPEC-LOCK.md` stack choices (ORM, auth mechanism, export storage mode) and `MD-01`..`MD-06` assumptions approved for planning
**Human inputs needed:** Owner approval of `_state/PLAN.md` before running `12-scaffold.md`
**Produces:** `ai-prompts/_state/PLAN.md`, update to `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff engineer breaking the MailDesk pilot into thin, independently shippable vertical slices aligned with `SPEC-LOCK.md`.

## Context
- MailDesk architecture (`docs/architecture/ARCHITECTURE.md`): Next.js full-stack app + PostgreSQL across 8 domain entities (`EmailMessage`, `LabelRule`, `SavedReply`, `ComposedReply`, `Task`, `Reminder`, `ExportBatch`, `AuditEntry`) plus `User`/`Business`/consent records.
- Stage build prompts cover foundations (`12`–`16`, with `16` running before `20+`), F1–F5 (`20`–`24`), scheduler (`35`), UI/a11y (`38`), and privacy/retention (`39`).
- Testing pyramid (`TESTING_STRATEGY.md`, `02-STANDARDS.md §S7`): unit tests on domain logic, real-PostgreSQL integration tests on handlers/services, Playwright E2E on critical journeys (`MD-F1-P`..`MD-F5-P`), fresh-chat security tests (`53`).

## Task
Produce `ai-prompts/_state/PLAN.md` defining the ordered vertical slices from `12-scaffold` through `39-privacy-consent-retention` (plus test/review stages `50`–`73`). For every slice, specify:
1. **Prompt mapping** (e.g., `12`, `13`, `14`, `15`, `16`, `20`..`24`, `35`, `38`, `39`).
2. **Exact modules, routes/actions, and files to create** (e.g., `src/domain/rules.ts`, `src/app/api/inbox/route.ts`, `prisma/schema.prisma`), keeping domain logic in plain testable TypeScript modules separate from thin Next.js glue.
3. **Approved npm dependencies** (only minimal, maintained packages needed for Next.js, PostgreSQL/ORM, Argon2id/auth, Zod, structured logging, Vitest, Playwright, axe-core — no AI, mail or multi-tenant packages).
4. **Tests & Done checks** mapped to `MD-F1-P/F`..`MD-F5-P/F` and `02-STANDARDS.md`.
Wait for explicit human approval of `PLAN.md` before `12-scaffold.md` runs.

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md`, `ARCHITECTURE.md`, `ADR.md` and `TESTING_STRATEGY.md`.
2. **Plan:** summarize the proposed module layout, dependency list and slice order in ≤ 6 bullets; confirm no `16` ordering violation (`16` precedes `20+`).
3. **Tests first:** N/A (planning artifact); verify every `MD-F*` acceptance ID and entity in `ARCHITECTURE.md` appears in at least one slice.
4. **Implement:** write `ai-prompts/_state/PLAN.md` and update `ai-prompts/_state/PROGRESS.md`.
5. **Verify:** check that no excluded features (`SCOPE.md`: Gmail, SMTP, LLM, multiple inboxes) appear in any slice or dependency.
6. **Self-review the diff:** verify only `ai-prompts/_state/PLAN.md` and `ai-prompts/_state/PROGRESS.md` changed.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Keep architecture minimal: one Next.js app, one PostgreSQL DB, synchronous rules/export (`ADR-004`).
- Standards for this stage: `02-STANDARDS.md §S2` (explicit approved dependency list), `§S6` (API/schema separation, UTC/opaque IDs), `§S7` (test levels per slice).
- Do not build: product code, migrations, `package.json`, or any speculative multi-inbox/Gmail/AI modules.
- Do not change protected files or repo docs.

## Acceptance (done means)
- [ ] `ai-prompts/_state/PLAN.md` maps `12`–`39` into thin vertical slices with exact target paths, approved packages and done criteria
- [ ] `16-cross-cutting-foundations.md` is explicitly ordered before `20-feature-F1.md`
- [ ] Every `MD-F1-P/F`..`MD-F5-P/F` case and `ARCHITECTURE.md` entity is assigned to slices
- [ ] Zero out-of-scope features or unapproved dependencies appear
- [ ] `ai-prompts/_state/PROGRESS.md` updated and owner approval requested

## Failure budget
If unresolved decisions in `SPEC-LOCK.md` prevent naming a slice's schema or dependencies after 3 checks, stop and ask the owner to close the blocker first.

## Output contract
Finish with a **verification report**: (1) files changed, (2) plan completeness checks, (3) case IDs mapped across slices, (4) proposed dependency list for owner approval, (5) assumptions, (6) open questions, (7) **human review focus** (dependency list & slice boundaries in `PLAN.md`). Propose a docs-state Conventional Commit (`docs(plan): add implementation slice plan`).

## Stop and ask if
`SPEC-LOCK.md` lacks stack choices (ORM/auth/export storage), or a slice requires an extra dependency or crosses `SCOPE.md`.
