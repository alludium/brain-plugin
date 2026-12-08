---
name: log-decision
description: Do not offer to file on your own. Record a firm decision on a company or deal in Alludium Brain - move it to a stage of the firm's list, pass, lose, put on hold, or invest - with the reasons in the deciders' words, who decided, the date and the sources it rests on; and tick checklist items the user confirms are done. Use when the user says "log a pass on Acme", "we're passing on Kestrel because …", "record that we're moving Acme to IC", "Acme is in due diligence", "we lost Wren to another fund", "put Ferrolith on hold", "we decided to invest in Ferrolith" or "tick customer references for Acme"; and a decision that moves nothing, about any company, person or fund ("we're dropping Kestrel as our fund admin", "Maya joins our advisory board"). Not for an opinion or a take that is not a decision (use note).
---

# Log a decision

Record one decision, or checklist ticks, with the Alludium Brain connector's `update_list` tool,
after the user has confirmed it: a `move` with `decision` on the process list (or an `add` for a
company not on it yet), `decide` for a decision that moves nothing, `check` for checklist ticks,
and `triage` for a lead. Read the list first with `lists` (the board gives each entry's `entry_id`
and `revision`). A decision moves the company or deal to a stage of the firm's
list, dated and cited, and keeps its history. On an organization it also sets the
status the stage implies (screening: `prospect`; evaluation through closing: `in_deal`;
portfolio: `portfolio`; passed and lost: `passed`; on hold: `tracking`). A `decide` records a
decision about anything, with its reasons, deciders, date and sources, and moves nothing.

## Rules

- For an evaluation entry, use its exact ID and revision for a requested `move`, `set`,
  `remove` or `restore`. Decisions and checklist ticks on evaluations are unavailable.
- **Not a deal.** To take a partner or other non-deal off a pipeline, read its entry and revision with
  `lists`, confirm removal, then use `update_list` with `ops: [{"do": "remove", "entry": "…",
  "expected_revision": 1}]` and the exact pipeline key. This files no note. If the user also wants to
  keep a reason, use `capture` with `lists: [{"list": "pipeline", "remove": true}]`, no stage or values,
  after confirming the note and an audience covering the pipeline. Removal records no pass. Its organization
  status and existing decisions stay unchanged. If a pass was recorded by mistake, ask Alludium
  support to correct it; neither removal nor `supersedes` erases that pass or clears its status.
- **Reasons in the deciders' words.** Pass the reasons as the user gave them. Do not rewrite,
  summarise, strengthen or add reasons. If the user gave none, ask for them: the reasons are
  the point of the decision.
- **The firm's stages.** Name the stage as the firm's process does (from `get_config(full=["process"])`,
  or the brief's stage bar). Never invent a stage. The ways out are Passed, Lost
  (the firm wanted in and did not win it) and On hold.
- **Several lists.** A firm may run more than one process list: its own process (the
  default) and process lists such as a fund's (`get_config` lists them; `fund_ii` and so on).
  When the user names one ("move Acme to diligence on the Fund II list"), pass its key as `list`
  and name its stages; otherwise use the firm's own (`pipeline`). If the company is on more than one,
  ask the user which. Each list keeps its own stage, checklist and
  history; the company's status is the highest across them (a portfolio company that another
  fund passes on stays portfolio), so say the status it ends with. A list that is not the
  firm's keeps its decisions no wider: a private list's are private, and a group's or
  specific people's are seen only by them and never change the firm's status.
- **Leads.** To park, pass or return a lead (a company or person on a leads list: the brief's lists,
  or `lists` with the list), call `update_list` on that leads list with `ops: [{do: "triage", entry:
  "<ent_…>", action: "park" | "pass" | "return", reason, revisit_on}]`: only that entry changes, no
  stage moves on a process list, and the same company or person on another list keeps its standing.
  A pass needs the user's reason. Add `revisit_on` (YYYY-MM-DD) to a park when the user says when to
  look again ("park Lumenfold until March"); the date is a reminder and brings nothing back by itself.
  `return` puts a parked or passed lead back to review. A founder with no company can be parked or
  passed this way. Advance takes a company into the process list the user names (never the leads
  list itself), else the firm's own: an `add` there with `decision: {outcome: "advance", …}` and the
  stage they name, else that list's first stage by name; a person can't be advanced, so ask for their company. An
  advance is the firm's: on a company only on the user's private leads list it makes it visible to
  the firm, so say so and ask before you record it. `lists` with `list: "inbox"` lists the leads
  waiting, each with its id. A pass or hold recorded on the pipeline for a lead is kept where the
  caller can see the lead, never wider.
- **Send a lead to watch.** Use `configure` with `watch_handoff: {action: "send", entry: "<ent_…>",
  list: "<existing watch list>", reason: "<the user's words>"}`. Choose the exact origin entry from
  its list; never guess between lists. This parks that entry and retains its work. Only a newly
  founded company, funding round or new founder/CEO role opens a watch-return review task, for the
  member who sent it or the origin list's owner when that member is ineligible. After the user
  reviews that signal and chooses to return it, call `configure` with
  `watch_handoff: {action: "confirm", task: "T-42"}`. Use the task's confirmation rather than a bare
  `triage` return: it consumes the saved handoff and settles the review atomically. If the
  origin is unavailable or has changed, report that outcome; do not create or substitute an entry.
  The review stays open for Add to origination or Dismiss (see the tasks skill).
- **The right entity.** Resolve the name with `search` and pass the entity's ID (`org_…` or
  `deal_…`), never a short or shared name. A lookalike with a similar name is a different
  company.
- **Cite only real sources.** Supporting `source_ids` come from `search` results in this
  conversation, never from memory or a guess.
- File only when the user asks. Don't offer to file pasted notes, documents, emails or companies on your own; answer what they asked.
  Mentioning a decision is not permission to record it.
  When asked to file, confirm the decision and who sees it before writing. Recommend an audience
  from its content, only the user when sensitive or unclear. Search first unless plainly new;
  do not record a decision the brain already has again.
- **A person ticks a checklist item, never you.** You may suggest a tick when a source shows
  the item is done, quoting the source's exact words, but tick it only once the user says yes.
- **Confirm before writing.** A decision changes the company's stage and status for the whole firm.

## Steps

For a pending entry on a Decisions list, call `update_list` on that list with `ops: [{do: "decide",
entry: "<its exact ent_… ID>", decision: {outcome, reasons, deciders, decided_on, source_ids}}]`; it
saves the decision and moves that entry from Pending to Decided together, linking `decision_id` and
`outcome`. On any other list, `decide` records a decision about the entry's company or person that
moves no stage (leave out `outcome`). The decision must be visible to everyone
who sees the list; a narrower audience refuses the whole call. Never widen sharing to get past a refusal.
Keep the same explicit `key` and arguments when retrying a save. It reuses the recorded decision and
rebuilds the response from what you may see now: a retry reports the state now, with `replayed: true`.
Read its current stage, status, checklist and lead revisit dates; do not describe them as new changes.
A purged or hidden recording source refuses replay.
Without a key, an identical request replays only at the revision it completed. If the entry has
been reopened to Pending, omit the old explicit key or use a new one to record the new decision.
A different decision on a Decided or Withdrawn entry is refused.
Only use a lead's entry for the lead Park/Pass/Return actions described above.

A decision about something on no list (a service provider, a person joining an advisory board) is
filed with `capture` as a note in the deciders' words (see the `note` skill). For `decide` on an
entry, retry with the same exact reasons, deciders and decision date: the same recording caller
reuses an unsuperseded decision; two identical decisions recorded that day collapse into one. Keep
`decided_on` explicit when retrying on a later day. A call with `supersedes` always records a new
decision.

1. **Read the request**: the company, where it moves, the reasons, who decided and when.
   - Where it moves: "move to partner meeting", "take it to IC", "diligence" → `stage` with
     that stage's name. "Next stage" → `outcome: "advance"` with no stage (the next one in the
     process). "Pass", "decline", "not for us" → `outcome: "pass"`. "We lost it", "they went
     with another fund" → `outcome: "lose"`. "Park it", "on hold", "come back next year" →
     `outcome: "hold"`. "Invest", "we're in", "signed" → `outcome: "invest"` (the first
     portfolio stage; `win` means the same and is stored as win, shown as invest), or `stage`
     if the user named one, for example "Term sheet". If it is
     unclear, for example "send a term sheet" when the firm's process has no term sheet stage,
     ask which stage. A company back from Passed, Lost or On hold ("they're raising again,
     let's take another look", "back on") is `outcome: "advance"`: without a stage it goes to
     the stage after the last one it was at (the first stage if it never had one), and the
     history keeps the way out. Name the stage if the user said where it goes back to. A
     decision that does not move a company through the process (a choice, a policy, a decision
     about a person, fund or service provider: "we chose Carta for the cap tables", "Maya joins
     our advisory board") → `outcome: "decide"`, with no stage or checklist. If it reverses an
     earlier decision, pass that decision's ID (`dec_…`, from the brief's decisions) as
     `supersedes`. Name the
     stage whenever the company is at the last stage (a follow-on is not an advance) or the
     decision is dated before its latest move: `update_list` refuses an outcome alone there,
     so the status never contradicts the stage. A move dated before the latest one goes into the history without
     changing the current stage; say so.
   - Deciders: full names. "I" means the user. If the user says "we" or "the partners" without
     names, ask who decided. First names can be matched to the team from `get_config(full=["members"])`.
     If `read_limits` names `members`, don't match names; ask for full names.
     A firm may name who decides final outcomes (pass, win/invest, lose): the `final_decider`
     permission in `get_config`. It is advisory: the decision is saved as given, and the result
     notes any decider outside it. Pass that on; never change the deciders to avoid it.
   - Date: today unless the user gave one ("last Tuesday" → that date, as YYYY-MM-DD). A move
     made earlier and recorded now keeps the day it happened: the history is ordered by it. A
     decision not yet taken is not recorded: future dates are refused.
2. **Find the entity**: `search` with the name (`limit: 5`).
   - One organization matches: use it. Use a deal only if the user named that deal. A `decide`
     may be about any entity: a person, fund or deal as well.
   - Several match: pick the one this conversation is about, else the one in active work
     (status `prospect`, `in_deal` or `portfolio`), and name the other in the confirmation.
     If it is still unclear, ask.
   - None match: say so and stop. A decision needs a company the brain knows; offer `note`.
3. **Find supporting sources**: `search` "<entity name>" (`limit: 20`) and pick the few the
   reasons rest on: the latest meetings, a pass or IC memo, the notes that make the same points.
   Use any source the user named. Two to five is usually enough. Note which are private.
4. **Checklist.** `entity_brief` on the entity shows its stage, the stage's checklist and what
   the next stage needs. If the user said items are done, match each to the checklist's
   wording. If a source you found clearly shows an unticked item of the current or the new
   stage is done, you may suggest it in the confirmation with the source and its exact words.
5. **Confirm.** Show, and ask "Record this?". Name the company or person, never its ID, and say
   the status in plain words (in deal, not `in_deal`):

   ```text
   Decision: advance Acme AI Ltd from Partner meeting to Due diligence; status stays in deal
   (or, for a decide: "Decision about Carta, moves nothing; replaces the decision of 12 Oct")
   Reasons: <exactly as given>
   Decided by: Clara Oyelaran, Tomas Brandt, on 2026-10-30
   Sources: [Partner meeting, 21 Oct 2026](…), [Clara's note, 22 Oct 2026](…) (private)
   Seen by: the list's audience (the firm, for the firm's pipeline)
   Tick (you said done): Partner meeting held
   Suggested tick: Key risks listed, from [Partner meeting, 21 Oct 2026](…) "we listed the
   three big risks: …" - tick it?
   ```

   If a source is private, say colleagues will see the decision but not that source. A decision is
   seen by whoever sees its list: a private list's decisions are private. Wait for a clear yes, and
   apply any corrections before writing. Leave out a suggested tick the user does not say yes to.
6. Call `update_list` with `list` (the process list's key) and one operation:
   - on the list already: `{do: "move", entry: "<entry_id>", expected_revision: <revision>, stage,
     decision: {outcome, reasons, deciders, decided_on, source_ids, supersedes}}` (`stage` may be left
     out when `outcome` says where: advance, pass, lose, hold, invest);
   - not on it yet: `{do: "add", entity: "<the ID>", stage, decision: {…}}` (name the stage, even the
     first; only a pass, loss, hold or invest may leave it out);
   - a decision that moves nothing: `{do: "decide", entry, decision: {reasons, …}}`.
   A stale `expected_revision` is refused with the current one: read the list again and confirm.
   Then, for ticks the user confirmed, a second call: `{do: "check", entry, items: [{"item": "<as the
   checklist words it>", "source_id": "src_…", "quote": "<the source's exact words>"}]}`, with the
   source and quote only when a source shows it. `done: false` unticks an item. A `note` (the user's
   words, at most 500 characters, e.g. "references checked: two strong, one lukewarm") is recorded as
   its own cited note source. People can also tick items, with a note, on the company page in
   Alludium Brain or its card; the brief shows who ticked each one and their note.
7. Reply in two or three lines, with names and plain words and no IDs. Use the result's
   `detail.stage_action`:
   `moved` shows the returned `stage.from` and `stage.to`; `unchanged` says the stage was confirmed;
   `history_only` says the dated decision was saved in history and names `current_stage`, without
   claiming a move; `narrower_audience` says it was recorded for the chosen audience and left the
   shared stage unchanged. Use `current_stage` for where it stands now. Include the status,
   items ticked and any warnings in plain words. If a cited private source was the user's own,
   say it remains private; it can be shared with `share` when the user asks and confirms who sees it.
