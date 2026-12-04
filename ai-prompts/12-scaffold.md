# 12 — Project Scaffold & Tooling · MailDesk

**Stage:** Start
**Mode:** Agent · **Fresh chat:** no
**Run after:** `11-plan.md` (`ai-prompts/_state/PLAN.md` approved by owner)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/ADR.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** Owner approved `PLAN.md` and its dependency list (`02-STANDARDS.md §S2`)
**Human inputs needed:** Approval to install pinned npm packages and confirm Node.js LTS target
**Produces:** `package.json`, `package-lock.json`, `tsconfig.json`, lint/format configs, test runner configs, `src/env.ts` (initial schema), `.env.example`, `.cursorignore`, `AGENTS.md` (from `01-AGENT-RULES.md`, commands filled), `README.md` (real commands only), `ai-prompts/01-AGENT-RULES.md` (commands filled), `ai-prompts/_state/PROGRESS.md`, initial commit

## Role
You are a senior TypeScript/Next.js engineer setting up MailDesk's deterministic build, lint, test and environment foundation.

## Context
- `ADR-001` / `DEPLOYMENT.md`: Next.js full-stack TypeScript app on Node.js with PostgreSQL and private CSV export storage.
- `DEPLOYMENT.md` proposes env keys (`APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `SEED_INBOX_PATH`, `SEED_MESSAGE_COUNT`, `EXPORT_STORAGE_DIR`/`EXPORT_BUCKET`, `LOG_LEVEL`, rule/reply/task/reminder config keys).
- `02-STANDARDS.md §S2`: never guess versions from memory; verify current stable/LTS releases on npm/Node at scaffold time, check package age/downloads/licences and pin versions in `package-lock.json`.

## Task
Scaffold the MailDesk repository:
1. Verify current Node.js LTS and look up current stable releases for the approved `PLAN.md` stack (Next.js, React, TypeScript, ORM, Zod, ESLint/Prettier, Vitest, Playwright, `@axe-core/playwright`). Pin exact or lockfile-committed versions and run `npm audit`.
2. Configure strict TypeScript (`strict: true`, `noUncheckedIndexedAccess: true`), Prettier, ESLint (zero `any` warnings), Vitest and Playwright harnesses with a trivial smoke test confirming runners execute.
3. Add Zod-backed env schema (`src/env.ts` matching `DEPLOYMENT.md` keys, failing fast with non-secret error messages) and redacted `.env.example` using synthetic placeholder values only.
4. Create `.cursorignore` excluding `.env*`, `*.pem`, `*.key`, and local export directories; copy `01-AGENT-RULES.md` to `AGENTS.md` and populate real `package.json` commands in both files.
5. Update `README.md` with only verified run, test, lint, format, typecheck and audit commands (do not delete existing planning context summaries if kept, or keep accurate pilot status).

## Process
1. **Explore (read-only):** inspect existing `README.md`, `.gitignore` and `PLAN.md`. Check Node/npm versions in the shell.
2. **Plan:** ≤ 6 bullets listing packages to install, verified versions/licences, scripts and config files. Stop if any package isn't in `PLAN.md`.
3. **Tests first:** write an initial env-validation unit test (missing `SESSION_SECRET` / `DATABASE_URL` fails fast) and a runner smoke test; confirm they fail before `src/env.ts` exists.
4. **Implement:** scaffold configs, `src/env.ts`, `.env.example`, `.cursorignore`, `AGENTS.md` and `README.md`.
5. **Verify:** run formatter, linter, `tsc --noEmit`, unit test smoke, `next build` and `npm audit`. Fix until green.
6. **Self-review the diff:** confirm `.env*` is not committed, `.cursorignore` blocks secrets and zero feature code crept in.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`. Use `DEPLOYMENT.md` env variable names consistently.
- Standards for this stage: `02-STANDARDS.md §S1` (no `NEXT_PUBLIC_*` secrets), `§S2` (verify package age/licences, `.cursorignore`, lockfile), `§S5` (fail-fast env schema), `§S13` (real README commands only).
- Do not build: DB models/migrations (`14`), auth (`15`), or any Gmail/SMTP/LLM packages.
- Protected files created/updated here (permitted by *Produces*): `AGENTS.md`, `package.json`, `package-lock.json`, lint/format/TS configs, `.env.example`.

## Acceptance (done means)
- [ ] Format, lint, strict typecheck, env-schema unit test, build and `npm audit` run and pass from `package.json` scripts
- [ ] `.env.example` contains only fake synthetic defaults; `.cursorignore` blocks `.env*` and private keys
- [ ] `AGENTS.md` and `01-AGENT-RULES.md` contain exact verified commands (replacing `[FILL AFTER 12-scaffold]`)
- [ ] `README.md` lists only commands tested in this stage
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If package installation, registry checks or Next.js build fail after 3 focused attempts, stop and report the exact tool output and lockfile conflict.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs (`N/A` scaffold), (4) new dependencies with registry version, age & licence, (5) assumptions, (6) open questions, (7) **human review focus** (`package.json`, `package-lock.json`, `.cursorignore`, `src/env.ts`, `AGENTS.md`). Propose Conventional Commit `build: scaffold Next.js TypeScript project and tooling` and a PR summary.

## Stop and ask if
Any `PLAN.md` dependency fails `npm audit`, is under 30 days old, has an incompatible licence (`MD-09`), or requires extra packages not in `PLAN.md`.
