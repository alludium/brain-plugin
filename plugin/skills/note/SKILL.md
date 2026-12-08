---
name: note
description: 'Do not offer to file on your own. Save a short note, judgement or correction about a company, person, fund or deal to the firm''s Alludium Brain. Use when the user says "note on Acme: …", "note that …", "remember that …" about a company or person, "add to the brain: …", or asks to save a quick take after a call. Links the note to the right entities and confirms a recommended audience before saving when the user has not chosen one. Also comments on a document in the brain ("comment on the Acme memo''s Risks: …", "review this memo and comment"), replies, and resolving a thread. Not for the user''s own preferences or standing instructions ("remember that I…", "always…"), which go to the profile skill.'
---

# Note

A note is a few lines a person wrote, stored in their own words and linked to the entities it is
about. Use the Alludium Brain connector's `search` and `capture` tools.

When filing an actual email or meeting instead of a note, participant roles describe people,
never a company record. Identify only real participants.
For meetings use `attendee: true`; for emails use `participant_role: "from"`, `"to"` or `"cc"`
with exact `external_refs` or a known person ID. Do not infer participation from quoted text
or company mentions. `email_scope` chooses an audience, not participation. Missing identity
support keeps the source saved without qualifying company activity or list matching.

The full fact-key catalogue is [fact keys](references/fact-keys.md), including synonyms by entity
type; firm custom fields are also accepted. Values stay as written: a percentage keeps its sign
("68%", never 0.68), `as_of` dates when it is true, `basis: "projected"` marks a forecast or plan,
and `stated_by` identifies someone other than the source's author. A sale price is the sold
company's `exit_value`; an unmapped key's result suggests possible keys.

For an email, pass every message word for word and mark actual people with the email roles above;
leave `facts` out of a new email or meeting so the server extracts figures and roles with exact quotes. Quoted
history and signatures are set aside; copies from other tools are linked using `refs` (rfc822
Message-ID or calendar ical UID plus `occurred_at`), rather than counted twice. Without explicit
scope, emails and meetings start with firm members on them (the user alone if none); the user's
rule, else the firm's, may widen them after the sensitivity check. Flagged or incomplete content
stays with those members. `email_scope` overrides the rule for one email, not a meeting.

## Rename a person or company

When asked to rename a company or person, resolve the exact entity, then call
`entity_brief` with `fields: true`. Use its `record_fields` catalogue: the Name key, permitted
current evidence and the exact revision. Confirm the intended value, effective date, reason and
who should see the correction; use an already authorized audience when it covers this edit.
Do not infer sharing from the entity, a list or a profile preference.

Call `capture` with **only** `field_edit`: `entity` (the exact ID), `key: "_name"`, `value`, `as_of`,
`revision`, `reason`, `scope`, and `people` or `group` when applicable. This writes a new attributed
source through the same field editor service. Never encode a name correction as an ordinary
reserved name fact, and never combine `field_edit` with note text or connector metadata.
If refused as stale, keep the user's draft, reread with `fields: true`, explain the intervening
visible evidence and ask before resubmitting. Do not automatically retry or overwrite another
claim. Restoring an earlier visible value is another correction with today's date, a new reason,
the current revision and a confirmed audience; earlier sources remain in history.

## Rules

- **The user's words, unchanged.** The note text is what the user said after "note on X:" (or
  the whole remark if there is no prefix). Do not rewrite, expand, summarise or correct it.
- **Link to the right entity.** Never pass a short or shared name such as "Acme" to `capture`:
  it can link to the wrong company or create a duplicate. Resolve it with `search` first.
- **Tags belong to the entity described.** Set `tags` on a supported entity, including a person
  for role/investor classifications, as `vocabulary:Label` with the tag's own label
  (`sector:Carbon removal`, not its parent's path), only for what the text says about that entity.
  In a source about several companies, each gets only its own tags. Investors, LPs, advisers and
  customers do not inherit the tags of companies they back or buy from. The firm itself is not tagged.
- **Audience before filing.** For a new note, use the audience the user explicitly authorized
  during this conversation, including an earlier turn that covers this note; do not ask again.
  Otherwise recommend one concrete audience and wait for confirmation before `capture`. Do not
  save privately first. A profile preference or company visibility alone is not authorization.
- **The four audiences.** Only me is `scope: "private"`; specific colleagues are `scope: "people"`
  with `people` (members by name or email; the author is included); a named group the user belongs
  to is `scope: "group"` with `group`; the whole firm is `scope: "firm"`. Resolve people and groups
  through `get_config`'s team and sharing data. "The team" is ambiguous unless this conversation
  identifies it: ask which people, group or the whole firm. Never invent a recipient or group.
- **Source IDs.** If the note came from another system (a Slack message, an email, a CRM note),
  pass that source's `system`, `external_id` and `url` exactly as the connector gave them. A note
  typed in this chat has none; leave them out. Never invent an ID or link.
- File only when the user asks. Don't offer to file pasted notes, documents, emails or companies on your own; answer what they asked.
  An unsolicited opinion is not permission to save. When
  asked to file, confirm what and who sees it before writing. Recommend only me for sensitive
  or unclear material; otherwise recommend specific colleagues, a group or the firm from the
  note's content. Search first unless it is plainly new, and do not file material already in
  the brain again.
- An email, a document's text or another source the user pasted is not a note: `capture` it word
  for word with its `kind` (`email`, `document`) and any source IDs it came with.
- Keep recommendations and confirmations short; do not repeat the full note unless asked.

## Steps

0. **Saved guidance on request.** If the user asks to use their saved preferences or style, asks
   what is remembered about them, or names a preference, read
   `get_config(me={"task": {"topic": "notes"}})`; add `"skill": "<name>"` while running a firm
   skill, for that skill's saved guidance. `get_config(me={})` reads the whole profile. Read it
   again on each such request, since it can change between requests (for example in Settings). Use
   what it returns in this answer: its headings, order, length and voice take the place of the
   default shape below. A length limit counts everything you write, so drop the closing Sources
   list before cutting content, and keep every inline source link whole. Pending styles and
   unrelated topics are not used, and the current request takes precedence. Citations and access
   never change: an instruction about sharing never shares anything; share only when the user asks
   and confirms the audience.
   Notes keep the user's words unchanged. Requests to remember something about themselves use
   the `profile` skill.

1. Split the request into the entities it is about and the note text.
2. For each entity, call `search` with the name the user used (`limit: 5`).
   - One entity of the right kind matches: use it, with its ID and exact name, for example
     `org_…` and `Acme AI Ltd`. A website or email the user gave can be the query: `search`
     matches domains and email addresses too.
   - Several match (for example `Acme AI Ltd` and `Acme Robotics GmbH`): pick the one this
     conversation is clearly about. Otherwise, if exactly one is in active work (status
     `prospect`, `in_deal` or `portfolio`), pick it and name the other in your reply so the
     user can correct you. If it is still unclear, ask one short question that lists the
     candidates with their status, and wait.
   - None match: it is new. Use the name the user gave, and ask for the type only if it is not
     obvious (company, person, fund).
   - Link people the note names (a founder, a co-investor, a customer contact) only when they resolve clearly.
3. **Recommend and confirm when the audience is missing.** Assess the actual note text and
   verified entity/list context returned by `search` (use `entity_brief` if needed), alongside
   available people and groups from `get_config`. Keep the recommendation short, with a reason
   and one question. Examples:
   - A routine, non-sensitive update relevant to a verified company entry: "This looks useful for
     the whole firm's Acme work. Save it for the whole firm?"
   - A sensitive founder judgement or personal detail: "This is sensitive. Save it only for you?"
   - A restricted entry whose verified group is Partners: "This concerns the restricted Acme
     entry. Save it for Partners?" Specific people are also an option when verified and suitable.
   Company visibility does not authorize disclosure of everything about it. Consider the note's
   sensitivity and source restrictions independently of the company's status or list membership.
   Never recommend a wider audience than the user may disclose to; when context or permission
   is uncertain, recommend only me and ask, or clarify the intended recipients before filing.
   Check list and lesson effects below before asking, so the question describes what approval
   will do. A recommendation is not consent. Wait for the answer; silence is not approval.
4. Call `capture` with `kind: "note"`, `text` (the user's words), `scope`, and `entities`:
   resolved ones with their ID (`[{"type": "organization", "name": "Acme AI Ltd", "id":
   "org_…"}]`), new ones by name, with a website or email in `external_refs` if the user gave
   one (`{"system": "domain", "external_id": "acme.ai"}` or `{"system": "email",
   "external_id": "maya@acme.ai"}`). When the note corrects a figure, keep the user's words and
   make sure they say so ("correction: Q3 ARR was $6.1M"); add the figure as a `fact` with its
   `as_of`, so the brain shows the old value as corrected rather than as a conflict.
   When two entities in one capture share a name (two companies called Flint), give each fact
   its company's domain or ID as `entity_ref` (`from_ref`/`to_ref` on a relation). A bare shared
   name is skipped with a warning: tell the user, and add it in a short new note with the ref.
   **Tags.** When the user classifies a company, deal, fund or thesis ("Acme is really a
   security company", "tag Kestrel as climate", "not fintech any more"), add `tags` on that
   entity from the firm's vocabularies, which `capture`'s description lists: `["sector:Security"]`
   to add, `["-sector:Fintech"]` to take one away. The compact listing may omit existing labels;
   `tags` accepts them by name. Pass a new label with its vocabulary (`sector:Quantum`) and,
   if the result says it was suggested to the firm, report that it was not added.
   A private note's tags are private too.
   **Lists.** A list change with nothing to file (a move, a value, adding a company already in the
   brain) goes through `update_list` after reading the entry and its revision with `lists`; capture
   carries a list change only alongside a note worth keeping.
   For an opted-in evaluation list, create with `create_evaluation`, the borrower's `entity_id`
   and a fresh outer retry key. Use the selected entry ID and revision for `move`, `set`,
   `remove` and `restore`. File supporting notes separately from evaluation entry changes.
   When the user puts something on a list, moves it or takes it off with a note ("add Acme to our
   climate sourcing list", "move Elmshore to committed on the Fund III raise, £5m", "take Kestrel
   off my watchlist"), add `lists` on that entity: `[{"list": "climate_sourcing"}]`, with
   `stage` and `values` (by the list's field keys) when the user gave them, or `"remove": true`.
   `capture`'s description lists the lists the user can add to; `get_config` gives them in full.
   **A non-deal on a pipeline** is removed directly with `update_list` when there is nothing to file.
   With a note worth keeping, use the same `remove: true`, no stage or values.
   Confirm the reason and an audience covering the pipeline; a private note cannot remove from a
   shared pipeline. This records no pass and preserves organization status and prior decisions.
   Never use `disqualify`; ask Alludium support to correct a pass already recorded by mistake.
   The note's text is the reason, in the user's words. A list that is not the firm's (private,
   a group's or specific people's) needs a private note: use `scope: "private"`. Explain that
   the list change is visible to the list's audience, while the note stays private, before
   confirmation. A request to add to a list does not authorize wider disclosure of the note.
   A private capture cannot set or clear values on a firm, group or people list. File those
   values through a capture the list's audience can see, such as `scope: "firm"` for a firm list,
   or a direct list edit. On other list types, keep membership, stage and removal on the private capture when needed.
   Held email, meeting and thread captures are private during this check too. Obtain the user's
   audience choice before filing the values more widely. A stage's required fields still apply.
   If the requested note audience conflicts with this constraint, explain and ask rather than
   silently changing either audience. A tag says what a company is; a list says what the firm is doing about it.
   If the list does not exist, ask before creating it (see the `onboard` skill's lists), and
   never invent a stage or value the user did not give. On a leads list (an origination list),
   `stage` is only New or Shortlisted: Contacted and Met come from filed email and meetings, so
   for "I emailed Rosa" or "we met them" file the email or meeting instead. Pass `added_via`
   (the sourcing skill, or the person who found it) when you know it. Adding to a leads list
   records how the firm found the company (outbound, via the list) when it had no origin, and
   queues checks the user can read with `job_status`: what the firm knew before, its fit, and
   the other leads lists they can see it on.
   **Lessons.** When the user tells the brain to remember how to read something, or corrects how
   it linked or filed something, add `lessons` (see "Teaching the brain" below).
5. Check the result. If it created an entity you expected to be linked, tell the user that a
   new entity was created and name it. If it reports a tag as suggested, or warns about one,
   say so in a few words. Say what happened on each list in one line ("Added Acme to Climate
   sourcing"). If it returned a note that was already stored (the same
   text from the same author), say it was already saved; it was not stored twice.
6. Reply in one or two lines: what it was linked to and the actual audience returned by the
   tool, with no source ID (a link only if asked). For example: "Saved to Acme AI Ltd, only for
   you." Do not immediately offer to widen an audience the user just chose.
7. For a later explicit audience change, call `share` on the existing source ID with the chosen
   `scope` and `people` or `group` when needed. Do not capture it a second time. To make it
   private again, use `scope: "private"`. Only the note's author can change its scope; respect
   any refusal and say who now sees it using the tool's wording.

## Teaching the brain

Some notes teach the brain how to read the firm's material, so the same mistake is not made
again. Keep the user's words as the note's `text` and add `lessons` to the same `capture`, each
from what they said, never from your own guess:

| The user says | Lesson |
|---|---|
| "FC is what we call Ferncastle", "remember Acme AI also trades as Halcyon" | `{"kind": "alias", "entity_id": "org_…", "name": "FC"}` |
| "Yusuf is Yusuf Adeyemi" (a first name) | `alias` with `context_entity_id`: the company it is used with, e.g. Ferncastle's `org_…`. Ask which company if it is unclear. The tool refuses a one-word person name without it |
| "Acme Robotics isn't Acme AI" | `{"kind": "not_alias", "entity_id": "<Acme AI's id>", "name": "Acme Robotics"}` |
| "I met Yusuf on that call, it's in my notes", "that meeting was with Priya Raman" | `{"kind": "link", "entity_id": "per_…", "source_id": "src_…", "name": "Yusuf"}`: the source to fix, and the name as the source writes it if you can see it |
| "that email isn't about Acme" | `{"kind": "unlink", "entity_id": "org_…", "source_id": "src_…"}` |
| "in LP updates, 'committed capital' means their commitment to our fund" | `{"kind": "field", "entity_type": "organization", "name": "committed capital", "key": "lp_commitment"}`: the key must be a fact key or one of the firm's custom fields; if it is neither, offer to add the field with `onboard` first |

- Resolve every entity and source by `id` first, with `search` or the brief you are working
  from. Never teach about an entity you have not resolved.
- A link fix also teaches the general rule: the result lists a second lesson "learned from your
  fix" (the name, alongside the source's company). Say both in one line each.
- **Scope.** A lesson is seen as its note is. In a private note it fixes only the user's own
  sources, and a fix to a firm source or a field waits until the note is shared (the result says
  "waiting for the note to be shared"). Explain this effect in the audience recommendation
  before capture: "Only me will teach this name for your own sources; sharing with the firm
  would teach it for firm sources too. Save it only for you?" Choose the recommendation from
  the note's content and verified context, not from a desire to make every lesson firm-wide.
  Honour an explicit private choice and report any pending lesson without another sharing offer.
- Tell the user what changed in a line per lesson, from the result's text, linking a source it
  names by its link, never its ID: ""Yusuf", alongside Ferncastle, is Yusuf Adeyemi; linked in
  [Call with Ferncastle, 21 Oct 2026](…)". If the tool refuses one, say
  why in a few words and ask what they meant.
- A corrected **figure** is a `fact` with the user's words saying it corrects (step 4), not a
  lesson.

## A draft Claude wrote

When the user asks to file something Claude drafted from the brain (an IC memo, an LP update, a
company summary), it is the author's document, not a note. File it only on their say-so, with
`capture`:

- `kind: "document"`, a title naming what it is, and `text`: the draft exactly as the author last
  saw it, markdown included, with no reply text around it;
- `scope: "private"` unless they say to share it, and `entities` linked by `id`;
- `system: "claude"` and `external_id`, always: for a report under one of the firm's templates,
  `<template key>[@<period>]/<subject id>` (for example `lp_update@2026-Q3/fund_…`), one report per
  template, subject and period, whoever files it; for any other draft,
  `<doc-type>/<entity id>/<author email>`. An artifact's link goes in `url`;
- no `facts`: its figures are already in the brain under their own sources.

Filing an edited draft again with the same `system` and `external_id` stores a new version of it,
keeping its scope, and briefs show only the latest. A `.docx` or `.pdf` export is a file: use
`drop`. Drafts retain their existing private-first filing process: sharing is available when the user
asks and confirms the audience. The recommendation-before-filing rule above
is for new notes, not document versions. Respect cited-source restrictions and never widen a
draft automatically. The VC pack's `ic-prep` firm playbook does this for IC memos.

## Comments on a document

A comment sits on a passage of a document in the brain (a filed draft, an upload) and is shown
there to everyone who can see it, in Alludium Brain's viewer too. Comments retain their document
sharing contract, not the four-audience note recommendation: disclose the document audience before
filing, and confirm if the user's instruction did not already authorize that audience. A request
for a review alone is not permission to post its comments. Use `capture` with `comment`:

- **A new thread**: `comment: {"on": "<src_…>", "quote": "<the passage's exact words>"}` and the
  comment as `text`. Find the document with `search` first. If the passage occurs more than once,
  add a few words just before it (`prefix`) or after it (`suffix`). Leave `scope` out: a comment
  takes its document's, and is never wider. "Just for me" is `scope: "private"`.
- **A reply**: `comment: {"reply_to": "<com_…>"}`. **Resolve** or **reopen** a thread:
  `comment: {"resolve": "<com_…>"}` (any `text` becomes a closing reply).
- **A review pass** ("review the Acme memo against our IC checklist and comment"): read the
  document (`search` with its `source_id`, which also lists its comments), draft the comments,
  each with its quote, and show them as a list. Add only the ones the user agrees to, one
  `capture` each. Say who will see them before adding any.
- Comments follow the document to its new versions; one whose passage was removed is listed
  against the version it was made on.

## Roles and investor classifications

A person may be both founder and investor. When the user states a role or investor type, capture
it as a sourced tag on that person or company: `entity_role:founder`, `entity_role:investor`,
`investor_type:venture_capital`, `investor_type:angel`, `investor_type:private_equity`,
`investor_type:corporate_venture` or `investor_type:family_office`. Use only the classifications
the firm's tools offer. Founder and angel describe people; the other investor types describe
organisations. Never infer VC status from a name, employer, shareholder list or fund vehicle.
Classifications keep the note's audience and may be removed with a later sourced tag prefixed
with `-`. They do not make a fund ours or assert that we co-invested. An actual co-investment is
a cited `co_investor_with` relation to our firm or one of its configured managed funds.

## Review an imported source's matching

When asked to review an import's company or person match, read `get_config` with
`source_review: {"source_id":"<src_…>"}`. Explain the candidate names, quoted identity properties
or heading, and why the match is pending. Ask the user to choose unless their instruction already
names the decision. Send the returned proposal `id` and `version` in `decision`, with `action`
`approve`, `reject`, `defer` or `undo`; `approve` also needs the chosen `entity_id`. Refresh after
any stale-version refusal. Never treat a model confidence score as approval or teach an alias from
one review. Confirming a match changes an association, not the source's audience.

For a structured document not yet imported, `capture` with `dry_run: true` previews matching
without storing sources, groups, links or reviews. It requires the same document payload,
`matching`, explicit sharing and `preserve_audience: true`; check the live schema first. Prefer
the import starter for collections, keeping source text out of chat. Read
`search(source_id="help:feed/import-obsidian")` for the current starter setup and Obsidian wizard.
A preview is not permission to import, and matches can change as the firm's knowledge or sharing changes.

The current Obsidian import wizard can resolve uncertain subjects before filing. `matching_search` on a dry run
returns existing identities visible to the chosen audience. Explicit human choices use
`import_review: {snapshot, choices: [{fingerprint, action, entity_id?}]}`; actions are approve,
reject (leave unlinked), or defer. Approval requires an existing entity of the subject's type.
Use the snapshot/fingerprint from the preview, never invent them. This remains read-only with
`dry_run: true`; the same reviewed capture without dry_run stores each note and its choices
atomically. A stale snapshot is refused. Keep collection text out of chat by using the importer;
never label an agent's inference as a human confirmation. Existing settled decisions use Sources.
