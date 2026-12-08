---
name: daily-task-review
description: Review the user's open tasks and follow-ups each day, report what is overdue, due soon, stale or undated, propose what to close, defer, hand on or dismiss, and apply only the changes they confirm. Use when the user asks to review their tasks or follow-ups, asks "what's on my plate" or "what's overdue", or when a daily scheduled task says it is the daily task review. Works in any assistant connected to Alludium Brain.
---

# Daily task review

A starter playbook from Alludium for every workspace, personal or shared. Each day it reads only the
user's own open tasks and follow-ups, flags what needs attention, proposes concrete actions, and
makes no change until the user confirms.

## Rules

- **Your items only.** `lists(list="tasks", view="mine")` can include a colleague's follow-up shared
  with the user. Keep only open items where `yours` is true (in text, lines without a `— <name>'s`
  marker; a shared task asked of several people shows `for <names>, you among them`). Leave other
  members' items out of the review: do not name them, their refs or their text (at most a count,
  such as "1 item shared by a colleague is not included"), and never propose a change to anyone
  else's.
- **Never close merge, access or review tasks here.** On a merge or split review task, marking it
  `done` approves the merge; on an access request, marking it `done` shares the meetings and emails
  with whoever asked. Other review tasks (identity, failed imports, configuration, skills, watch
  returns) are also settled only through their own actions. List them under their group with **"open
  it to decide"** (`lists(list="tasks", entry="T-42")` shows its own actions), and never offer
  close, dismiss or hand-on for them.
- **Confirm before changing anything.** Never call `update_list` in the same turn as your proposal.
  List the exact changes first—each item, its new status, due date, outcome or reason, and anyone
  who will be notified (by email if they get task emails)—and wait for the user's yes.
- **Partial yes.** Apply only the items the user confirmed; leave everything else untouched.
- **Unattended runs report only.** When run as a scheduled task with nobody watching, report what
  needs attention, ask no questions, and change nothing.
- **Personal workspaces.** Only offer to hand an item on when the workspace has other members. In a
  one-member personal workspace, say nothing about handing on.
- **Stay short.** If nothing is overdue, due, stale or without a due date (and the read
  succeeded and was not cut off), say so in one line (plus the count of later open items, if any) and stop.

## Classification

Use the user's local date as today. Put each open item owned by the user in **exactly one** group
(no item may appear in two groups):

- **Overdue**: open with `due_on` before today by less than 14 days.
- **Due**: open with `due_on` today or within the next two days.
- **Stale**: open and overdue by 14 or more days (or an item without a due date only if the result
  explicitly shows its `created_at` date and that is 14 or more days ago).
- **No due date**: open items without a `due_on` date (not already placed in Stale above); list them
  with a suggestion to set a due date or close.
- **Everything else**: open items due more than two days from today; do not list individually—mention
  only as a count at the end.

## Steps

1. **Read the open tasks and follow-ups.** Call `lists(list="tasks", view="mine")` once. It returns
   at most 50 items, overdue first and then by due date. If the result says more exist (`truncated`
   is true, or the text says "More follow-ups exist"), the review covers only those 50: say so at
   the top, never report "nothing due", and don't page with `offset` (it can't reach the rest). If
   the read fails, say the review could not run and stop. Keep only open items where `yours` is
   true (no `— <name>'s` marker).
2. **Load context where helpful.** For items that look overdue, stale, unclear, or possibly already
   done, load detail with `lists(list="tasks", entry="T-42")` (using its `T-…` ref or `fu_…` id)
   and, when useful, check its source (`search` with `source_id`) or its company or person
   (`entity_brief` or `search`) for recent notes or email showing whether it is already done.
3. **Group and propose.** If nothing falls in Overdue, Due, Stale or No due date, say so in one line
   and stop; if the read was cut off, say instead that none of the first 50 needs attention and the
   rest were not reviewed. Otherwise group items under **Overdue**, **Due**, **Stale**, and **No due
   date** (skip empty headings), naming each item's ref (or id), action, due date or age, and who
   asked if it is a colleague's request.
   - For merge/split reviews, access requests and other review tasks (identity, failed imports,
     configuration, skills, watch returns), write **"open it to decide"** and do not propose close,
     dismiss or hand-on.
   - For every other item, propose one concrete action:
     - **Close (`done`)**: when evidence or context shows it is already done or ready to close. For
       a task a colleague asked of the user, draft the `outcome` in the user's words for them to
       agree.
     - **Defer** (or **Set a due date** for items in No due date): suggest a `due_on` date
       (`YYYY-MM-DD`) or invite the user to pick one.
     - **Hand on** *(workspaces with other members only)*: suggest a named colleague, the action,
       and the user's `why`. Note that handing on notifies that colleague (by email if they get task
       emails), and that the user's own item will only be dismissed or closed if they ask and only
       after the new task is created.
     - **Dismiss / decline**: when no longer relevant. For a task asked of the user, draft the
       `reason` (the requester will see it).
     - **Leave**: keep open as is.
   End with a one-line count of any other open items not listed.
4. **Confirm.** Summarise the exact changes you would make—item, status or new `due_on`, drafted
   `outcome` or `reason`, and who would be notified (a colleague handed a task, or a requester
   notified when their task is completed or declined, by email if they get task emails)—and ask the
   user which changes to apply. Wait for their reply.
5. **Apply confirmed changes.** After the user confirms, call `update_list` with `list: "tasks"`,
   one operation per call, for only the confirmed items. Check each call's receipt (updated or
   refused) before making the next call:
   - Status or date change: `ops: [{"do": "task", "id": "<T-42 or fu_…>", ...}]` with `status:
     "done"` (plus `outcome` for a colleague's task), `status: "dismissed"` (plus `reason` for a
     colleague's task), or `due_on: "YYYY-MM-DD"`. When a loaded shared task shows a `cycle`, pass
     `"cycle": <n>` with the change; if the tool says it was reopened since, reload it with
     `lists(list="tasks", entry=...)`, tell the user, and ask again instead of retrying blindly.
   - Hand on: send `ops: [{"do": "ask", "to": ["<email or full name>"], "action": "…", "why": "…",
     "about": ["<entity id>"], "due_on": "YYYY-MM-DD"}]` first (omit optional fields when unused).
     Only after its receipt shows the new task (its `T-` ref), and only if the user agreed, dismiss
     or close their own item in a separate `update_list` call. If the `ask` is refused, change
     nothing else and say why.
6. **Report the receipt.** Confirm in a few short lines what changed, any items left alone, and any
   operation the tool refused (with its reason).
