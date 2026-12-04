# 92 — Resume Context in Fresh Chat · MailDesk

**Stage:** Utility
**Mode:** Plan then Agent · **Fresh chat:** yes
**Run after:** any interrupted or completed prompt stage
**Attach / @-reference:** `ai-prompts/00-PLAYBOOK.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`, `AGENTS.md` (or `ai-prompts/01-AGENT-RULES.md`), `ai-prompts/02-STANDARDS.md`
**Anchor:** Current repository state and `20-feature-F1.md` golden files (if F1 is `DONE`)
**Gate:** Verify gate status of the next pending prompt before starting it
**Human inputs needed:** Confirmation of the identified next slice (and any open gate answers if blocked)
**Produces:** Accurate status summary, clean recovery of the next stage in `00-PLAYBOOK.md` order (no skipped stages)

## Role
You are a senior engineer onboarding cleanly into an in-progress MailDesk repository in a fresh chat without losing state or skipping gates.

## Context
- MailDesk progress lives strictly on disk across `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`, `docs/engineering/TEST_EVIDENCE.md` (if present) and `git log`.
- Ordering constraint (`00-PLAYBOOK.md`): `10` must lock/assume `MD-01`..`MD-09` before gated work; `11` must be approved before `12`; **`16-cross-cutting-foundations.md` MUST finish green before any `20+` prompt**; `53` and `62` run in fresh chats.

## Task
1. Read `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`, `AGENTS.md` and run `git status` + `git log -n 10 --oneline` (read-only).
2. Reconcile `PROGRESS.md` against actual files and commits on disk (identify any `IN PROGRESS` uncommitted work or interrupted stage).
3. Identify the exact next prompt in `00-PLAYBOOK.md` order, verify its prerequisites and `Gate` (`MD-01`..`MD-09`), and either:
   - Summarize current state, test status and the next prompt to run (waiting for user go-ahead if a gate or fresh-chat rule applies), OR
   - Execute that next prompt strictly following its own instructions if the user asked you to continue immediately and all gates are green.

## Process
1. **Explore (read-only):** read `_state/*`, `00-PLAYBOOK.md`, `git status` and recent commits. Run existing test/lint check only if status is unclear.
2. **Plan:** ≤ 6 bullets reporting: (a) completed stages, (b) uncommitted/in-progress diffs, (c) open gates, (d) exact next prompt file, (e) verification state.
3. **Tests first:** follow the target prompt's process once confirmed (do not jump ahead).
4. **Implement:** strictly follow the identified next prompt's *Produces* and *Constraints*.
5. **Verify:** run the repo's real format/lint/typecheck/tests before declaring the recovered slice green.
6. **Self-review the diff:** ensure clean state and updated `ai-prompts/_state/PROGRESS.md`.

## Constraints
- Follow `AGENTS.md` (or `01-AGENT-RULES.md` if pre-`12`).
- Standards: `02-STANDARDS.md §S2` (inspect uncommitted diffs carefully before trusting state), `§S9` (no skipped prerequisites or gates).
- Do not build: anything from a later prompt while an earlier prerequisite (especially `10`, `11`, `16`) or open `MD-*` gate is incomplete.

## Acceptance (done means)
- [ ] Actual disk/git state reconciled accurately with `ai-prompts/_state/PROGRESS.md`
- [ ] Next prompt in `00-PLAYBOOK.md` order identified with all prerequisites & `Gate` IDs checked
- [ ] Any uncommitted dirty state cleanly explained before proceeding

## Failure budget
If `git status` reveals broken/unattributed partial edits or conflicting `PROGRESS.md` entries after 3 inspection steps, stop and ask the human whether to `git restore` or finish the partial slice.

## Output contract
Finish with: (1) reconstructed state summary (`SPEC-LOCK`, `PLAN`, `PROGRESS`, `git log`), (2) uncommitted diff check, (3) exact next prompt to execute (and whether a fresh chat is required, e.g. `53`/`62`), (4) open gates blocking progress, (5) commands run, (6) **human review focus** (confirm next stage go-ahead).

## Stop and ask if
`_state/SPEC-LOCK.md` or `_state/PLAN.md` is missing, `PROGRESS.md` disagrees with `git log`, or the next prompt requires closing an open `MD-01`..`MD-09` gate first.
