# Pilot specification — MailDesk

Status: **Proposed for client confirmation**. Price: **₹34,000**. Buyer: SaaS Founders, Agencies. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

A founder inbox mixes client mail with newsletters, and nobody can see who owns a reply. The buyer is a founder/operations owner at one SaaS or agency. The buyer pays the studio **₹34,000**; tax treatment is unconfirmed. The client pays hosting and other provider fees directly.

### Current workflow and cost baseline

Today operators scan one shared mailbox, apply labels manually, copy saved replies, update handled state and track follow-up tasks in another list. Cost sits in repeated reading/typing, missed follow-ups and per-seat mailbox/helpdesk tools. Before M1, confirm whether the 40-message seed is representative, daily message volume, handling minutes and current tool spend; no time-saving or response-rate target is claimed.

### Jobs to be done

1. Open a seeded inbox of 40 messages for one business.
2. Apply operator-written literal sender/subject/keyword rules to set labels.
3. Insert a saved reply, edit it and mark it handled locally without sending mail.
4. Turn a selected email into a task with owner, due date and a visible work queue.
5. Track unassigned/in-progress/done work with due reminders and export tasks/handled replies with an audit trail.

### Client-showable outcome

The client can show who owns every reply: a seeded email is labeled by a literal rule, a saved reply is edited and marked handled locally, and a task moves through an owned queue with due reminders. CSV export and the audit record link the message, matched rule, saved reply and operator edit. No email is sent and no Gmail account is connected.

### Constraints and assumptions

- One business, one seeded 40-message inbox, operator and task-owner roles, one work queue and one production environment. No Gmail connection, mailbox migration, autonomous sending or multiple inboxes.
- Rules are literal sender/subject/keyword matches. Email text is data, not instructions; no model interprets or acts on it.
- The client supplies rule order/conflict behavior, label set, saved-reply variables, owner roles, reminder timing, handled-locally semantics and export columns.
- Success means F1–F5 pass, rule conflicts are deterministic, unauthorized owner changes are denied, failed saves/exports are visible and the audit/export evidence matches the work performed.

## 2. FRD-level behavior

### Roles and permissions

- **Operator:** manages labels/rules/saved replies, labels messages, composes/edits replies, marks handled locally, creates/assigns tasks, works the queue and exports.
- **Task owner:** views assigned tasks, updates status/notes and due-date completion for their own tasks; cannot change rules, saved replies or other owners' tasks unless also an operator.
- **Worker/service:** evaluates literal rules and creates due-reminder records; cannot send mail, change ownership or mark a task done without an authorized user action.
- **Anonymous/public:** no access and no public signup.

### F1 — Open seeded inbox

- **Actor:** Operator or authorized task owner.
- **Input:** seeded business inbox ID and optional label/status filter.
- **Output:** 40 seeded messages with sender, subject, body, label and handled/task state.
- **Validation:** only the approved seed fixture is loaded; message IDs are stable; body is rendered as text/safe content.
- **Empty state:** no messages or no filter matches shows a truthful empty list.
- **Error state:** seed/load failure shows a retryable error and does not create partial duplicate messages.
- **Permission failure:** anonymous and cross-business inbox access is denied; task owner sees only permitted message/task fields.

### F2 — Apply literal label rules

- **Actor:** worker evaluates; operator writes/enables rules.
- **Input:** ordered rules with field (sender/subject/keyword), literal match text and label; message fields.
- **Output:** label and matched rule ID on the message, or an explicit no-match state.
- **Validation:** match text is non-empty/length-limited; rule order is deterministic; labels must be in the approved set; matching is literal and case behavior is documented.
- **Empty state:** no rules or no match leaves the message unlabeled with a clear no-match state.
- **Error state:** conflicting rules use the approved order and record the winner; an invalid rule cannot be activated; rule evaluation failure leaves the message unlabeled and retryable.
- **Permission failure:** only operator can create/edit/reorder rules; worker cannot change them.

### F3 — Insert/edit saved reply and mark handled locally

- **Actor:** Operator.
- **Input:** saved reply ID, message ID, edited body and mark-handled action.
- **Output:** `ComposedReply` linked to the message/saved reply with the operator-edited body and `handledLocally` timestamp/actor.
- **Validation:** saved-reply variables are resolved only from approved fields; body length is bounded; no send action exists.
- **Empty state:** no saved replies shows a create action and no fake composer content.
- **Error state:** failed save preserves the edited body in the UI and shows a retryable error; it does not mark handled until persisted.
- **Permission failure:** task owner cannot edit saved replies or another owner's composed reply; anonymous/cross-business access is denied.

### F4 — Create and assign a task

- **Actor:** Operator.
- **Input:** selected email, title, owner, due date and optional notes.
- **Output:** `Task` in `unassigned` or `in_progress` according to the approved assignment rule, linked to the message.
- **Validation:** owner must be an approved business user; due date/time zone is valid; title/notes are bounded; one active task per message unless the approved rule allows more.
- **Empty state:** no selected email means no task action.
- **Error state:** invalid owner/date or failed save leaves the message unchanged and shows a retryable error.
- **Permission failure:** only operator can assign/reassign; task owner cannot assign to another user.

### F5 — Work queue, reminders and export/audit

- **Actor:** Operator/task owner updates; worker creates due reminders; operator exports.
- **Input:** queue filters, status transition, completion note, date range and CSV export action.
- **Output:** unassigned/in-progress/done queue, due reminder records, CSV of tasks/handled replies and `AuditEntry` linking message, matched rule, saved reply and operator edit.
- **Validation:** transitions follow `unassigned → in_progress → done`; reassignment and due-date changes require operator and are audited; export fields are bounded and formula-escaped.
- **Empty state:** no tasks/reminders/exports in range shows a true empty state.
- **Error state:** failed status save or export is visible and retryable; a reminder is not marked delivered if no delivery channel exists.
- **Permission failure:** task owner can update only own tasks; worker cannot close tasks; anonymous/cross-business queue/export is denied.

### State and action rules

`inbox → labeled → reply_ready → task_or_closed`

- Rule match: `inbox → labeled`; no match remains `inbox` with an explicit no-match state.
- Saved reply inserted/edited: `labeled|inbox → reply_ready`; persisted handled-locally action may close without a task.
- Task created: `reply_ready|labeled|inbox → task_or_closed` with task state `unassigned` or `in_progress`; task completion closes the work item.
- Reopening a handled/closed item requires an operator reason and preserves prior audit/export evidence.
- Rule changes do not silently rewrite historical matched-rule audit records; re-labeling is an explicit operator action.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| MD-01 | Rule order/conflict behavior, case sensitivity and no-match handling | Client owner | **Open — blocker** | Blocks F2 and M1 |
| MD-02 | Approved label set and initial literal rules | Client owner | **Open — blocker** | Blocks F2 |
| MD-03 | Saved-reply variables, body limits and handled-locally semantics | Client owner | **Open — blocker** | Blocks F3 |
| MD-04 | Owner roles, assignment/reassignment rights and task states | Client owner | **Open — blocker** | Blocks F4/F5 |
| MD-05 | Reminder timing/channel (in-app only unless separately approved), time zone and due-date rules | Client owner | **Open — blocker** | Blocks F5 |
| MD-06 | Export columns, audit fields and retention | Client owner | **Open — blocker** | Blocks F5 |
| MD-07 | Owner work queue and export/audit are included at ₹34,000 | Studio lead + Client owner | **Resolved for this pilot** | Added to PRD/SCOPE; Gmail/send/multiple inboxes remain excluded |
| MD-08 | Named acceptance signatory and representative seeded inbox/owner fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| MD-09 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved rule, label, reply, owner, reminder, export and acceptance-owner items must be closed before a development prompt is treated as build-ready.
