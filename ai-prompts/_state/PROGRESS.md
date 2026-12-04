# MailDesk — Prompt & Acceptance Progress

> Build agents update this file at the end of each completed prompt (`NOT STARTED` → `IN PROGRESS` → `DONE`, and `NOT RUN` → `PASS` / `FAIL` with commit/evidence link). Never mark a case `PASS` without recorded verification output.

## Prompt Status

| Prompt | Stage | Status | Commit / PR | Notes |
|---|---|---|---|---|
| `10-discovery-spec-lock.md` | Start | NOT STARTED | — | |
| `11-plan.md` | Start | NOT STARTED | — | |
| `12-scaffold.md` | Start | NOT STARTED | — | |
| `13-ci-guardrails.md` | Start | NOT STARTED | — | |
| `14-data-model.md` | Start | NOT STARTED | — | |
| `15-auth-permissions.md` | Start | NOT STARTED | — | |
| `16-cross-cutting-foundations.md` | Start (before 20+) | NOT STARTED | — | |
| `20-feature-F1.md` | Build (Golden Example) | NOT STARTED | — | |
| `21-feature-F2.md` | Build | NOT STARTED | — | |
| `22-feature-F3.md` | Build | NOT STARTED | — | |
| `23-feature-F4.md` | Build | NOT STARTED | — | |
| `24-feature-F5.md` | Build | NOT STARTED | — | |
| `35-background-work.md` | Build | NOT STARTED | — | |
| `38-ui-states-and-a11y.md` | Build | NOT STARTED | — | |
| `39-privacy-consent-retention.md` | Build | NOT STARTED | — | |
| `50-unit-test-gap-pass.md` | Test | NOT STARTED | — | |
| `51-integration-tests.md` | Test | NOT STARTED | — | |
| `52-e2e-acceptance.md` | Test | NOT STARTED | — | |
| `53-negative-security-privacy-tests.md` | Test (Fresh Chat) | NOT STARTED | — | |
| `54-concurrency-idempotency-resilience.md` | Test | NOT STARTED | — | |
| `55-test-evidence-register.md` | Test | NOT STARTED | — | |
| `56-accessibility-and-responsive-checks.md` | Test | NOT STARTED | — | |
| `57-performance-smoke.md` | Test | NOT STARTED | — | |
| `60-self-review-and-human-pass.md` | Review | NOT STARTED | — | |
| `61-security-review.md` | Review | NOT STARTED | — | |
| `62-independent-review.md` | Review (Fresh Chat) | NOT STARTED | — | |
| `63-supply-chain-and-license-audit.md` | Review | NOT STARTED | — | |
| `70-deployment-staging.md` | Ship | NOT STARTED | — | |
| `71-backup-restore-runbook.md` | Ship | NOT STARTED | — | |
| `72-handover-docs.md` | Ship | NOT STARTED | — | |
| `73-release-gate-audit.md` | Ship | NOT STARTED | — | |

## Acceptance Cases (`docs/engineering/TESTING_STRATEGY.md`)

| Case / Check ID | Owning Prompt(s) | Target Level(s) | Status | Evidence Ref |
|---|---|---|---|---|
| `MD-F1-P` | `20`, `51`, `52` | Integration, E2E | NOT RUN | — |
| `MD-F1-F` | `15`, `20`, `53`, `54` | Unit, Integration | NOT RUN | — |
| `MD-F2-P` | `21`, `50`, `52` | Unit, Integration, E2E | NOT RUN | — |
| `MD-F2-F` | `21`, `50`, `53`, `54` | Unit, Integration | NOT RUN | — |
| `MD-F3-P` | `22`, `50`, `52` | Unit, Integration, E2E | NOT RUN | — |
| `MD-F3-F` | `22`, `52`, `53`, `54` | Unit, Integration, E2E | NOT RUN | — |
| `MD-F4-P` | `23`, `51`, `52` | Unit, Integration, E2E | NOT RUN | — |
| `MD-F4-F` | `23`, `53`, `54` | Unit, Integration | NOT RUN | — |
| `MD-F5-P` | `24`, `35`, `51`, `52` | Unit, Integration, E2E | NOT RUN | — |
| `MD-F5-F` | `24`, `35`, `53`, `54` | Unit, Integration | NOT RUN | — |
| State machine, reopen, historical audit & `version` 409 | `16`, `21`, `22`, `24`, `50`, `51`, `54` | Unit, Integration | NOT RUN | — |
| WCAG 2.2 AA & 320px/200% mobile queue | `38`, `56` | Automated (axe) + Manual | NOT RUN | — |
| Staging smoke, zero Gmail/SMTP, backup/restore & perf | `55`, `57`, `70`, `71` | Smoke, EXPLAIN, Ops drill | NOT RUN | — |

## Decisions and Deviations

*(Recorded during execution with owner approval and ADR links if deviating from `docs/architecture/ADR.md`.)*
