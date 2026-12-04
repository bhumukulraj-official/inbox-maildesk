# MailDesk Build Playbook

**Product:** MailDesk turns a seeded 40-message founder inbox into an owned, exportable work queue for one SaaS or agency business (`docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`). Operators apply deterministic literal sender/subject/keyword rules, insert and edit saved replies marked handled locally, and assign tasks through an `unassigned → in_progress → done` queue with in-app due reminders, CSV export and an audit chain. No Gmail connection, live mailbox sync, LLM model or mail send exists (`docs/product/SCOPE.md`).
**Stack:** One Next.js full-stack TypeScript app with PostgreSQL (`docs/architecture/ADR.md §ADR-001, §ADR-002`); ORM, auth library and CSV export storage mode (`EXPORT_STORAGE_DIR` / `EXPORT_BUCKET`) are locked in `10`/`11`.
**Milestones (₹34,000 provisional pilot):** **M1** (MD-01..MD-06 policies & baseline fixtures approved) → **M2** (F1–F5 & failure paths demonstrated on staging) → **M3** (acceptance evidence, restore drill, audit/export reconciliation & named signatory approval).

## Ordered Run List

**Ordering rule:** Run prompts in numeric order, except **`16-cross-cutting-foundations.md` MUST run before any `20+` feature prompt** (`20`–`24`, `35`, `38`, `39`). Complete `10` first so open decisions are locked or explicitly assumed.

| # | Prompt | Mode | Fresh chat | Attach (`docs/` + `_state/` + `ai-prompts/`) | Expected artifact | Human checkpoint |
|---|---|---|---|---|---|---|
| 1 | `10-discovery-spec-lock.md` | Plan (read-only) | yes | All `docs/*`, `01`, `02` | `ai-prompts/_state/SPEC-LOCK.md` | Answer MD-01..MD-08 or sign off assumptions |
| 2 | `11-plan.md` | Plan | no | `SPEC-LOCK.md`, `ARCHITECTURE.md`, `ADR.md`, `PILOT_SPEC.md` | `ai-prompts/_state/PLAN.md` | Approve `PLAN.md` before `12` |
| 3 | `12-scaffold.md` | Agent | no | `PLAN.md`, `DEPLOYMENT.md`, `01`, `02` | Repo tooling, `.env.example`, `.cursorignore`, `README.md` | Review pinned versions & updated `01-AGENT-RULES.md` |
| 4 | `13-ci-guardrails.md` | Agent | no | `PLAN.md`, `01`, `02 §S2,§S8` | SHA-pinned CI workflow, PR template, `CODEOWNERS` | Enable GitHub branch protection & required reviewers |
| 5 | `14-data-model.md` | Agent | no | `SPEC-LOCK.md`, `ARCHITECTURE.md`, `ADR-002` | Schema, reversible migrations, 40-msg synthetic seed | Inspect schema constraints & seed fixture |
| 6 | `15-auth-permissions.md` | Agent | no | `SPEC-LOCK.md`, `PILOT_SPEC.md §2`, `ADR-003`, `02 §S1` | Auth sessions, CSRF, rate limits, role/scope tests | Verify Operator/Task-owner/Worker denial tests |
| 7 | `16-cross-cutting-foundations.md` | Agent | no | `PLAN.md`, `DEPLOYMENT.md`, `02 §S1,§S5,§S6` | Logger/redaction, error envelope, headers, health, version guard | Confirm run BEFORE `20+` and health checks green |
| 8 | `20-feature-F1.md` | Agent | yes | `SPEC-LOCK.md`, `PILOT_SPEC.md §F1`, `TESTING_STRATEGY.md` | Seeded 40-msg inbox + filters (**golden example**) | Review F1 style; this becomes Anchor for `21+` |
| 9 | `21-feature-F2.md` | Agent | no | `20` golden files, `PILOT_SPEC.md §F2`, `ADR-004` | Literal rule CRUD, deterministic match, explicit re-label | Verify rule conflict order & preserved audit |
| 10 | `22-feature-F3.md` | Agent | no | `20` golden files, `PILOT_SPEC.md §F3` | Saved replies, variable resolution, `ComposedReply`, `handledLocally` | Confirm zero send path & UI draft preserved on error |
| 11 | `23-feature-F4.md` | Agent | no | `20` golden files, `PILOT_SPEC.md §F4` | Task creation & operator assignment from email | Confirm owner-only/single-active-task rules |
| 12 | `24-feature-F5.md` | Agent | no | `20` golden files, `PILOT_SPEC.md §F5`, `DEPLOYMENT.md` | Work queue, `version` lock, CSV export, `AuditEntry` chain | Verify CSV formula escaping & audit chain |
| 13 | `35-background-work.md` | Agent | no | `ADR-004`, `PILOT_SPEC.md §F5`, `24` files | Bounded scheduled due-reminder check & worker guardrails | Confirm reminders never marked `delivered` |
| 14 | `38-ui-states-and-a11y.md` | Agent | no | `PRD.md`, `PILOT_SPEC.md`, `02 §S4` | Loading/empty/error states, keyboard nav, mobile queue UI | Keyboard smoke check on queue/composer |
| 15 | `39-privacy-consent-retention.md` | Agent | no | `SPEC-LOCK.md`, `DEPLOYMENT.md`, `02 §S3` | Data inventory, notice/consent hooks, erasure & retention job | Confirm legal counsel review items flagged |
| 16 | `50-unit-test-gap-pass.md` | Agent | yes | `TESTING_STRATEGY.md`, `02 §S7`, domain modules | Exhaustive unit tests (rules, state machines, CSV escaping) | Check no mocking of unit under test |
| 17 | `51-integration-tests.md` | Agent | no | `TESTING_STRATEGY.md`, `02 §S7`, `SPEC-LOCK.md` | Real-PostgreSQL integration suite across F1–F5 + scheduler | Confirm real DB used, all green |
| 18 | `52-e2e-acceptance.md` | Agent | no | `TESTING_STRATEGY.md`, `PILOT_SPEC.md` | Playwright E2E for `MD-F1-P`..`MD-F5-P` & critical error UX | Watch E2E pass without `sleep` waits |
| 19 | `53-negative-security-privacy-tests.md` | Agent | **yes (mandatory)** | `PILOT_SPEC.md`, `ARCHITECTURE.md`, `TESTING_STRATEGY.md`, `02 §S1` | Fresh-chat adversarial security/privacy test suite | **Human review required** on all role/XSS/CSV tests |
| 20 | `54-concurrency-idempotency-resilience.md` | Agent | no | `ADR-002..004`, `TESTING_STRATEGY.md` | Double seed, task `version` 409 race, export retry, UI draft safety | Confirm deterministic clock/IDs |
| 21 | `55-test-evidence-register.md` | Agent | no | `TESTING_STRATEGY.md`, `_state/PROGRESS.md` | `docs/engineering/TEST_EVIDENCE.md` (run output only) | Verify no unrun test claimed as pass |
| 22 | `56-accessibility-and-responsive-checks.md` | Agent | no | `02 §S4`, `PRD.md` | axe-core scan + keyboard pass + 320px/200% zoom evidence | Verify zero critical/serious axe violations |
| 23 | `57-performance-smoke.md` | Agent | no | `02 §S12`, `DEPLOYMENT.md`, `14` schema | `EXPLAIN` plans, 40-msg load smoke, mobile Web Vitals | Confirm index usage & no N+1 queries |
| 24 | `60-self-review-and-human-pass.md` | Plan/Agent | yes | `01-AGENT-RULES.md`, `SCOPE.md`, `02 §S2` | Diff cleanup, bidi scan, protected-file verify | Read every changed file in diff |
| 25 | `61-security-review.md` | Plan/Read-only | no | `ARCHITECTURE.md`, `02 §S1` | Security findings mapped to ASVS L1/L2 chapters | Triage & fix any High/Critical findings |
| 26 | `62-independent-review.md` | Read-only | **yes (mandatory)** | `PILOT_SPEC.md`, `SCOPE.md`, `01`, `02` | Independent ranked findings report (no edits) | Approve fixes via `90-bugfix.md` if needed |
| 27 | `63-supply-chain-and-license-audit.md` | Read-only/Agent | no | `package.json`, lockfile, `.github/workflows/*`, `02 §S2` | Dependency, vulnerability & client-handover licence report | Confirm client IP compatibility (MD-09) |
| 28 | `70-deployment-staging.md` | Agent + Human | no | `DEPLOYMENT.md`, `02 §S5` | Staging deployment, migrations, F1–F5 smoke, zero-Gmail proof | Human supplies staging host/DB/secrets; M2 review |
| 29 | `71-backup-restore-runbook.md` | Agent + Human | no | `DEPLOYMENT.md`, `02 §S3,§S5` | Backup/restore drill evidence + DPDP Rule 7 incident runbook | Confirm isolated restore drill succeeded before M3 |
| 30 | `72-handover-docs.md` | Agent | no | `HANDOVER.md`, `02 §S13`, final codebase | As-built architecture, data inventory, secrets rotation, `CHANGELOG.md` | Verify docs match actual code only |
| 31 | `73-release-gate-audit.md` | Read-only | yes | `SCOPE.md`, `HANDOVER.md`, `delivery.md`, `02 §S9` | M1–M3 pass/fail audit + proposed updates to `HANDOVER.md` / `delivery.md` | Named signatory signs M3 (`MD-08`); tag `1.0.0` |

Utilities (`90-bugfix.md`, `91-change-request.md`, `92-resume-context.md`, `93-dependency-update.md`) run as needed.

## Acceptance Traceability Matrix

| Case / Check ID | Owning Build Prompt(s) | Verification Prompts & Levels |
|---|---|---|
| `MD-F1-P` (load 40-msg inbox once, stable IDs, filters) | `20-feature-F1.md` | `20` (integration), `51` (integration), `52` (e2e) |
| `MD-F1-F` (no duplicate seed, bad fixture error, anon/cross-biz denied, XSS inert) | `15`, `20-feature-F1.md` | `20` (unit+integration), `53` (integration), `54` (integration) |
| `MD-F2-P` (ordered literal rule sets label + matchedRuleId, explicit no-match) | `21-feature-F2.md` | `21` (unit+integration), `50` (unit), `52` (e2e) |
| `MD-F2-F` (invalid rule blocked, conflict order deterministic, worker edit denied, eval error retryable) | `21-feature-F2.md` | `21` (unit+integration), `50` (unit), `53` (integration), `54` (integration) |
| `MD-F3-P` (insert/edit saved reply, handledLocally linked to msg/reply/actor/time) | `22-feature-F3.md` | `22` (unit+integration), `50` (unit), `52` (e2e) |
| `MD-F3-F` (failed save keeps UI edit & unset handledLocally, no send path, owner/anon/cross-biz denied) | `22-feature-F3.md` | `22` (unit+integration), `52` (e2e), `53` (integration), `54` (integration) |
| `MD-F4-P` (create/assign task with valid owner/due date linked to message) | `23-feature-F4.md` | `23` (unit+integration), `51` (integration), `52` (e2e) |
| `MD-F4-F` (bad owner/date/dup task/failed save leaves message unchanged, owner cannot assign) | `23-feature-F4.md` | `23` (unit+integration), `53` (integration), `54` (integration) |
| `MD-F5-P` (queue states, due reminders, owner updates own task, CSV/audit chain linked) | `24-feature-F5.md`, `35` | `24` (unit+integration), `35` (integration), `51` (integration), `52` (e2e) |
| `MD-F5-F` (bad transition/owner/worker-close denied, retryable error, empty range, formula escape, no `delivered` reminder) | `24-feature-F5.md`, `35` | `24` (unit+integration), `35` (unit+integration), `53` (integration), `54` (integration) |
| State machine, reopen, historical audit & `version` 409 (`TESTING_STRATEGY.md` §State) | `16`, `21`, `22`, `24` | `50` (unit), `51` (integration), `54` (integration) |
| UI states, WCAG 2.2 AA & mobile queue (`PRD.md` §Non-functional) | `38-ui-states-and-a11y.md` | `56` (axe + manual keyboard + 320px/200%) |
| Query plans, pilot scale & staging/restore (`DEPLOYMENT.md`, `TESTING_STRATEGY.md` §Security/Ops) | `14`, `70`, `71` | `55` (evidence), `57` (perf), `70` (staging), `71` (restore) |

## Open-Decision Register (`PILOT_SPEC.md §3`)

**Run `10-discovery-spec-lock.md` first.** The client/owner must answer open decisions or approve the conservative assumptions in `_state/SPEC-LOCK.md` before any gated prompt executes:

| ID | Undecided Policy | Owner | Status | Blocks |
|---|---|---|---|---|
| `MD-01` | Rule order/conflict behavior, case sensitivity, no-match handling | Client owner | Open — blocker | `21-feature-F2.md`, M1 |
| `MD-02` | Approved label set and initial literal rules | Client owner | Open — blocker | `14`, `21-feature-F2.md`, M1 |
| `MD-03` | Saved-reply variables, body limits, handled-locally & reopen semantics | Client owner | Open — blocker | `22-feature-F3.md`, M1 |
| `MD-04` | Owner roles, permitted message fields, assignment/reassignment & task states | Client owner | Open — blocker | `15`, `23-feature-F4.md`, `24-feature-F5.md`, M1 |
| `MD-05` | Reminder timing, `in_app` channel confirmation, timezone & due-date rules | Client owner | Open — blocker | `23`, `24`, `35-background-work.md`, M1 |
| `MD-06` | Export columns, audit fields, export/backup/log retention | Client owner | Open — blocker | `14`, `24`, `39-privacy-consent-retention.md`, M2 |
| `MD-07` | Owner queue & export/audit included at ₹34,000 | Studio + Client | **Resolved** | None (in scope; Gmail/send remain out) |
| `MD-08` | Named acceptance signatory & representative 40-msg inbox/owner fixtures | Client owner | Open — blocker | `14`, `20-feature-F1.md`, M2/M3 |
| `MD-09` | Tax treatment, revisions, warranty/support & IP transfer terms | Studio + Client | Open — commercial | `63` (IP/licence check), `73`, Quote/Contract |

## Human-Only Tasks

- Supply answers/approvals for `MD-01`..`MD-06`, `MD-08`, `MD-09` and the representative 40-message fixture.
- Provision client-owned hosting, HTTPS domain, PostgreSQL instance, private export storage (`EXPORT_BUCKET` / `EXPORT_STORAGE_DIR`) and staging/production secrets; rotate secrets at handover.
- Configure GitHub branch protection, required status checks and CODEOWNERS reviewer assignment (`13`).
- Perform manual keyboard/screen check (`56`), human review of `53` security tests and every stage diff, legal/DPDP counsel check (`39`), isolated backup restore sign-off (`71`), M1–M3 gate approvals and final `1.0.0` tag (`73`).

## Operating the Agent Safely & Working Rules

- Run agents inside a sandbox or dev container with **no auto-accept for destructive commands**. Never expose production credentials, real customer emails or live personal data to an agent session. Keep `.env*` and private keys excluded via `.cursorignore`.
- Review every file in each diff before committing. Record the AI tool and model name in every PR description (never in code comments).
- **Working cadence:** One stage per chat for build/test stages; commit after each green stage; use **Plan Mode** for `10`, `11`, `91` and review prompts; run **`53`** and **`62`** in **mandatory fresh chats**. If an agent drifts, revert the working tree and tighten the prompt rather than layering fix-up prompts.

## Skipped Prompts

| Prompt | Reason |
|---|---|
| `30-integration-*.md` | No outside provider or `INTEGRATION_CONTRACT*.md` exists (`DEPLOYMENT.md`: "There is no live outside provider"; no Gmail/SMTP). |
| `32-payments.md` | `PAYMENTS = NO` — ₹34,000 is the project fee in `SCOPE.md`, not an in-app payment flow. |
| `33-files-and-storage.md` | `FILE_UPLOAD = NO` and `PDF_OR_DOCX_EXPORT = NO` — only a server-side seed fixture and synchronous CSV export exist (`24-feature-F5.md` and `53` enforce private export storage & download security). |
| `34-llm-features.md` | `LLM = NO` — `PILOT_SPEC.md` and `ADR-004` forbid any model API; rules match literal strings only. |
| `36-realtime-or-live-updates.md` | `REALTIME = NO` — synchronous rule evaluation/export and bounded scheduled in-app reminders (`ADR-004`). |

## Known Doc Gaps & Standards Conflicts

1. **Rule evaluation actor vs synchronous execution:** `PILOT_SPEC.md §2` lists Worker as the rule evaluator while `ADR-004` calls evaluation synchronous. Prompts (`10`, `21`, `35`) treat rule evaluation as a synchronous server-side worker/service function triggered explicitly by operator action or seed load, without granting Worker assign/close rights.
2. **Task owner visibility into inbox/composed replies:** `PILOT_SPEC.md §F1/F3` mentions "permitted fields" and "another owner's composed reply", conflicting slightly with Operator-only `F3`. `10` gates exact visibility under `MD-04` (default: Task owners view only messages linked to their assigned tasks and cannot edit any `SavedReply`/`ComposedReply`).
3. **Reopen state ambiguity:** `PILOT_SPEC.md` requires a reason to reopen closed items while `F5` limits task transitions to `unassigned → in_progress → done`. `10` locks reopen target states under `MD-03`/`MD-04`.
4. **Proposed vs locked stack tooling:** `DEPLOYMENT.md` proposes Prisma, `npm test` and `EXPORT_STORAGE_DIR`/`EXPORT_BUCKET`, leaving exact ORM, auth library and test runners open until `10`/`11`.
5. **Security & privacy baseline stricter than docs:** `02-STANDARDS.md §S1/S3/S6` requires Argon2id hashing, login rate-limiting, session rotation, server logout invalidation, CSRF protection, opaque IDs, UTC storage, DPDP technical hooks (`39`) and 72-hour breach runbook (`71`), none of which are detailed in `ADR-003` or `DEPLOYMENT.md`. Standards win; `39` and `71` implement the technical hooks while keeping pilot scope intact.

## Items for Client's Legal / Compliance Counsel

- Applicability and **13 May 2027** commencement of India **DPDP Act 2023 & DPDP Rules 2025** if/when real customer emails replace the synthetic 40-message fixture (Rule 3 notice/consent, Rule 6 security logs & 1-year retention, Rule 7 breach notification, erasure/retention periods under `MD-06`).
- Tax treatment (GST inclusive/exclusive), warranty, revisions and IP transfer terms (`MD-09`, `SCOPE.md`).
