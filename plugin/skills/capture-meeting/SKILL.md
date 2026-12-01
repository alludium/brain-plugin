---
name: capture-meeting
description: 'Do not offer to file on your own. File a meeting''s notes, or a Slack thread, into the firm''s Alludium Brain word for word, with the source IDs from the notes connector (Granola, Fireflies, Otter, Fathom, Zoom, Teams or Google Meet) or Slack. Use after a call when the user says "file this meeting", "capture my call with …", "save today''s meeting notes to the brain", or pastes meeting notes and asks to keep them, and when they say "file this Slack thread" or "save the #deal-flow discussion about Acme to the brain".'
---

# Capture a meeting

You copy one meeting's notes from the user's own notes connector into Alludium Brain with the
connector's `capture` tool. Alludium Brain links the meeting to the firm's entities and recognises
copies of it from other tools. Your job is a faithful copy with its source IDs; the server extracts
figures and roles from new meetings, emails and threads with exact supporting quotes.

## Rules

- **Word for word.** Pass the notes exactly as the connector returned them. Do not summarise,
  shorten, reorder, reformat, fix typos or add your own commentary. If the connector says it
  returned less than the full text, capture what you have with `connector_truncated: true`
  and tell the user it was truncated.
- **Source IDs on every capture.** Set `system` (`granola`, `fireflies`, `otter`, `fathom`,
  `zoom`, `teams`, `google_meet`), `external_id` (the meeting or note ID exactly as the
  connector gave it) and `url` (the link to the notes, if the connector gave one). Never invent
  or guess an ID or a link.
- **One capture per meeting.** Several meetings mean several captures.
- **Tags belong to the entity described.** Set `tags` on a supported entity, including a person
  for role/investor classifications, as `vocabulary:Label` with the tag's own label
  (`sector:Carbon removal`, not its parent's path), only for what the text says about that entity.
  In a source about several companies, each gets only its own tags. Investors, LPs, advisers and
  customers do not inherit the tags of companies they back or buy from. The firm itself is not tagged.
- File only when the user asks. Don't offer to file pasted notes, documents, emails or companies on your own; answer what they asked.
  Sharing or discussing notes is not permission to file them.
  When asked to file, confirm what and who sees it before writing. Recommend the audience from
  the notes and verified participants, only the user when sensitive or unclear. Search first
  unless plainly new; do not file a meeting already in the brain again.
- **Do not repeat the notes** in your messages. They are stored; repeating them costs tokens.

## Steps

1. Find the meeting in the notes connector: the one the user named, or their most recent
   meeting. If several could match, list them (title and start time only) and ask which.
2. Fetch the full notes: the generated summary. Fetch the transcript only if the user asks for
   it, and capture it separately with the same `url` and `external_id` plus `/transcript`. If the
   connector returns the user's own typed notes separately from the summary (Granola's private
   notes), they are the user's alone: capture them as a separate note (step 8), never in the
   meeting's text.
3. If the notes connector gave no attendees, look the event up in the calendar connector, if
   there is one, for names and emails. When the notes connector or the calendar names the
   calendar event, keep its iCal UID and start time: Alludium Brain uses them to know that the
   calendar event, these notes, a transcript and a CRM note are one meeting.
4. Build `text` as these header lines, copied from the connector's fields, then a blank line,
   then the notes exactly as returned:

   ```text
   Title: meeting title
   Date: start–end (time zone)
   Attendees: Name (email), Name (email), …
   ```

   Leave out a header line whose value the connector did not give.
5. Build `entities`:
   - every attendee as `{"type": "person", "name": "<Name>", "attendee": true,
     "external_refs": [{"system": "email", "external_id": "<email>"}]}`, including colleagues,
     because that is how Alludium Brain knows who at the firm met them. People the notes only
     mention are not attendees; leave them out. Use only actual recorded identifiers: email or
     another connector's person ID in `external_refs`, or an existing Brain person `id` when
     its primary identity record covers the meeting's audience. Never infer an employer from
     an older email on that person's record.
   - the company the meeting was with. `search` the external attendees' email domain (unless
     it is webmail such as gmail.com), or the company name if there is no domain, and pass the
     match as `{"type": "organization", "name": "<exact name>", "id": "<org_…>"}`. If nothing
     matches, pass the name with `{"system": "domain", "external_id": "<domain>"}`.
   Company activity requires a separately supported exact company identifier (for example the
   actual attendee's email domain). A company name or domain filed in this meeting alone is
   context, not primary identity authority. Missing or ambiguous authority leaves the meeting
   saved and inspectable without qualifying company activity or list matching.
6. Leave `facts` out of a new meeting or email: the server extracts figures and roles from the
   original. For a separately requested correction, [fact keys](../note/references/fact-keys.md)
   lists the full catalogue.
   Keep values as written, including a percentage's sign, with `as_of` when true,
   `basis: "projected"` for forecasts/plans and `stated_by` for someone else's figure.
7. Build `follow_ups` from the commitments the notes record, as **Follow-ups** below says.
8. Call `capture` with `kind: "meeting"`, `title`, `text`, `occurred_at` (the meeting's start,
   ISO with its offset), `system`, `external_id`, `url`, `entities` and `follow_ups`, and
   `refs: [{"system": "ical", "external_id": "<iCal UID>"}]` when you have the event's UID
   (with the event's start as `occurred_at`). A transcript captured separately gets the same
   `refs` and `occurred_at`. The UID identifies a meeting only together with its start: a
   recurring meeting shares one UID. Leave `scope` out: Alludium Brain files the meeting for the
   colleagues on the invite (the user alone when nobody else from the firm was there), and the
   user's own meetings setting (else the firm's rule) may share it with the whole firm once it has
   checked it for sensitive content. Pass `scope: "private"` only if the user asks to keep it to themselves, and
   `scope: "firm"` if they ask to share it with the firm.
   The user's own notes from step 2 go in a second `capture` with `kind: "note"`,
   `scope: "private"`, `title: "My notes: <meeting title>"`, the notes word for word as `text`, the
   same `occurred_at`, `entities` (the company) and `system`, `external_id` plus `/my-notes`, and
   `refs: [{"system": "<system>", "external_id": "<the meeting's external_id>"}]`, so they join the
   meeting but stay with the user.
9. Reply in one or two lines (no source ID): the meeting title, who can see it (the result's
   scope: the colleagues it names, or private to the user), the entities it was linked to,
   any facts recorded or skipped, and the follow-ups recorded (each is private to its
   owner). If the result says it was already captured,
   say it was already in the brain; if it lists a related source (`same event`, `notes of`,
   `duplicate of`), say the meeting was already in the brain from another tool and is now
   linked to it.
10. **Ask a colleague only on request.** When a follow-up you recorded gives a colleague an
    action (its `owner` is another firm member, not the user), the colleague has it as a private
    follow-up already. If the user asks to turn it into a request, the `tasks` skill's
    **Ask a colleague** section describes this (`update_list`'s `ask` on the Tasks list), with the meeting as
    `context`. Confirm before creating the request.

## Follow-ups

`follow_ups` lists the concrete commitments the text records. Alludium Brain shows each one to its
owner only, in their morning digest and on the company's page, until it is done. A list of
false to-dos gets ignored, so precision matters more than completeness: most meetings have one
to three, many emails have none, and when unsure leave it out.

Include:

- **commitment**: a firm member agreed to do a specific thing. "Priya to request the cohort
  table", "I'll send Jane the term sheet by Friday", a "Next steps" or "Actions" line that names
  a firm member. `owner`: that member's email; leave `owner` out when it is the user.
- **waiting_on**: someone outside the firm agreed to give a firm member something specific.
  "Maya will send exact figures", "Owen to circulate the final Q3 update by the end of October",
  "I'll share an update once the quarter closes". `owner`: the firm member it was promised to
  (the user when it is unclear); `counterparty`: who owes it.

Leave out:

- vague intentions and pleasantries: "stay in touch", "we should think about…", "happy to
  help", "possible intro later", "would be glad to keep you updated";
- next steps that name no one to do them ("Partner meeting once the deck is ready", "IC on 14
  October"), and conditional ones ("follow up when they convert", "look again if growth
  re-accelerates");
- what is already done ("attached", "as promised, here is"), requests nobody has agreed to yet
  ("could you send…?"), meetings already scheduled, and a company's own plans (its hiring,
  roadmap, fundraising or targets);
- anything promised between people outside the firm.

Each follow-up: `action` (a short imperative naming who it is for: "Send Maya the draft term
sheet"), `quote` (the line it comes from, copied exactly from `text`; without it nothing is
stored), `kind`, `owner`, `counterparty` (the person or company as named), `about` (the company
or deal, by the exact name you passed in `entities`) and `due_on` only when the text states a
date or deadline ("by Friday" is that Friday, worked out from the meeting's or email's date).
One follow-up per commitment, even when the notes repeat it.

If there is no notes connector and the user pasted the notes, capture the pasted text with
`kind: "meeting"` and no source IDs, and say that it has no link back to a notes system.

For a cancelled or declined future calendar booking, use `cancelled: true`, `kind: "meeting"`,
its calendar system and exact `external_id`; other capture arguments are ignored. A changed
time or title is captured again under the same ID without `cancelled`, replacing the booking.
For an email thread, pass every message word for word: the server sets quoted history and
signatures aside. Cross-tool copies are linked by their source refs, rather than counted twice.

## A Slack thread

File a chat thread the same way, word for word, with `kind: "thread"`; the rules above apply.

1. Read the whole thread with the Slack connector: the parent message and every reply, and
   the channel's name and whether it is public or private (or a direct message).
2. Build `text` as these header lines, a blank line, then one line per message in order, the
   text exactly as returned (a message's further lines follow it). Mark a bot's or app's
   messages with `(bot)` after its name; leave reactions and link previews as the connector
   gave them (Alludium Brain sets them aside, and joins and leaves too):

   ```text
   Workspace: workspace name
   Channel: #channel-name (public)
   [2026-10-14 09:12] Display Name: the message, word for word
   ```

   Write `(private)` for a private channel, `Channel: direct message` or `Channel: group DM`
   for direct messages.
3. `entities`: everyone who wrote in the thread as a person with `attendee: true` and their
   email from their Slack profile when the connector gives it, and the company the thread is
   about, resolved as in step 5. Leave `facts` out for server extraction and add `follow_ups`
   only for concrete commitments.
4. Call `capture` with `kind: "thread"`, `title` (`#channel: ` and the parent message's first
   words), `occurred_at` (the parent message's time), `system: "slack"`, `external_id` (the
   channel ID and the parent message's timestamp, `C0123ABC/1697270000.000100`) and `url` (the
   parent message's permalink). Leave `scope` out unless the user asks: a public channel's
   thread is shared with the firm once Alludium Brain has checked it for sensitive content; a private
   channel's or direct message's stays private to the user.
5. Reply as in step 9. Filing a thread again after new replies is safe: Alludium Brain stores it as a
   new version of the same thread.
