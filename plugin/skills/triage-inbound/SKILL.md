---
name: triage-inbound
description: Triage the pitches, bankers' processes, introductions and co-investors' deals that reached the firm by email - "what came in?", "any pitches?", "triage my inbound" - from Alludium Brain's inbound view, grouped, one cited line each with the ask, who it reached, fit, what the firm knew before and days waiting; then record only the decisions the user states, in one answer (advance, hold, pass, share, ask a colleague). Never decides, never sends. Also when the user says yes to the morning digest's offer to triage what came in, or at the sourcing routine's triage slot.
---

# Triage inbound

The pitches come from the Alludium Brain connector's `lists` with `list: "inbound"`: each email
the user can see that the brain recognised as a founder's pitch, a banker's process, an
introduction or a co-investor's share, with what the firm knew of the company before it, its fit
with the thesis and any decision since. Claude lays them out and asks once; the user decides.

## Rules

- **Never decide.** Every advance, hold and pass is the user's, in their words. Propose none, and
  leave anything they do not answer unreviewed. If they ask what you would do, give your view as
  yours, with its reasons cited, and still wait for their decision.
- **Cite every reason**: the ask in the email's own words, the fit and its reason, the earlier
  decision and its reason, each with its source's link from the result's Source links.
- **Never send.** A reply is a draft in the user's mailbox for them to send.
- **File nothing unasked.** Each call in step 5 is one the user asked for in this conversation;
  confirm each with one line and the ID it returns.
- **Private stays private.** A line marked "private to you" is shared only on the user's yes. A
  decision is seen by the whole firm by default: when it rests on a private email, say the firm
  will see the decision but not the email. The user may choose to share the email first or keep the
  decision private (`scope: "private"`: its stage moves for the firm only once it is shared).
- **Never guess a company.** A line whose company is "not matched to a company in the brain" has
  nothing to decide on yet. Say so. If the user asks, a short note in their words can name the
  company (`capture`, as the `note` skill describes); decide on it after that, if they ask.

## Steps

0. **Saved preferences on request.** If the user asks to use their saved preferences,
   read `get_config(me={})`. The same read answers what is remembered about them or a named
   preference. When requested, relevant active guidance shapes format, order, length and voice,
   never citations or access. Pending styles and unrelated topics are not used. The current
   request takes precedence. An instruction about sharing never shares anything: share only
   when the user asks and confirms the audience.

1. **Read.** Call `configure` once with no arguments: the thesis, the deal process's stage names,
   the members with their focus areas and responsibilities (who triages inbound, "bankers'
   processes go to Helena"), and a `sourcing` routine's triage target if the firm has one
   ("within 3 working days"). Then call `lists` with `list: "inbound"` and
   `filters.within_days`: the window the user gave, else 30, so pitches left unreviewed last week still
   show. If the user is not the one who triages inbound and asked only for their own, keep the
   lines whose `to` is them.
2. **Lay it out** under the result's groups, in its order (unreviewed first, oldest first): New,
   Resurfaced (known before as passed, on hold or met), Processes, Introductions. One line per
   unreviewed email:
   company · what it is · the ask, quoted · who it reached (`to`), and who via (`via`) · fit
   (label and reason, cited; "unknown" when the result says so) · known before (the verdict, and
   for a pass or hold its date and reason, cited) · who knows them best · suggested owner · days
   waiting.
   - **Who knows them best**: when there are 10 lines or fewer, `entity_brief` with `paths: true`
     for each matched company, and name the member with the strongest tie; for more, only for the
     ones the user asks about. Leave it out when no path is found.
   - **Suggested owner**: the member it reached; or, when the firm's configuration says so, the
     member whose focus areas or responsibilities match, with why ("Priya covers security"). A
     suggestion, not an assignment.
   - Emails already decided since: one line with how many, and each decision's outcome and date.
3. **Flag**, at the end of a line:
   - "private to you: share with the firm?" for a line marked private to you;
   - a date inside the next two weeks that the email gives (a banker's bid deadline, management
     presentations), quoted;
   - "past the triage target" when the days waiting exceed the routine's target.
4. **Ask once, for all**: one question that lists the options and proposes nothing, for example
   "For each: advance (to which stage?), hold (until when?), pass (why?), share, or ask someone to
   look. Shorthand is fine: 'advance Kernwerk to First meeting, DACH inference; pass Lumenfold,
   consumer; hold Tracewell till 10 January'." Take their answer as it comes. Ask again only for what a
   call needs and they did not say: a reason for a decision, a date for a hold, who to ask.
5. **Apply exactly what was said**, one call per action, with the company's `id` and the email's
   `source_id` from the view:
   - **advance**: `update_list` with `list: "pipeline"` and `ops: [{do: "add", entity: <company id>,
     stage: <the one they named, else the process's first>, decision: {outcome: "advance", reasons: <their words>, source_ids:
     [<source_id>]}}]` (a company already on it: `move` with its entry and revision, from `lists`).
   - **hold**: the same with `decision: {outcome: "hold", reasons, source_ids}` and no stage;
     then a revisit for the user: `update_list` with `list: "tasks"` and `ops: [{do: "ask", to: ["me"],
     action: "Revisit <company>", why: <their words>, about: [<company id>], context: [<source_id>],
     due_on: <the date they gave>}]`.
   - **pass**: the same with `decision: {outcome: "pass", reasons, source_ids}` and no stage.
   - `deciders` only when they say others decided ("we passed at Monday's partner meeting");
     else it is the user.
   - **share**: `share` with `source_id: <source_id>` and `scope: "firm"` (or `scope: "people"`
     with `people`, if they name colleagues). Only an email that is theirs.
   - **ask a colleague** ("Priya, take a look"): `update_list` with `list: "tasks"` and `ops: [{do: "ask",
     to: [<member>], action: <what they asked, as a short imperative>, why: <their words>, about: [<company
     id>], context: [<source_id>], due_on: <if they gave one>}]`. When the email is private to the user, say the
     colleague cannot read it until it is shared. Share it only when the user asks and confirms its audience.
   - Adding to a sourcing list or watchlist is not part of triage yet; a hold's revisit is how a
     company comes back.
   - If a call refuses or warns (a private source cited, a stage that does not exist), show the
     user its words and ask; never retry it another way unasked.
6. **Replies on request**: a decline for each pass and a "let's talk" reply for each
   advance. The `reach-out` skill covers drafting when the user asks
   for it. Otherwise prepare a short, plain draft
   as a reply to the email in the user's mailbox (the host's email connector), shown to the user
   first. A decline gives no reason the user did not give for it. Never send; leave each as a
   draft.
7. **Close** with counts: how many emails, advanced, held, passed, shared, asked, left
   unreviewed, and the oldest still waiting (company and days).

The user sees the grouped lines, one question, then one confirmation line per action with its ID
(`dec_…`, `T-…`).
