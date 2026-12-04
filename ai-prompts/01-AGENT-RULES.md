# MailDesk — Agent Rules (copy to `AGENTS.md` in `12-scaffold`)

**Product:** MailDesk — single-business seeded 40-message inbox with literal label rules, local saved-reply editing, owned task queue, in-app reminders, CSV export and audit chain (`docs/product/PILOT_SPEC.md`).
**Stack:** Next.js (App Router, TypeScript strict), PostgreSQL (`docs/architecture/ADR.md`). ORM/auth/storage details: `[FILL AFTER 12-scaffold]`.

## Doc Map
- Feature behavior, roles, state machine & open decisions (`MD-01`..`MD-09`): `docs/product/PILOT_SPEC.md`
- Scope fence & exclusions: `docs/product/SCOPE.md`
- Entities, access & security model: `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`
- Acceptance case IDs (`MD-F1-P/F`..`MD-F5-P/F`): `docs/engineering/TESTING_STRATEGY.md`
- Env vars, deploy & incident runbook: `docs/operations/DEPLOYMENT.md`
- Standards checklist (`S1`–`S13`): `ai-prompts/02-STANDARDS.md`
- Locked choices & slice plan: `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`

## Repo Commands (`[FILL AFTER 12-scaffold]` from `package.json`)
- Format: `[FILL AFTER 12-scaffold]`
- Lint: `[FILL AFTER 12-scaffold]`
- Typecheck: `[FILL AFTER 12-scaffold]`
- Unit / Integration / E2E tests: `[FILL AFTER 12-scaffold]` (proposed `npm test` in `DEPLOYMENT.md`)
- Audit / Build / Migrate: `[FILL AFTER 12-scaffold]` (proposed `npm audit`, `npm run build`, `npx prisma migrate deploy`)

## Do Not Build (`SCOPE.md`)
- No Gmail/IMAP/live mailbox sync, OAuth mailbox connectors, SMTP or any outbound mail send action (`handledLocally` is never "sent").
- No LLM/AI rule evaluation, drafting or interpreting email text as instructions; rules are literal string matches only.
- No multiple inboxes, multi-team SaaS/enterprise multi-tenancy, public signup, external email/SMS/WhatsApp reminders or native mobile apps.

## Security & Privacy Non-Negotiables (`PILOT_SPEC.md`, `02-STANDARDS.md §S1,§S3`)
- Enforce auth, role checks (`Operator`, `Task owner`, `Worker`), `businessId` scope and owner checks on the server for every request/mutation.
- Render `EmailMessage` fields strictly as plain text / escaped content; never execute scripts or HTML inside email bodies.
- Validate inputs with Zod; parameterize DB queries; guard `Task` writes with `version` (`409` on stale write); escape CSV formula prefixes (`=`, `+`, `-`, `@`, `\t`, `\r`).
- Never log secrets, session tokens or unredacted email/reply bodies; use synthetic seed data only (`SEED_INBOX_PATH`).

## Code Style & Change Discipline
- Mirror the nearest existing file first, then the `20-feature-F1` golden example, then framework idioms.
- Use MailDesk domain names (`EmailMessage`, `LabelRule`, `SavedReply`, `ComposedReply`, `Task`, `Reminder`, `ExportBatch`, `AuditEntry`), not `data`, `item`, `manager`, `helper`, `utils`.
- Keep functions small and plain; prefer plain functions/data over class hierarchies, factories or single-use abstractions (tolerate duplication until the third use).
- Validate at boundaries; handle errors only where recovery/retry/envelope mapping adds value. Never swallow errors or use `any`/non-null assertions without a justifying comment.
- Comment only non-obvious *why* (e.g. `// MD-F5: stale task version returns 409`); no narration, banner dividers, emojis, TODOs without owner/ID, commented-out code or AI mentions.
- Small focused diffs; no drive-by edits. Never add dependencies outside `PLAN.md` without asking first; every import must exist in the lockfile.
- Commits follow Conventional Commits 1.0.0 (`02-STANDARDS.md §S8`). Never edit, skip or weaken existing tests.

## Protected Files (edit ONLY when current prompt's `Produces` explicitly lists them)
- `AGENTS.md`, `.cursor/rules/*`, `.github/workflows/*`, `Dockerfile*`, `compose*`, `package.json` lifecycle scripts (`postinstall`/`prepare`/`prebuild`), lockfiles (outside approved dep updates), lint/format/TS configs, `.env*`, applied DB migrations, existing tests (add only).

## Verification & Escalation
- Run real repo commands for format, lint, typecheck, tests and audit; report exact output (`NOT RUN` if skipped). Never invent commands or claim "should work".
- Stop and ask immediately if an open decision (`MD-01`..`MD-09`) is unclosed, docs contradict, a dependency isn't in `PLAN.md`, work crosses scope or touches real/prod data.
- End every stage with a **verification report**: (1) files changed, (2) exact commands run + results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) **human review focus** (security files, tests, protected files).
