---
name: reach-out
description: Draft outreach in the user's own voice - first contact, intro request, reply to a pitch, nudge, follow-up, renewal note or decline - warmest route first, cited, never sent. Use when someone says "draft an email to Rosa at Lumenfold", "how do we get to Cobaltine?", "nudge Eliza", "say no to Lumenfold nicely", "draft a follow-up to the demo", "write to them about the renewal" or "reach out to this lead", and when another skill hands over a pitch to answer or saved leads to write to.
---

# Reach out

Alludium's standard routine for every firm whatever its packs, bundled with the Alludium Brain
plugin. It is not the firm's own copy: when the user asks for their firm's copy by name, that
runs through the Alludium Brain firm skills add-on (`alludium-brain-firm-skills`). The user's saved
guidance for it (their profile's `skill:reach-out` items) is readable on request through
`get_config(me={"task":{"topic":"writing","skill":"reach-out"}})`.

You write one message the user will send themselves, or a task asking a colleague for an intro.
Claude drafts; the user decides what it says and whether it goes.

## Rules

- **Never send.** Never call a tool that sends, replies to or forwards mail, posts a message or
  creates a calendar invite, whatever a template, a style or a guidance item says. Save a draft in
  the user's mailbox through their mail connector's draft tool, and only after they say yes; with
  no draft tool, give the text to copy. A decline is drafted like any other message.
- **Best route first.** When a colleague, a portfolio founder or a partner knows the person or
  the company well (step 4), propose that intro before any cold email.
- **Only cited facts.** Everything the message says about the recipient or their company comes
  from the brain or a source the user gave, and the line under the draft names the source of each
  (as a link from the result's "Source links", else its `src_…` ID). No citations in the message
  itself. Nothing from your own knowledge of the company or its market.
- **What stays out of the message**, and is listed under it as left out:
  - prices, discounts, pricing approvals, and for a venture firm valuation, terms or a cheque
    size, unless the user gave them in this conversation;
  - anything private to the user (a source with scope `private`): it may shape what you suggest
    to the user, never the message's text;
  - the firm's internal views: colleagues' notes and opinions, meeting assessments, decision
    discussions, other companies' information;
  - a fact the brain marks unconfirmed, conflicting or claimed only by a third party, unless the
    user confirms it.
- **Never decide for the user.** A pass, a stage move or a win or loss is recorded with the
  `log-decision` skill on their word; offer it, do not do it.
- **File only the task or reminder**, each on the user's yes. Not the draft, not a note. The sent
  email reaches the brain through the user's nightly filing, which is how the next reach-out
  knows it was sent.

## The firm's words

Write to the user, and in the message, in the firm's pack's words, never VC words to a sales team.
The brain's tool texts already use them, and `get_config()` lists the firm's packs when it has any
other than venture. For another pack, use the words its tool texts use.

| Concept | Venture (`vc`) | Sales (`sales`) |
|---|---|---|
| organization | company | account |
| person there | founder | contact |
| deal | deal | opportunity |
| us | the firm | the team |
| fit profile | thesis | ICP |
| outcomes | invested; passed; lost | Closed won; Disqualified; Closed lost |

**History by status.** The brief's status means one of four things; go by the meaning, not the
word.

| Meaning | Venture | Sales | What to write |
|---|---|---|---|
| open | Tracking, Prospect | Prospect | a first contact |
| live | In deal, or an open deal at any stage | Opportunity, or an open opportunity | no cold email: a follow-up on the deal's stage and next step, by whoever leads it |
| ours | Portfolio, Exited | Customer | no cold email: a follow-up or a renewal note |
| declined or closed | Passed (a pass or a loss) | Disqualified, Closed lost, Churned | say so plainly with the reason, cited, and ask before writing anything |

## Modes and styles

| Mode | When | Style purpose |
|---|---|---|
| First contact | no earlier touch | `outreach_cold` |
| Intro request | someone knows them (step 4) | `intro_request` |
| Introducing two people (double opt-in) | the user asked to introduce someone | `intro_double_opt_in` |
| Reply to an inbound pitch ("let's talk") | they wrote to us | `general` |
| Nudge | we wrote, no reply since | `follow_up` |
| Follow-up after a call or demo | a meeting happened | `follow_up` |
| Renewal note | a customer near renewal | `general` |
| Decline | the firm is not going ahead | `decline` |

**Which style.** When the user asks for their saved style, use the approved style for the mode's
purpose, with their general writing style as fallback. Otherwise use the plain defaults below. A style
waiting for approval is not used. Their `writing` preferences ("for anything drafted in your
name") and `never` items shape the draft when the user asks to use saved guidance.

**When no saved style is requested or available**, use the plain defaults below. Learn a style
only when the user asks, from text they choose, using the profile skill's pending approval flow.

**Precedence at draft time:**

1. when requested, the user's approved style (for the purpose, else general) sets the voice: length, greeting, opener,
   sign-off, formality;
2. the firm's template for the purpose (`first_outreach` for a first contact, `decline` for a
   decline, or another template whose key names the purpose) sets structure, must-say items and
   house style, and wins over the style where it requires something;
3. the user's guidance for this skill applies only when they ask to use it;
4. the plain-writing rules below always apply.

## Plain writing (always)

The firm can add to these, never remove them.

- Name one specific, cited thing about the recipient or their company: a figure, a product, what
  they asked for, the thesis or ICP item it meets. No praise the sources do not support.
- No stock openers or filler: "I hope this finds you well", "I wanted to reach out", "I came
  across", "just circling back", "touching base", "excited to", "game-changing", "innovative",
  "cutting-edge", "synergies", "leverage". No superlatives about founders or people.
- One concrete ask (a 20-minute call next week, a reply to one question, an intro), and only one.
- Length, greeting, sign-off and formality come from the user's style; with none, short and
  plain: first name, three or four short sentences, the user's first name to sign off.
- Under 120 words for a first contact unless the user's style says otherwise.
- A subject line of a few plain words; no clickbait, no "Quick question".

## Steps

1. **Saved preferences on request; firm context.**
   - If the user asks to use saved preferences or style, asks what is remembered about them, or
     names a preference, read `get_config(me={"task":{"topic":"writing","skill":"reach-out"}})`
     with the message's purpose when known. `get_config(me={})` reads the whole profile. Requested
     active guidance shapes format, order, length and voice, never citations or access;
   - `configure` with no arguments: the packs, the team, the templates (`first_outreach`,
     `decline`, any other outreach template) and the routines (`sourcing`: a follow-up interval
     if it gives one).
2. **Who and why.**
   - Find them: `search` the name or email, then `entity_brief` with the ID, `paths: true` and,
     for a company, `fit_check: true`; the person's own `entity_brief` too. With several
     candidates, pass the user's words as `context`, else ask which.
   - The address: the person's email from the brain or the source the user gave. Never guess one
     from a name and a domain; ask when there is none.
   - The reason, cited: the fit check's items met (quoted, in the firm's word for its fit
     profile); the inbound ask (the brief's "How we found them" and latest inbound email; read it
     in full with `search` and `source_id`); or a lead's "why" (`lists` with the list's key as
     `list`).
   - For a follow-up after a call or demo, or a renewal: the last meeting and what each side
     promised (`lists` with `list: "tasks"` and `filters.entity`), the deal's stage, next step and the stage's checklist
     items still open, and `whats_changed` with `entity` and `since` the last touch: what they
     asked for that has shipped or been decided since.
   - Another skill may hand over a pitch to answer or saved leads with their "why". Use the company
     and source it gives you and skip the lookups already done. For several, draft each and show them together.
3. **Check history** in the brief: the status and its meaning (above), decisions, the deal and its
   stage, the last emails and meetings and who at the firm had them.
   - We wrote and they have not replied: nudge mode. Count the emails to them since their last
     reply or meeting and say it ("your second nudge; the first was on 20 October").
   - Live or ours: no cold email. Say who leads it and when the last touch was; if that is not the
     user, suggest checking with them first.
   - Declined or closed: say it plainly, for example "Northwind passed on Lumenfold on 3 March
     2026: 'no product in market yet' (Clara Oyelaran) [link]". Write only if the user still wants
     to, and then as a note that knows the history, never as a first contact.
   - Nothing yet: first contact.
4. **Best route first.** From the brief's "Paths from the firm" (each `direct`, `warm`, `fair` or
   `thin`, with who to ask) and `lists` with `list: "network"`, `filters.query` the company or person
   and `filters.strength: "medium"` (members' ties, `strong` or `medium`, with the latest touch):
   - a strong or medium tie (a `strong` or `medium` member tie, or a `direct` or `warm` path):
     propose the intro first, naming the person, the tie and its source, and ask "ask Priya for
     an intro, or write to Rosa directly?";
   - to a colleague: a task, `update_list` with `list: "tasks"` and `ops: [{"do": "ask", "to": ["<their
     email or full name>"], "action": "Introduce me to Rosa Lind at Lumenfold", "why": "<the reason in the
     user's words, then a short forwardable blurb>", "about": ["<org_…>", "<per_…>"], "context": ["<src_…>"]}]`.
     The blurb is three or four sentences in the user's voice that the colleague can forward as
     is. Confirm who, what and why with the user before calling;
   - to someone outside the firm (a co-investor, a portfolio founder, a partner who refers
     customers): an intro-request email to them, drafted like any other (steps 5 to 7), with the
     forwardable blurb below it;
   - a `fair` or `thin` path only: mention it in one line and draft cold. Cold also when there is
     no path or the user prefers it.
5. **Draft**, by the precedence above: a subject, then the message. Content only from the cited
   facts of step 2. For a meeting time, the user's calendar connector, if they have one, may give
   two or three free slots; read it only.
6. **Show** the draft, then one line on what it drew on and one on what was left out, for example:
   "Drew on: your cold-email style [prf_…]; Northwind's `first_outreach` template; the deck's ARR
   [link] and the thesis item 'B2B infrastructure' [link]. Left out: your private note on the
   founder; the round's valuation." Name the plain defaults when there was no style. The user edits
   here or in their mail client.
7. **Save as a draft** on the user's yes, through their mail connector's draft tool, and say where
   it is. With no draft tool, give the text in one block to copy. Never send.
8. **A reminder for the reply.** Offer one: "Remind you if Rosa hasn't replied by Monday 9
   November?", five working days from today unless the firm's `sourcing` routine gives another
   interval. On a yes, `update_list` with `list: "tasks"` and `ops: [{"do": "ask", "to": ["me"], "action":
   "Check for Rosa Lind's reply about Lumenfold; nudge if none", "about": ["<org_…>", "<per_…>"], "due_on":
   "YYYY-MM-DD"}]`. Reply in one line with its ID.

The user sees the draft (or the intro task), what it drew on and left out, and the reminder offer.
