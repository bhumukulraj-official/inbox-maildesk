# 21 — Feature F2: Ordered Literal Label Rules · MailDesk

**Stage:** Build
**Mode:** Agent · **Fresh chat:** no
**Run after:** `20-feature-F1.md` (golden example exists and F1 is green)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md §2 (F2) & §"State and action rules"`, `docs/architecture/ADR.md §ADR-004`, `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S6,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden files from `20-feature-F1.md` (`src/domain/inbox.ts`, inbox API route, `/inbox` UI & F1 tests)
**Gate:** `MD-01` (rule order/conflict, case sensitivity, no-match) & `MD-02` (approved label set & initial literal rules)
**Human inputs needed:** Approved `MD-01` / `MD-02` policies if still marked as assumptions in `_state/SPEC-LOCK.md`
**Produces:** Pure literal rule engine (`src/domain/rules.ts`), rule CRUD + synchronous worker-context evaluation endpoints, rules management UI & inbox apply-rules action, unit + PG integration tests (`MD-F2-P`, `MD-F2-F`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer building MailDesk's deterministic literal rule engine and label workflow matching the F1 golden example.

## Context
- **F2 (`PILOT_SPEC.md §2`):** Operator writes/enables/reorders ordered `LabelRule` rows (`field`: `sender | subject | keyword`, non-empty length-limited literal `matchText`, `labelId` in approved `MD-02` set, unique `priority` per business).
- **Evaluation (`ADR-004`, `SPEC-LOCK.md`):** Rules evaluate literally (no regex execution, no AI/LLM, case behavior per `MD-01`) in deterministic `priority` order; conflicting matches record the winning `matchedRuleId` and transition `inbox → labeled`. Unmatched messages stay `inbox` with explicit `no-match` state.
- **Audit invariant (`SCOPE.md`, `PILOT_SPEC.md`):** Rule edits/disabling/reordering NEVER rewrite historical `matchedRuleId` or `AuditEntry` records; re-labeling already-labeled messages requires explicit operator action.
- **Permissions:** Only `Operator` can create/edit/reorder/activate rules; `Worker` evaluates rules only and cannot edit them (`MD-F2-F`); `Task owner` and anonymous cannot manage rules.

## Task
1. Build pure domain module `src/domain/rules.ts` mirroring `src/domain/inbox.ts` style: validate `LabelRule` inputs (non-empty `matchText`, length cap, valid `labelId` in `MD-02`), evaluate ordered rules literally (`sender` / `subject` / `keyword`) with deterministic conflict winner and explicit `no-match` result.
2. Build server service & endpoints (`/api/rules` CRUD + reorder, `/api/inbox/evaluate-rules` running inside `workerContext` triggered synchronously by operator or explicit re-label flag) checking `Operator` + `businessId`, preserving historical `matchedRuleId`/`AuditEntry` on rule edits, writing `AuditEntry` on rule changes/matches and leaving message unlabeled & retryable on evaluation failure (`MD-F2-F`).
3. Build accessible rules management panel/page (keyboard up/down reorder buttons — no drag-only UI) and inbox rule-evaluation trigger showing matched rule / explicit `No rule matched` badge and retryable errors.

## Process
1. **Explore (read-only):** inspect F1 golden files, `SPEC-LOCK.md` (`MD-01`, `MD-02`), `14` `LabelRule`/`AuditEntry` schema and `16` audit helper.
2. **Plan:** ≤ 6 bullets listing files, conflict-resolution rule (`MD-01`), and `MD-F2-P`/`MD-F2-F` test plan. Stop if `MD-01`/`MD-02` is unapproved.
3. **Tests first:** write unit + PG integration tests before code:
   - `MD-F2-P`: ordered `sender`/`subject`/`keyword` rules apply expected `labelId` + `matchedRuleId` (`inbox → labeled`); non-matching message stays `inbox` with explicit no-match state.
   - `MD-F2-F`: empty/invalid rule or unapproved label cannot activate; conflicting rules consistently pick lowest/first priority winner; `Worker` and `Task owner` cannot edit rules (`403`); DB/eval error leaves message unlabeled and retryable; editing rule later preserves prior `matchedRuleId` and `AuditEntry` unless explicitly re-labeled.
4. **Implement:** write `src/domain/rules.ts`, services, routes and UI mirroring F1.
5. **Verify:** run format, lint, typecheck, unit/integration tests and build.
6. **Self-review the diff:** verify zero regex/eval/LLM interpretation of email text and zero historical audit mutation.

## Constraints
- Follow `AGENTS.md` and mirror `20-feature-F1` golden style.
- Standards: `02-STANDARDS.md §S1` (Operator-only rule mutations, literal match treating email text strictly as data), `§S4` (non-drag keyboard rule reordering), `§S6` (unique priority `409`, transactional `AuditEntry`), `§S7` (unit tests for conflict/case/empty/no-match).
- Do not build: regex rule engines, AI classification, automatic Gmail webhook triggers, or silent background rewriting of prior matched-rule history.

## Acceptance (done means)
- [ ] `MD-F2-P` and `MD-F2-F` unit + real-PG integration tests pass
- [ ] Rule changes preserve historical `EmailMessage.matchedRuleId` and `AuditEntry` until explicit operator re-label
- [ ] `Worker` and `Task owner` are denied rule-edit mutations (`403`)
- [ ] Format, lint, typecheck and full test suite pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If priority reordering causes unique-constraint collisions (`(businessId, priority)`) after 3 attempts, stop and report the transaction strategy rather than dropping the unique index.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered (`MD-F2-P`, `MD-F2-F`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (literal matching, conflict winner determinism, historical audit preservation). Propose Conventional Commit `feat(rules): implement F2 ordered literal label rules`.

## Stop and ask if
`MD-01` or `MD-02` lacks approval in `_state/SPEC-LOCK.md`, or a requirement hints at regex/AI matching.
