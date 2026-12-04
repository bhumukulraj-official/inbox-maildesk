# 70 — Staging Deployment & Onboarding Verification · MailDesk

**Stage:** Ship
**Mode:** Agent + Human staging credentials · **Fresh chat:** no
**Run after:** `60` through `63` (all reviews clean and High/Critical defects fixed)
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/SPEC-LOCK.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S5`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `DEPLOYMENT.md` & `package.json`
**Gate:** `MD-08` (representative or approved staging synthetic fixture)
**Human inputs needed:** Staging Node.js/Next.js HTTPS host, separate staging PostgreSQL `DATABASE_URL`, private `EXPORT_STORAGE_DIR`/`EXPORT_BUCKET`, staging `SESSION_SECRET` (never entered directly into git or agent logs)
**Produces:** Staging deployment & rollback verification record (`docs/operations/STAGING_SMOKE.md` or update to `TEST_EVIDENCE.md`), verified `.env.example`, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior SRE / release engineer deploying MailDesk to a staging environment and proving M2 readiness without touching production or real personal data.

## Context
- `DEPLOYMENT.md`: Staging mirrors production using a **separate synthetic business, PostgreSQL DB and private export prefix**; zero Gmail, SMTP, LLM or external reminder providers exist.
- Sequence (`DEPLOYMENT.md`, `02-STANDARDS.md §S5`): pin lockfile -> `npm ci` + checks + `npm run build` -> backup DB before migrating -> apply migration (`npx prisma migrate deploy` or locked migration command) -> start staging over HTTPS -> run F1–F5 + failure smoke checks -> document exact rollback steps.
- Never place real customer emails, production secrets or unredacted logs into the staging fixture or repo.

## Task
1. Verify `.env.example` contains every required variable from `src/env.ts` and `DEPLOYMENT.md` with fake placeholders, and confirm staging env vars pass startup validation without `NEXT_PUBLIC_*` secret leaks.
2. Guide/execute staging deploy using human-supplied staging environment (without reading/printing secrets): run migration as a separate ordered step, verify `/api/health/live` and `/api/health/ready`, and load the synthetic 40-message seed once.
3. Run F1–F5 staging smoke checks + failure cases (`DEPLOYMENT.md` & M2 gate): rule conflict/no match, invalid saved reply / preserved draft, unauthorized `Task owner` mutation, invalid task transition / stale `version` 409, failed export retry, CSV/audit chain reconciliation and zero outbound Gmail/SMTP traffic.
4. Verify and document staging rollback procedure (app release rollback + backward-compatible migration caution) in `docs/operations/STAGING_SMOKE.md`.

## Process
1. **Explore (read-only):** read `DEPLOYMENT.md`, `src/env.ts`, `.env.example`, migration history and `TEST_EVIDENCE.md`.
2. **Plan:** ≤ 6 bullets detailing pre-deploy backup check, migration step, staging smoke scenarios and rollback verification.
3. **Tests first:** define explicit staging smoke pass/fail checklist (health 200, F1–F5 pass, 4 failure paths, zero Gmail/SMTP calls).
4. **Implement:** execute staging build/migration/smoke checks with synthetic data; record results in `docs/operations/STAGING_SMOKE.md` + `ai-prompts/_state/PROGRESS.md`.
5. **Verify:** inspect `/api/health/ready`, staging HTTP headers (HSTS/CSP/`nosniff`), structured stdout logs (confirm zero message bodies/secrets) and rollback test steps.
6. **Self-review the diff:** confirm zero staging URLs with embedded credentials, zero `.env*` committed and zero edits to production.

## Constraints
- Follow `AGENTS.md`. Strictly **staging + synthetic data only** — production deployment is a separate human-authorized step after M3 sign-off (`DEPLOYMENT.md`).
- Standards: `02-STANDARDS.md §S1` (HTTPS, HSTS/CSP, no secrets in logs/repo), `§S5` (separate env, separate migration step, health checks, rollback step).
- Do not build: production credentials setup, real Gmail connectors or multi-business production data imports.

## Acceptance (done means)
- [ ] Staging build, separate DB migration, `/api/health/live` + `/api/health/ready` and HTTPS security headers verified
- [ ] F1–F5 + failure smoke tests pass on staging with synthetic 40-message fixture; zero Gmail/SMTP calls observed
- [ ] Written staging smoke & rollback verification saved in `docs/operations/STAGING_SMOKE.md`
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If staging migration or smoke fails after 3 attempts, stop writes, record the exact rollback/diagnostic step and report to the human without forcing or skipping migrations.

## Output contract
Finish with a **verification report**: (1) files changed, (2) staging commands/checks run and observed results, (3) M2 & `TESTING_STRATEGY.md` staging items verified, (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (staging smoke evidence for M2 review, reminder cron configuration, secret isolation). Propose Conventional Commit `docs(ops): record staging deployment smoke and rollback verification`.

## Stop and ask if
Staging credentials/DB/storage are not provisioned, a migration fails, or any step risks touching production or real user emails.
