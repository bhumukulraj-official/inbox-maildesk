# 14 — Database Schema, Migrations & Synthetic Seed · MailDesk

**Stage:** Start
**Mode:** Agent · **Fresh chat:** no
**Run after:** `12-scaffold.md`, `13-ci-guardrails.md` (`ai-prompts/_state/SPEC-LOCK.md` & `PLAN.md` approved)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/product/PILOT_SPEC.md`, `docs/operations/DEPLOYMENT.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S3,§S6,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `src/env.ts`
**Gate:** `MD-02`, `MD-04`, `MD-06`, `MD-08` (closed or approved assumption in `_state/SPEC-LOCK.md`)
**Human inputs needed:** Representative 40-message fixture & synthetic owner list if `MD-08` closed; otherwise owner sign-off to use synthetic 40-message dev fixture
**Produces:** ORM schema (`prisma/schema.prisma` or locked ORM equivalent), initial reversible migration, DB client module, synthetic 40-message seed fixture & idempotent seed runner, schema constraint tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior PostgreSQL and TypeScript engineer modeling MailDesk's entities, invariants and synthetic 40-message inbox.

## Context
- `ARCHITECTURE.md` / `ADR-002`: PostgreSQL stores `Business`, `User`, `EmailMessage`, `LabelRule`, `SavedReply`, `ComposedReply`, `Task`, `Reminder`, `ExportBatch`, `AuditEntry`, plus `ConsentRecord` (`02-STANDARDS.md §S3`).
- Key invariants: opaque IDs + unique `(businessId, seedKey)` on `EmailMessage`; unique `(businessId, priority)` on `LabelRule`; `Task.version` optimistic lock; partial unique active task per message (unless `MD-04` allows multiple); `Reminder` never has a `delivered` status; `AuditEntry` append-only linking `message → rule → saved reply → composed reply → task`; UTC `timestamptz` timestamps.
- `MD-F1-F`: repeated seed load must never duplicate messages (`40` exact synthetic records).

## Task
1. Define the PostgreSQL schema and initial reversible migration for all MailDesk entities, foreign keys, check/unique constraints and indexes on `(businessId, status)`, `(businessId, ownerId, status)`, `(dueAt)`, `(seedKey)`.
2. Create a 40-message synthetic seed fixture (`SEED_INBOX_PATH`, including benign newsletters, client inquiries and harmless XSS-probe strings like `<script>alert(1)</script>` for `MD-F1-F` testing, zero real PII) and synthetic `Operator` / `Task owner` accounts.
3. Implement an idempotent seed loader that inserts/verifies the 40 messages inside a transaction without creating duplicates on re-run and fails cleanly on malformed fixtures (`MD-F1-F`).

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md`, `PLAN.md`, `ARCHITECTURE.md` and `src/env.ts`. Check PostgreSQL connectivity for tests.
2. **Plan:** ≤ 6 bullets listing tables, unique/FK constraints, indexes and seed fixture path. Stop if `MD-02`/`MD-04`/`MD-06`/`MD-08` lacks an approved default.
3. **Tests first:** write real-PostgreSQL tests verifying unique `(businessId, seedKey)` idempotency (`40` messages on double seed), unique rule priority, single active task constraint and malformed seed rejection (`MD-F1-P`, `MD-F1-F`). Confirm failure first.
4. **Implement:** create schema, migration, DB client, synthetic 40-message fixture and seed script.
5. **Verify:** run migration on a fresh test DB, run seed twice, run format, lint, typecheck and schema tests.
6. **Self-review the diff:** confirm zero real personal data, zero Gmail/SMTP fields and reversible migration SQL.

## Constraints
- Follow `AGENTS.md`. Use exact entity/field names from `ARCHITECTURE.md`.
- Standards: `02-STANDARDS.md §S1` (parameterized ORM queries only), `§S5` (expand-contract backward-compatible migration), `§S6` (opaque IDs, `timestamptz`, DB constraints, indexed FKs), `§S7` (synthetic data only).
- Do not build: Gmail OAuth token tables, multi-inbox workspace sync, or outbound mail queue tables.
- Protected files touched here (permitted by *Produces*): initial migration files only. Never edit applied migrations later.

## Acceptance (done means)
- [ ] All `ARCHITECTURE.md` entities + `ConsentRecord` exist in schema with FK chain and required unique/version constraints
- [ ] Seed loads exact 40 synthetic messages once; re-running leaves count at 40 (`MD-F1-P`, `MD-F1-F`)
- [ ] Malformed seed fixture fails cleanly with zero partial inserts (`MD-F1-F`)
- [ ] Format, lint, typecheck, migration check and DB tests pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If PostgreSQL migration or unique-constraint setup fails after 3 attempts, stop and report the exact migration error and schema diff.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs (`MD-F1-P`, `MD-F1-F` schema layer), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (schema constraints, indexes, seed fixture data). Propose Conventional Commit `feat(db): add MailDesk PostgreSQL schema, migration and synthetic seed`.

## Stop and ask if
`MD-02`, `MD-04`, `MD-06` or `MD-08` has neither a closed answer nor an approved assumption in `_state/SPEC-LOCK.md`.
