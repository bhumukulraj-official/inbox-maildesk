# 60 — Self-Review & Diff Cleanup · MailDesk

**Stage:** Review
**Mode:** Plan then Agent · **Fresh chat:** yes
**Run after:** `55-test-evidence-register.md`, `57-performance-smoke.md`
**Attach / @-reference:** `AGENTS.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md §S2,§S8,§S9`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `20-feature-F1.md` golden files
**Gate:** none
**Human inputs needed:** Human reads every changed file in the cleanup diff before merging
**Produces:** Minimal cleanup refactor ONLY (dead code/noise/over-engineering removal), invisible-character scan result, protected-file diff report, `ai-prompts/_state/PROGRESS.md`

## Role
You are a tough staff teammate reviewing MailDesk's full source diff for maintainability, scope purity and AI-artifact removal before human review.

## Context
- `01-AGENT-RULES.md` & `02-STANDARDS.md §S2, §S9`: shipped code must read like an experienced human engineer wrote it — idiomatic, minimal, domain-named (`EmailMessage`, `LabelRule`, `SavedReply`, `ComposedReply`, `Task`, `Reminder`, `ExportBatch`, `AuditEntry`), zero dead code, zero unused single-use interfaces/factories, zero comment narration, zero AI mentions and zero invisible Unicode characters (`U+202A–U+202E`, `U+2066–U+2069`, `U+200B–U+200D`, `U+FEFF`).
- `SCOPE.md`: verify zero accidental Gmail OAuth, SMTP send, LLM calls or multi-inbox drift anywhere in source or configs.

## Task
Inspect the full codebase (`src/`, `tests/`, `prisma/`, configs) and diff against initial scaffold:
1. Remove over-engineering (unused abstractions, single-use factories/DI wrappers, speculative config flags), dead code, commented-out blocks, banner comments, emojis, `Here is…`/`This function…` comments and any AI mentions.
2. Restore MailDesk domain vocabulary wherever generic names (`data`, `item`, `helper`, `manager`, `utils`) crept in, and unify style with the `20-feature-F1` golden example without altering observable behavior.
3. Run automated scans for: protected-file edits (`AGENTS.md`, `.github/workflows/*`, applied migrations, `.env*`), skipped/deleted tests, out-of-scope Gmail/SMTP/LLM references and invisible bidi/zero-width characters.
4. Re-run the full verification suite after cleanup.

## Process
1. **Explore (read-only):** inspect `git diff` / full `src/` tree, run bidi scan, check protected files and `package.json` against `PLAN.md`.
2. **Plan:** ≤ 6 bullets listing concrete cleanup edits and any protected-file / scope warnings found.
3. **Tests first:** N/A (behavior-preserving cleanup); confirm full existing test suite is 100% green BEFORE making any cleanup edit.
4. **Implement:** apply ONLY strictly scoped cleanup edits; never alter behavior, weaken tests or touch protected files.
5. **Verify:** run format, lint, strict typecheck, full unit/integration/security/resilience tests, `next build`, bidi scan and `npm audit`.
6. **Self-review the diff:** confirm cleanup diff is small, readable and left zero tests weaker.

## Constraints
- Follow `AGENTS.md`. Do NOT refactor working code solely for aesthetics if it risks breaking tested boundaries; focus on genuine clutter/noise/scope issues.
- Standards: `02-STANDARDS.md §S2` (protected files untouched, bidi scan green, test integrity intact), `§S8` (Conventional Commits), `§S9` (DoD check).
- Do not build: new features, schema migrations or test rewrites.
- Protected files: do NOT modify `AGENTS.md`, `.cursor/rules/*`, `.github/workflows/*`, applied migrations or existing test assertions.

## Acceptance (done means)
- [ ] Zero dead code, AI comments, banner comments, unused abstractions or generic `utils` sprawl remain
- [ ] Invisible-character scan, protected-file check and zero-Gmail/SMTP/LLM check pass cleanly
- [ ] Format, lint, typecheck, full test suite, build and `npm audit` pass after cleanup
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If any cleanup breaks a test and cannot be reverted/resolved cleanly in 3 attempts, revert that edit immediately and report the exact issue.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs (regression green across all `MD-F*`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (every file touched in cleanup, protected-file status). Propose Conventional Commit `refactor: clean up over-engineering and comment noise after self-review`.

## Stop and ask if
Self-review discovers a protected file was altered earlier, a test was disabled, or out-of-scope Gmail/SMTP/LLM code exists.
