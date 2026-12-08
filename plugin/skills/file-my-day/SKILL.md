---
name: file-my-day
description: Set up and run the nightly filing task that copies a member's meetings (past notes and the next two weeks of their calendar), the email the firm keeps and chosen Slack threads from their own connectors into Alludium Brain, word for word with source IDs. Use when the user asks to set up nightly filing, to feed the brain automatically or to "file my day", and when a scheduled task says it is the nightly filing run. Works in any assistant connected to Alludium Brain (Claude, Codex, ChatGPT and others).
---

# File my day

Three parts. **Which records to keep** is the firm's own filing judgement: what this skill's nightly
run files, and what Alludium Brain follows when it files a member's connected Google or Microsoft
mail and calendar on the server every 15 minutes, so a firm's edits here apply to both. **Set up**,
run once with the user, creates a daily scheduled task in their assistant; **Run** is what that task
does each night, with nobody watching. Alludium Brain extracts figures, roles and people on the server
and recognises copies of the same email or meeting from other tools, so the job here is a faithful
copy with source IDs.

## Which records to keep

### Meetings and calendar events

- Only the user's own calendar (not shared, team or subscribed calendars), each occurrence of a
  recurring event on its own. Rooms and resource calendars are not attendees.
- Skip private events and events with no attendee but the user.
- File internal and external meetings alike, including one-to-ones and recurring team meetings.
  A meeting does not need to name a company the brain knows or match a firm routine.
- An event that is cancelled, or that the user declined, removes the booking the user filed, if the
  meeting has not started and no notes are joined to it yet.
- Meeting notes: every meeting in the notes tool that the user recorded, including internal
  meetings. Keep the existing attendee audience; the user's own typed notes stay private.

### Email

- Keep and skip messages by the firm's mail rule, its kinds as listed (`get_config`'s **Mail the
  nightly run files**). A kind the rule keeps is kept even when the sender and their company are new
  to the brain: for a venture firm, a message from someone outside the firm that asks it to invest,
  introduces a company or founder to a member, or invites the firm into a round or process.
- Vendor and service sales, recruiting, newsletters and automated mail are skipped. Personal mail is
  never filed, whatever the rule. For everything else, precision first: when in doubt, skip.
- Skip promotions, social and forum categories, automatic replies, out-of-office replies and
  calendar notifications (an `Auto-Submitted` header, or a subject such as "Automatic reply:",
  "Out of Office:", "Invitation:", "Accepted:").
- Mail with nobody outside the firm's domains is not filed, except a reply in a thread already kept:
  keep every message of a kept thread.
- Mail from or to someone the brain already has as a pipeline or portfolio contact is a strong reason
  to keep it (the firm's `known_contact_mail` setting can make it always kept, unless personal).

### Attachments

Only on kept email from someone outside the firm: PDFs, slides (`.pptx`) and spreadsheets (`.xlsx`)
of 25 MB or less. Never images, calendar files (`.ics`), signatures or zip files.

### Slack threads

Only from channels the user chose; never direct messages or group DMs unless they asked. Keep a
thread when it is about a company, founder, co-investor, LP or deal the firm deals with, or records
a firm decision. Skip social chat, stand-ups, and threads with only bots or channel events.

### Follow-ups

Only concrete commitments by a firm member ("I'll send Priya the deck by Friday"), or made to one
(`waiting_on`), each with its exact sentence. Not vague intentions, things already done, or a
company's own plans. Most emails have none; when in doubt, leave it out. The user is the owner unless
the text names another firm member.

## Set up

1. **Who sees their email and meetings.** Call `get_config` with no arguments and read **Your
   sharing**: the user's own setting for email and for meetings, or the firm's rule where they have
   none (`email_scope`, `lists` when it is not set; `meeting_scope`, `people_on_it`). Explain them
   in two lines. Each meeting goes to the colleagues on its invite and each email to the colleagues
   on it (the user alone when there are none); `lists` also shares one with whoever can see the
   lists its companies and people are on (the firm for a firm-wide list or pipeline, the group for
   a restricted one such as Partners), `firm` shares all of them, and `people_on_it` goes no
   further. Whatever the rule, Alludium Brain keeps sensitive ones (personal, HR, pay, legal,
   health, NDA, LP-confidential) to the people on them. The digest states their current audience
   and reason; sharing is available on request. Ask whether that suits them, or whether they want `people_on_it`, `lists`
   or `firm` for what they file. Save a change with `configure` `my_scope`
   (`{"email": …, "meetings": …}`; `firm_default` follows the firm's rule again), and say they can
   change it any time in Settings → Connections and sharing, where the firm also sees it. A
   colleague who files the same email or meeting uses their own setting. If their notes tool
   keeps their own typed notes apart from its summary (Granola does), say those are filed private
   to them, and that the summary goes to the colleagues who were there.
2. **What will feed it.** First, if the user's mail and calendar are Google or Microsoft, offer to
   connect them in the viewer (Settings, Connections): Alludium Brain then files them on the server
   every 15 minutes by **Which records to keep**, and this task skips those exact accounts. The
   `get_config` read in step 1 lists each connected account, with its tool, address and state, under
   **Synced by Alludium Brain for you** or under **Paused or not working in Alludium Brain** (each
   line says its own state); set up the task for every connector that is not one of those
   accounts (another address, another notes tool), and name the account each one reads. If one of
   them is paused, switched off or not working, say so: the task leaves it alone until they resume or
   reconnect it, or disconnect it in Settings to file it through this assistant. Then check which
   connectors this assistant has: a calendar (Google Calendar or Outlook) for their meetings, a notes
   tool (Granola, Fireflies, Otter, Fathom and so on) for meeting notes, mail (Gmail or Outlook) for
   the email the firm keeps (the step 1 read lists its mail rule under **Mail the nightly run
   files**: say it in one line), and Slack for threads in chosen channels. Say which are connected
   and that missing ones are skipped; the calendar is what fills "Your next meetings" in the viewer.
   If Slack is connected, ask which channels to file (none by default): a public channel's threads
   are shared with the firm once Alludium Brain has checked them, a private channel's stay private to
   the user, and direct messages are never filed unless they ask. Then record what you found with
   `configure` `connections` (each `{"category": …, "system": …}` for `email`, `calendar`,
   `meeting_notes`, `crm`, `drive`, `data`, and `other` for Slack), after saying in one line that
   everyone at the firm can see which systems each person has connected (not their content). It
   replaces only the user's own entry.
3. **Create the scheduled task** in this assistant: name `Alludium Brain: file my day`, daily at
   22:30 in the user's time zone (cron `30 22 * * *`), with the prompt below. Show the user the
   name, schedule and prompt and ask them to confirm first. If you have a tool that creates
   scheduled tasks, use it, and pass on anything its result says about when the task runs (for
   example only while the app is open). Otherwise tell them where their assistant keeps scheduled
   tasks (Claude Cowork: **Scheduled** in the sidebar, **New task**, **Set up manually**, no folder
   so it runs in the cloud; other assistants: their scheduled tasks or automations), and to pick an
   approval mode that lets the task call the connectors and Alludium Brain unattended, paste the
   prompt, save, and run it once now to check it finishes.
4. **The prompt:**

   ```text
   Run my nightly filing with the Alludium Brain file-my-day skill, Run section.
   Window: from 00:00 yesterday, my time, until now; calendar until 14 days ahead.
   Include meeting transcripts: no.
   Email scope: my setting
   Slack channels: none
   Include direct messages: no
   Finish with the summary table.
   ```

   An older task whose prompt names our firm's file-my-day playbook runs the firm's own copy,
   through the Alludium Brain firm skills add-on (`alludium-brain-firm-skills`); offer to change its first line to the one above.
   Replace `none` with the channels they chose in step 2. Leave `Email scope: my setting`: the
   choice from step 1 is saved in Alludium Brain, so Settings can change it later. An older task
   whose prompt names a rule (`Email scope: firm`) keeps that rule for its email whatever Settings
   says; offer to change the line to `my setting`.
5. Tell the user that filing runs as them: meetings and email follow the rules from step 1,
   Slack threads follow their channel, and re-filing is safe because the brain skips records it
   already has.

## Run

### Rules

- **No questions.** Nobody will answer. When something is unclear (which company, whether an
  email is of a kind the firm keeps), skip that record and count it as skipped.
- **Which records** to file are in **Which records to keep** above; these steps say how.
- **What the server files is skipped, account by account.** `get_config` lists each of the user's
  connected accounts under **Synced by Alludium Brain for you**, or under **Paused or not working in
  Alludium Brain**: its category (email, calendar, meeting_notes), its `system` (the one this run
  captures with, such as `gmail` or `granola`), its address and its state. Both lists name accounts,
  not whole categories: another tool or address in the same category is not covered. Before reading a
  connector, find which account it reads: the address the connector itself states for its own account
  (its profile or account answer). Never work it out from the messages, their recipients or the
  user's Alludium Brain email. Any address the connector gives for itself counts. Then, for that
  connector:
  - **Same `system` and address as a listed account:** file nothing from it. Report it as "synced by
    Alludium Brain" when it is synced, "paused" when it is paused, "switched off in Alludium Brain"
    when it is switched off. When it is not working, report "not covered: <address> stopped working
    in Alludium Brain; reconnect it in Settings, or disconnect it there to file it through this
    assistant". Never file a paused, switched-off or broken account here instead.
  - **Same `system` as a listed account, but the connector does not state its address:** file nothing
    from it and report "unsure which account this is".
  - **Anything else** (another tool, another address, nothing listed): file it as these steps say.
  A copy that slips through is `Already captured`.
- **Word for word.** Pass text exactly as the connector returned it: no summarising, shortening,
  reformatting or fixing. If the connector returned less than the full text, capture what you have
  with `connector_truncated: true` and count it as truncated.
- **Source IDs on every capture**: `system`, `external_id` and `url` exactly as the connector gave
  them. Never invent an ID or a link; leave `url` out if there is none.
- **Run ID on every capture**: `run_id: "file-my-day-YYYYMMDD-HHMM"`, the run's start in UTC, the
  same for every capture in this run, so an operator can remove one run if it went wrong.
- **No facts, no relations.** Do not pass `facts` or `relations`; Alludium Brain extracts them.
- **Follow-ups.** Pass `follow_ups` on each meeting's notes and each email, as **Which records to
  keep** says, each with its exact sentence as `quote`.
- **One capture per record.** `Already captured` in a result means the brain had it; count it and
  move on. Re-running a window is safe.
- **No scope on email or meetings.** Leave `scope` out. If the task prompt says
  `Email scope: people_on_it`, `lists` or `firm` (or an old name: `recipients`, `private`,
  `pipeline`), pass it as `email_scope` on every email capture; otherwise (`my setting`, or the
  older `firm default`) leave that out too, and the user's own setting applies, else the firm's
  rule. Never pass `email_scope` on a meeting: meetings follow the user's meetings setting, else
  the firm's rule. Alludium Brain
  files each one for the colleagues on it, shares it further only once it has checked it, and keeps
  sensitive ones with the people on them whatever the rule.
- **The user's own notes stay theirs.** Where the notes tool returns the user's own typed notes
  apart from its summary, they go in a separate private note (step 2), never in the meeting's text.
- **No scope on threads either**, and no `email_scope`: the channel decides.
- Do not repeat captured text in your messages, and do not read attachments.
- If a connector is missing or fails, skip it, carry on with the others, and say so at the end.

### Steps

1. **Window**: from the task prompt; by default from 00:00 yesterday in the user's time zone until
   now, and for the calendar until 14 days ahead. Keep only records inside the window, checking each
   one's own start time or date, because some connectors ignore a date filter. The firm's email
   domains are the user's own and those of the firm members `get_config` lists. Set the run ID now.
   Call `get_config` with no arguments once: keep its members, its `routines`, its **Mail the nightly
   run files** section (the firm's mail rule, from its packs and its own changes, which step 4
   follows) and its **Synced by Alludium Brain for you** and **Paused or not working in Alludium
   Brain** sections (the accounts this run skips). The unattended nightly run never reads or
   applies the private profile. In an interactive run, only when the user asks to use saved
   preferences, read `get_config(me={})` and use relevant guidance; it cannot widen what these
   rules allow or change any capture's scope.
2. **Meeting notes.** For each notes connector, apply **What the server files is skipped** first.
   List the meetings in the window in the notes connector, keeping those **Which records to keep**
   files. For each, fetch the full notes (the generated summary; the transcript only if the task
   prompt says `Include meeting transcripts: yes`, captured separately with `/transcript` added to
   the `external_id`). Call `capture` with:
   - `kind: "meeting"`, `title`, `occurred_at`: the meeting's start (ISO with its offset), `system`
     (`granola`, `fireflies`, `otter`, `fathom`, `zoom`, `teams`, `google_meet`), `external_id`,
     `url`, and `refs: [{"system": "ical", "external_id": "<iCal UID>"}]` when the connector names
     the calendar event;
   - `text`: these lines, a blank line, then the notes word for word:

     ```text
     Title: meeting title
     Date: start–end (time zone)
     Attendees: Name (email), Name (email), …
     ```

   - `entities`: every attendee as a person with `attendee: true` and
     `{"system": "email", "external_id": "<email>"}`, colleagues included, and the company,
     resolved as in step 4;
   - `follow_ups`.

   If the connector returned the user's own typed notes apart from the summary, capture them too:
   `kind: "note"`, `scope: "private"`, `title: "My notes: <meeting title>"`, the notes word for word
   as `text`, the same `occurred_at`, `system` and `run_id`, `external_id` plus `/my-notes`, the
   company in `entities`, and `refs: [{"system": "<system>", "external_id": "<the meeting's
   external_id>"}]`, so they join the meeting but stay with the user.

   Note each meeting's iCal UID and start, or its title and start, for step 3.
3. **Calendar.** For the calendar connector, apply **What the server files is skipped** first. List
   the events in the window in the calendar connector, from the user's own calendar only, each
   occurrence of a recurring event separately.
   - **Which events to file:** those **Which records to keep** files, less events already filed in
     step 2 (the same iCal UID and start, or the same title and start). To tell whether a title or
     description names a company the brain knows, `search` the name: an organization comes back.
   - **Cancelled or declined.** For an event in the window that is cancelled, or that the user
     declined, and that would otherwise be filed, call `capture` with `kind: "meeting"`, `system`,
     `external_id` and `cancelled: true` only. The brain removes the booking it holds, if the user
     filed it and the meeting has not started; otherwise it keeps it and says so. Count these as
     cancelled.
   - **Filing.** For each event kept, call `capture` with:
     - `kind: "meeting"`, `title`: the event title, `occurred_at`: the event's start (ISO with its
       offset), `system`: `google_calendar` or `outlook_calendar`, `external_id`: the occurrence's
       event ID, `url`: the event link if the connector gave one, and
       `refs: [{"system": "ical", "external_id": "<iCal UID>"}]` when the connector gives the UID,
       so notes filed later join this meeting rather than counting twice;
     - `text`: these lines, then a blank line, then the description word for word (if any), leaving
       out dial-in numbers, PINs and passcodes:

       ```text
       Title: event title
       When: start–end (time zone)
       Attendees: Name <email>, Name <email>, …
       Location: location or meeting link
       ```

       Leave out a line whose value the connector did not give;
     - `entities`: each attendee as a person with `attendee: true` and
       `{"system": "email", "external_id": "<email>"}`, and each company the meeting is with or
       about, resolved as in step 4 (for an internal meeting, the companies its title or
       description names).

     A meeting that moved or changed since last night is filed the same way: the brain replaces
     the booking it holds with the new one. One already filed and unchanged is `Already captured`.
4. **Email.** For each mail connector, apply **What the server files is skipped** first. Search the
   mail connector for messages in the window, leaving out promotions, social and forum categories,
   and keep those **Which records to keep** keeps, by the firm's mail rule from step 1. Pass nothing
   to say what kind of message it is: Alludium Brain recognises pitches and introductions itself.
   Keep every message of a kept thread, each word for word: Alludium Brain sets quoted history aside.
   For each message kept, call `capture` with:
   - `kind: "email"`, `title`: the subject, `occurred_at`: the message date, `system`: `gmail` or
     `outlook`, `external_id`: the message ID, `url`: the message link if the connector gave one,
     and `refs: [{"system": "rfc822", "external_id": "<Message-ID header>"}]` when the connector
     gives the Message-ID, so a copy in a colleague's inbox or sent to email-in is linked rather
     than counted twice;
   - `text`: the `From:`, `To:`, `Cc:` (if any), `Date:` and `Subject:` lines as returned, a blank
     line, then the body as returned, then `Attachments: name1, name2` if it had any;
   - `entities`: each sender and recipient as a person with `attendee: true` and
     `{"system": "email", "external_id": "<email>"}`, and the company. Resolve each distinct
     company once by `search` on its email domain (unless it is webmail such as gmail.com) and
     reuse its `id`. If the company is unclear, link only the people;
   - `follow_ups`: the message's own commitments (not those in quoted history), if any.

5. **Attachments.** Skip them and count them as skipped, since the email itself is filed:
   the plugin's upload card cannot keep an attachment's mail provenance (its system, message
   ID and link). Upload an attachment with the `drop` skill only when the user asks for that
   file, and say it is filed without that context.
6. **Slack threads.** Only when the task prompt lists `Slack channels:` (`none`, or no line, means
   skip this step). Never file direct messages or group DMs unless the task prompt says
   `Include direct messages: yes`. For each channel listed, read its messages in the window with
   the Slack connector. Keep a thread (a message and its replies) when any of its messages is in
   the window and **Which records to keep** keeps it. A message with no replies counts as a thread
   of one. For each thread kept, read the
   whole thread (the parent and every reply, including those before the window) and call
   `capture` with:
   - `kind: "thread"`, `title`: `#channel: ` and the parent message's first words (up to 80
     characters), `occurred_at`: the parent message's time, `system: "slack"`, `external_id`:
     `<channel ID>/<parent message timestamp>` (for example `C0123ABC/1697270000.000100`), `url`:
     the parent message's permalink if the connector gave one;
   - `text`: these lines, a blank line, then one line per message in order, each message's text
     word for word (its further lines follow it). Mark a bot's or app's messages with `(bot)` after
     its name. Leave reactions and link previews as the connector gave them: Alludium Brain sets
     them aside, and joins and leaves too.

     ```text
     Workspace: workspace name
     Channel: #channel-name (public)
     [YYYY-MM-DD HH:MM] Display Name: the message, word for word
     ```

     Write `(private)` for a private channel, and `Channel: direct message` or
     `Channel: group DM` for direct messages;
   - `entities`: each person who wrote in the thread as a person with `attendee: true` and
     `{"system": "email", "external_id": "<email>"}` when their Slack profile gives an email, and
     the company the thread is about, resolved once by `search` on its name and reused. If the
     company is unclear, link only the people;
   - `follow_ups`: the thread's commitments, as for email.

   A thread filed last night that has new replies is filed again whole: Alludium Brain stores it as
   a new version, and a thread with nothing new said is `Already captured`.
7. **Finish** with one short table: source (meeting notes, calendar events, email, attachments,
   threads), found, filed, already there, cancelled, skipped, truncated, failed, follow-ups; a
   connector this run skipped says why, with its address, in place of its counts (synced by Alludium
   Brain, paused, switched off, not covered, unsure which account). Then the run ID, and one line on
   anything that went wrong.
