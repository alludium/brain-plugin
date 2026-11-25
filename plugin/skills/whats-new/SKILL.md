---
name: whats-new
description: A cited digest of what changed in the firm's Alludium Brain since a given time - inbound pitches and introductions, decisions, status changes, new notes, meetings, emails and documents, shares and changed facts - across the firm or for one company. Load it before calling whats_changed. Use when the user asks "what's new?", "anything I should know this morning?", "what changed since yesterday?", "anything new on Acme this week?", "what changed in Ferrolith's numbers?" or for a morning digest. Also sets up and runs the nightly scheduled task that files each day's meetings, the email the firm keeps and chosen Slack threads into the brain.
---

# What's new

Turn the Alludium Brain connector's `whats_changed` result into a short digest, grouped by company,
with every line cited. If the connector lists `show` (cards on request), `whats_changed` returns text;
if the user wants to browse the changes as a card, call `show(changes={since, entity, limit, mine})`
with the digest's own arguments, after the digest.

`since` selects changes that reached the caller after that time (`captured_at`); date the digest
by when each happened (`at`). `entity_details` supplies organization status, first visible date
(`first_seen`) and whether someone is a firm member. `task_comments` contains new comments grouped
by task. Admin-only `public_erasures` reports dates and counts of public-data erasures, with no
person named. Shared task outcomes and documents are cited by their returned links.

For the user's nightly filing request, the firm's `file-my-day` playbook describes the run in its
**Run** section; it can be read with `skills(skill="file-my-day")`. The digest steps below cover
what changed, rather than nightly filing. If the firm has no playbook by that name, say so in the
run's summary and stop.

## Rules

- File only when the user asks. Don't offer to file pasted notes, documents, emails or companies on your own; answer what they asked.
- **Only what the tool returned.** Do not add background from `entity_brief` or your own
  knowledge unless the user asks.
- **Cite every line** with links to its sources, with their titles, from the result's "Source
  links", for example [Email from Priya Raman, 30 Oct 2026](https://…/sources/…); never a bare
  `src_…` ID.
- **Private material.** Mark changes with scope `private` as "(private to you)", and scope
  `people` as "(you and the colleagues on it)".
- **Email and meetings not shared with the firm.** A change marked "sharing available on request"
  is one of the user's own emails, meetings or attachments that Alludium Brain did not share with
  the whole firm. List these together under **Not shared with the firm**, one line each with the
  current audience and reason. Sharing is available when the user asks; confirm the items and
  audience before `share`, with `scope: "firm"` only for a confirmed firm audience. One the user
  wants left as it is, held by the sensitivity check, is kept with
  `share(source_id="src_…", scope="private", keep_held=true)`, which dismisses the review notice.
- Do not paste the tool's change list back as it is; group and shorten it.

## Steps

0. **Saved guidance on request.** If the user asks to use their saved preferences or style, asks
   what is remembered about them, or names a preference, read
   `get_config(me={"task": {"topic": "digest"}})`; add `"skill": "<name>"` while running a firm
   skill, for that skill's saved guidance. `get_config(me={})` reads the whole profile. Read it
   again on each such request, since it can change between requests (for example in Settings). Use
   what it returns in this answer: its headings, order, length and voice take the place of the
   default shape below. A length limit counts everything you write, so drop the closing Sources
   list before cutting content, and keep every inline source link whole. Pending styles and
   unrelated topics are not used, and the current request takes precedence. Citations and access
   never change: an instruction about sharing never shares anything; share only when the user asks
   and confirms the audience.

1. **The window.** Turn what the user said into an ISO timestamp for `since`, in their time
   zone if you know it, otherwise UTC (say which):
   - "since yesterday" → yesterday 00:00; "this week" → Monday 00:00; "since Tuesday" →
     Tuesday 00:00; a date or time as given.
   - "since last time" or "since I last checked" → the time of your previous digest in this
     conversation. If there is none, use the default and say so.
   - Nothing said → leave `since` out (the last 24 hours). On a Monday, use Friday 00:00.
2. **One company or the firm.** If the user named a company, `search` it (`limit: 5`), keep
   lookalikes apart as the `brief` skill does, and pass its ID as `entity`.
3. Call `whats_changed` with `since`, `entity`, and `limit: 200`. For a morning digest across the
   firm, add `mine: true`: `upcoming` then lists the user's own next meetings (soonest first);
   open the digest with them, one line each, before the changes. `reports_due` lists the reports
   the user's routines owe soon or late; put them right after the meetings.
4. **Group.** Every change lists the entities it is about. Group by the company, fund or deal
   each one is about. The firm's own members and the firm's own organization are not groups; a
   change about only people goes under the company they work for if the change says so, else
   under **People**.
5. **Shorten within each group**:
   - A status line that says `confirmed as` repeats the current status; leave it out. Keep
     `recorded as` and `changed from … to …`.
   - A decision and the status change it caused are one line.
   - Several sources of the same kind by the same author become one line with a count and
     a link to each, for example "3 emails from Priya Raman on Q3 numbers ([1](…), [2](…),
     [3](…))".
   - Fact changes: label, old → new value, as-of date. A change with `conflict: true` means two
     sources disagree about the same date and both are kept: give both values with their
     sources, never pick one.
   - Each change's `at` is when it happened (the meeting, the email, the as-of date) and
     `captured_at` is when the brain got it. Date lines by `at`; when the two are far apart, say
     so ("a 2024 memo, filed today").
6. **Write the digest**:
   - First line: the window ("Since Thu 29 Oct 09:00 UK time") and, for the firm, how many
     companies and decisions ("4 companies, 1 decision").
   - **What came in** first, before everything else: the changes of kind `inbound` (a pitch, a
     banker's process, an introduction or a co-investor's share classified in the window) and
     `resurfaced` (one from a company the user could already see as passed, on hold or met). One
     line each, resurfaced first: the company, the kind, the ask in the email's words, who it
     reached (`inbound.to`) and, for resurfaced, what was known before with its date and reason
     ("passed 15 Sep: consumer app"), cited. The email's own "added email" line is the same
     source: fold it into this line. Triage is available on request through the firm's
     `triage-inbound` playbook, readable with `skills(skill="triage-inbound")` when the user
     asks for it. If the firm has none, `lists` with `list: "inbound"` gives each one's fit
     and whether anyone has decided on it since.
   - **From your watch lists** next, when the result has `watch`: each move in `watch.inbox` (tier
     A or B, so in the Inbox) on one line with the person, the move, why they are watched
     (`group_label`) and the tier, cited; then `below_tier` as one count line ("6 people you
     watch changed jobs"); then `unwatched_met` as one line offering to add them to a watch list
     with `set-up-search`.
   - **Your Origination inbox** next, for a morning digest across the firm: call
     `lists(list="inbox", limit=10)` (To review). If it lists leads, give the top ones on one line
     each, as the result words them: the name, score and tier, why, and who found it; then the
     tab counts in one line ("3 drafts ready, 1 resurfaced"), and offer once to go through them.
     On a yes, take each lead in turn: `entity_brief` on its id for the score's reasons, sources
     and any outreach draft, then record only what the user decides with `update_list` (a `triage` park, with `revisit_on`
     when they say when; pass with their reason; advance adds it to the process list with a decision),
     following the `log-decision` skill. Leave the section out when the Inbox is
     empty.
   - **Decisions and status changes** next, across all companies, one line each.
   - Then one short section per company, most recent change first, at most five lines each.
     Name a company's status when the change list gives it.
   - **People** last, only if anything is left. Firm configuration changes (the
     `external_record` sources about the team) go under **Firm setup**, one line.
   - If nothing changed: "Nothing new that you can see since …". If the result says more
     changes exist, say the digest is partial and offer one company at a time or a shorter window.
   - **Asked of you**, from `tasks_new`: tasks colleagues asked of the user in the window, one line
     each with who asked, the action, the due date and the ref ("Clara asked: call Acme AI's
     references, due Thu 5 Nov [T-42]"). Offer to work on one ("work on Alludium Brain task T-42").
   - **Your requests**, from `requests_changed`: the user's requests that were done, declined or
     cancelled, one line each with who, the outcome text in their words (or the reason for a
     decline) and the ref; cite each shared note or document in `outcomes` by its link. Leave out
     either section when it is empty.
   - **Reports due**, from `reports_due` (with `mine`), after the meetings: one line each, as the
     result gives it: the report and its period, the due date and whether it is late, how many
     companies have reported, the sections asked of colleagues and how many are back, and last
     period's report as a link ("Q3 LP update due Sat 14 Nov: 2 of 12 companies have reported; 3
     sections asked, 1 back; last quarter's"). The routine names its playbook (`get_config` lists
     routines with their `skills`), readable with `skills(skill=…)` when the user asks for that report.
   - **Your follow-ups** last, from `follow_ups` in the result (the user's own, open): overdue
     ones first with how late they are, then those due soonest, at most eight lines, each with a
     link to its source (keep the `fu_…` ID for a task change; the user needs no ID). Say "(waiting on …)" for `waiting_on`. Leave the
     section out when there are none. Add one line for any in `follow_ups_changed` (ones the user
     closed, reopened, rescheduled or shared since then, in Claude or the viewer). When the user
     says one is done or no longer needed, call `update_list` with `list: "tasks"` and
     `ops: [{"do": "task", "id": "fu_…", "status": "done"}]` (or `"dismissed"`).
   - If the result has `to_label`, end with **Documents to label**: the user's own documents
     whose type the brain could not tell, one line each, and ask what each is. Record an answer
     with `request_upload`, passing only the entry's `source_id` and the `doc_type`; nothing is
     uploaded or created.
   - If the result has `proposals_pending`, add one line: configuration proposed from the
     firm's documents is waiting, and the `onboard` skill reviews it.
   - If the result has `learned`, add **What the brain learned**: one line per item, from its
     `statement`, who taught it (`by`) or that it was learned from a fix, and its id. If
     `lessons_proposed` is more than 0, add one line that the brain has proposals waiting and the
     `onboard` skill reviews them. Never accept a proposal from the digest.
   - If the result has `usage_warnings` (firm admins only), add one line per item under
     **Plan and usage**, as the server words it, and say Settings → Plan and usage has the detail.
     Units only: never turn it into dollars.
   - If the result has `insights`, add **What the firm's decisions suggest**: each new or changed
     insight in one line, from its statement, and whether it waits for review (`candidate`). The
     `onboard` skill reviews them; never mark one from the digest.
7. **Nightly filing is available on request.** Set it up only when the user asks (below).

## Set up the nightly task

For advice about ongoing ingestion, first read `search(source_id="help:feed/import-existing-data")`.
Prefer enabled direct Brain connections; the assistant task covers remaining sources and depends
on this host's scheduling capabilities. Explain that distinction when the user asks about a schedule.

When the user asks for the nightly task, the firm's `file-my-day` playbook is available with
`skills(skill="file-my-day")`. Its **Set up** section describes connector checks, confirming
who should see the user's email and meetings, and creating the daily scheduled task. The user's
scheduled prompt names that playbook and its **Run** section in their voice. If the firm has no
skill by that name, tell the user and ask which
of the firm's skills listed in `skills`' description to use instead.
