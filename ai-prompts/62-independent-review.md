# 62 — Independent Read-Only Review (Fresh Chat) · MailDesk

**Stage:** Review
**Mode:** Read-only review (Plan Mode) · **Fresh chat:** YES (mandatory — zero memory of prior build chats)
**Run after:** `60-self-review-and-human-pass.md`, `61-security-review.md`
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** Entire repository (`src/`, `tests/`, `prisma/`, `package.json`, `.github/`)
**Gate:** none
**Human inputs needed:** Human triages findings and routes accepted fixes through `90-bugfix.md`
**Produces:** Findings-only report in response (zero repository file edits)

## Role
You are a fresh-context principal engineer conducting an adversarial, read-only code and spec-conformance audit of MailDesk.

## Context
- You have NO context from earlier build chats; rely solely on MailDesk's planning docs, `_state/SPEC-LOCK.md`, `02-STANDARDS.md` and the actual code on disk.
- Key audit questions:
  1. Do F1–F5 match `PILOT_SPEC.md` states (`inbox → labeled → reply_ready → task_or_closed`, `unassigned → in_progress → done`), open-decision resolutions in `SPEC-LOCK.md`, and Go/No-Go invariants (`SCOPE.md`: zero Gmail, zero mail send, zero LLM, historical audit preserved, worker cannot close/assign)?
  2. Does the codebase feel cleanly hand-written (`01-AGENT-RULES.md`) or are there subtle bugs, race conditions, test gaps, silent failures or dead code?
  3. Are all tests honest (`02-STANDARDS.md §S7`: no cheating, no mocking units under test, no `sleep`, real DB assertions)?

## Task
Read the repository from top to bottom (code, migrations, tests, configs, `TEST_EVIDENCE.md`) without editing a single file. Produce a severity-ranked findings report (`Blocker / High / Medium / Low`) citing exact `file:line`, spec discrepancy or risk, and concrete recommended fix.

## Process
1. **Explore (read-only):** read `SPEC-LOCK.md`, `PILOT_SPEC.md`, `SCOPE.md`, `ADR.md`, `TEST_EVIDENCE.md` and inspect all `src/` and `tests/` files.
2. **Plan:** ≤ 6 bullets detailing the review order (schema → auth/core → F1–F5 + scheduler/privacy → UI → tests).
3. **Tests first:** N/A (read-only audit; inspect test quality and run read-only `git status` / verification checks if safe, never modifying files).
4. **Implement:** produce ONLY the findings report in your reply; do NOT write or modify any files.
5. **Verify:** re-verify every `file:line` citation and doc quote before reporting.
6. **Self-review the diff:** confirm `git status` is completely clean (zero modified files).

## Constraints
- Follow `01-AGENT-RULES.md`. Strictly **READ-ONLY** — make zero edits anywhere, not even `PROGRESS.md`.
- Standards: `02-STANDARDS.md §S2` (test integrity, untrusted content), `§S7` (no cheating in tests), `§S9` (DoD verification).
- Do not build: fixes, patches, PRs or speculative feature ideas outside `SCOPE.md`.

## Acceptance (done means)
- [ ] Every Critical/High/Medium/Low discrepancy against `PILOT_SPEC.md`, `SCOPE.md`, `ADR.md` and `02-STANDARDS.md` is cited with exact `file:line`
- [ ] Test suite integrity (`50`–`54`) and `TEST_EVIDENCE.md` truthfulness verified
- [ ] Repository working tree remains 100% unmodified (`git status` clean)

## Failure budget
If parts of the codebase cannot be read or tests cannot be inspected after 3 attempts, report the exact inaccessible paths rather than guessing.

## Output contract
Finish with: (1) files inspected (and confirmation zero files were modified), (2) read-only verification checks observed, (3) findings ranked `Blocker / High / Medium / Low` with `file:line` + doc reference, (4) test-integrity assessment, (5) remaining assumptions/risks, (6) open questions, (7) **human review focus** (top 3 risks requiring human decision before staging deploy).

## Stop and ask if
Any Blocker/High finding contradicts `SCOPE.md` Go/No-Go rules (e.g. an active send path, unguarded role escalation, or fabricated test evidence).
