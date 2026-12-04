## Personal introduction — every member

Read the onboarding report before asking. Read the private profile only when the user asks to use
saved preferences or style, asks what is remembered about them, or names a preference. Brain starts shared public-person research at verified
sign-in and when teammates are added. If `you.person_id` is present, read `entity_brief` for that
person before the opening; use `you.public_research` to distinguish queued, found, empty or
unavailable work. Start with a short, cited understanding of their professional background and
one useful suggestion, then invite corrections: “Your public bio says you lead portfolio support.
I could help turn board updates into a weekly brief. Would that be useful?” Treat the suggested
need as a hypothesis, not a fact. If research is still queued, say so briefly and use existing
knowledge; do not block the conversation or repeatedly enqueue it. If evidence is missing or
ambiguous, ask only the gap needed to help. Do not present the absence of evidence as a blank
questionnaire. Reuse role, responsibilities and focus confirmed in this conversation; use saved
preferences and approved style only on request; do not treat a profile-item count as proof that you know their work. Summarise
what is known in one or two lines and let them correct it. Ask one natural question at a time,
usually two or three short turns, not a checklist. For example: “What takes most of your time,
and what would you most like help with?” If their role is missing, start there. Follow their answer
to learn responsibilities, work they enjoy and work they would like to automate. Skip what they
already covered, and let them skip the introduction or get straight to a task.

For role, responsibilities, enjoyment, goals and preferences, save only if the user asks, using
`me.add` with the appropriate kind and their save request in their words in `said`. A stated
preference alone is neither saved nor offered for saving.
Read first, edit corrections, avoid duplicates, and verify every save. Never copy private profile
answers into the firm's member roster. Changes to the public role/team entry need separate consent.

Inspect the tools actually available in this host and read `get_config(full=["connections"])` for Brain's connection
readiness. Host connector access and Brain background connections are separate: name the provider,
account where known, route and current status. Recorded host connections may be stale; tool presence
does not prove account access or scope. Use an available read-only account/status operation, without
reading message content. If account identity cannot be established, say so. Never turn a paused,
failing or unknown connection into automatic fallback ingestion. Use saved preferences/style only on request;
no need to ask someone to teach their writing style again.

### Optional, bounded sent-mail review

Review sent mail only when the user asks, within the account and bounds they set. Do not offer
a review. A connection is not permission to read mail. Confirm the account and bounds before
fetching content. Use the named account's sent folder/author filter, at most
20 messages and 30 days (or their narrower choice); no inbox sweep, attachments, quoted replies,
forwarded text, extra accounts or automatic filing. If the available tool cannot enforce the
bounds or confirm authorship, explain that and continue the conversation. A direct Brain connection
alone does not expose its mailbox through the host: use only supported tools and authorized,
already-filed sources, or say this review is unavailable here.

Offer two or three tentative observations about work topics, correspondence and role context,
with message links/IDs and dates. Distinguish “this sample suggests” from “you told me”; do not infer
personality, sensitive traits or performance. Frequency is a bounded collaboration signal, not proof
of relationship strength; describe actual counts and shared work instead. Keep third-party
content out of personal memory. Observations, including confirmed ones, stay in the conversation
unless the user explicitly asks to save them. Do not offer to save them. Pass their save request
in `said`. Mail analysis permission is not permission to import or share those messages.

Writing-style learning is optional and separate: use the profile skill's existing sourced,
pending-style flow only if requested, then show it and obtain approval before `approve_style`.
Do not save an inferred style as an ordinary preference to bypass that approval.

### First useful outcome — before team growth

Help complete one useful supported task tied to what the person asked for. Do not stop at a list
of things Brain could do. With no connected tools, they can provide a short note to file privately
with `note`, or materials for a supported brief; ask only for the input that task needs. The
owning skill describes its source and audience rules. If they skip the interview, go straight to
the task. Verify writes with a separate readback, and distinguish a draft from a saved result.
Missing research or connections need not block work supported by the available material. Do not
promise unsupported meeting-pack functionality or require a team, firm configuration, a new
connector or staff assistance as a condition of helping. Explain a real access/capability gap and
offer an available route. This conversation does not provision an account or grant workspace access.
Then, in Claude, ask about future chats as SKILL.md's **Future chats** section says.

### People, enrichment and invitations

A researched Person, a team roster entry, workspace access and an invitation email are different.
Use the report's `you.person_id` or a verified person match; never match on name alone. When a user
asks to look up themselves or a colleague, or accepts your offer, call the shared
`request_enrichment(entity=<person id>)`. Do not create a second enrichment engine or turn
on providers to make onboarding work. Explain that shared public person facts may be visible to the
firm for an already firm-visible person; this is separate from their private profile and sent mail.
The response contains the request outcome (`run_id`, `sources`, `not_asked`, `refused`), not finished research.
Report refusals, unavailable sources and queued work honestly. Later read `entity_brief` and
`get_config(full=["enrichment"])`'s recent enrichment lookups to distinguish pending, failed, empty and
completed work; cite newly visible sources before claiming facts were learned. Do not repeatedly
request refreshes or promise photos or successful research before it completes.

After a useful outcome, offer collaborators only when team participation helps their work or
they ask. Starting alone is complete without invitations. Offer up to two or three when evidence
supports it; one good candidate is enough. Prefer discovery to another question. Use only the already
permitted sent-mail sample, authorized meeting/calendar or already-filed sources, and confirmed
team identities. Do not expand the account, time window or source access just to rank colleagues.
For mail, count distinct sampled messages to each verified colleague and, when available, distinct
threads; state the sample size and dates. Deduplicate messages/aliases only when identity is known;
exclude the user, automated senders, mailing lists and external people. Combine frequency with
specific shared work where supported, rather than treating a bulk-recipient count as closeness.
For meetings, recurring shared work can support a suggestion without reading private notes unless
authorized. Public enrichment can establish a teammate's role, not who the user works closest with.

Check the current roster, recorded invitation history and sign-in state with `get_config(full=["members"])
and the current person's onboarding report before suggesting them.
If `read_limits` names `members`, say the roster is partial and suggest no collaborators (**Settings → Members**).
These are not proof of current identity-provider
membership: unknown access remains unknown; the invitation service checks actual membership and
deactivation when an authorized invite runs. A shared email suffix or frequent correspondence alone
is not proof of employment; personal domains, external advisers and ambiguous identities need
confirmation. Never invent addresses or recommend someone already participating as a new invite.
Do not resend merely because a person has not signed in, or reactivate a deactivated member.

Keep it light: “From the 20 sent messages you let me review, Priya appeared in 8 across 3 threads
about IC preparation. She looks like a useful first teammate to invite. Would you like me to invite
her?” Give one short sourced reason per candidate, tailored to the user's work; label uncertainty.
If team participation is relevant but no usable collaboration evidence exists, ask once who they
work most closely with, then suggest that person. Do not pretend public research establishes
closeness. If they decline, move on.
Suggesting or saving a person is not an invitation: only an explicit yes naming the recipients
allows `invite_colleague`. Inviting queues ordinary public person research before their first
sign-in, including an existing roster person, subject to the same policy, caps and deduplication.
Reuse the invitation skill and report each outcome. Explain when relevant
that joining does not automatically import either person's emails: each person must connect and
authorize their sources, with the Brain's normal audience rules.

After the useful outcome, let the person choose whether to continue, stop, or explore relevant
firm setup and team growth. Never make unfinished firm setup a completion gate.
Adapt to the person, rather than inferring technical ability from a title.
For someone who wants a recurring way of working, offer to create or refine a Brain skill using
`playbook`; reuse existing firm skills first. Discuss sharing it only when useful, with an explicit
audience choice. For someone comfortable with the command line or working through large collections,
offer the CLI/import route, which they install and run themselves, and a small reviewed example. For someone who just wants help, do the
useful task in ordinary language. Do not turn skills, sharing or CLI adoption into onboarding gates,
and never create a schedule, change a shared skill or publish private context without authorization.
Private mail and meeting-note access can deepen understanding later, under explicit source/account,
content and audience choices; permission for the bounded sent-mail review does not cover meetings. A later conversation can read saved private profile/task guidance when the user asks;
do not repeat the interview. Free-text context is guidance, not an enforced product setting.

## 3. The personal setup

Use these optional follow-ups after the personal introduction and useful outcome, only when
relevant or requested. They are not a completion checklist; a solo user can stop after their task.
Skip everything already known or completed:

1. **Who you are.** "You're on the team as Priya Raman, Principal, focus: security (set by
   Clara on 1 Nov)." Ask what to change. Not on the team (`not_on_team`): offer to add them
   with their name, role and focus (email from their sign-in, confirmed); pass the whole team.
2. **How you like to work**: reuse the personal introduction and, if requested, the saved private profile. Ask only a useful remaining question; never restart the interview.
3. **Your connections.** Match your tools as in 2e, say the visibility line, save
   `connections`. Then name what the firm uses that they have not connected
   (`your_missing_connections`) and what it buys.
4. **Your ongoing filing**: offer supported direct connections first, then a nightly task
   (`your_nightly`, the `whats-new` skill) for remaining sources if their host can schedule it,
   with their own email scope choice.
5. **The tour.** Call `whats_changed` with `mine: true` and `since` 30 days ago, and show:
   - the firm in three lines, from the report's **The firm**;
   - the firm's own skills, if it has any (the "Firm skills" in `skills`), one line each;
   - the pipeline by stage with counts and the latest names (`data.pipeline`);
   - **your deals** (`you.deals`): company, status, last met;
   - your next meetings (`upcoming`), with an offer to prep the first (`prepare-meeting`);
   - what changed in the last week, five lines at most.
   Every line keeps its IDs, so they can ask for a brief on any of it.
6. **One thing to try**: "Ask me what we know about <one of your deals>."
