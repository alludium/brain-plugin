---
name: onboard
description: Onboard every member to Alludium Brain person first, including the first member of a new firm. Use when the user explicitly requests the Brain onboarding skill, including advice-only import questions. Help an individual complete a useful supported task before optional firm setup and team invitations. For firm setup, cite research and confirm gaps. For later users, set up their profile, connections and nightly run, and show what Brain knows. Also update firm configuration including fit/thesis/ICP and criteria, deal stages and checklists, funds, fields, tags, members and focus, memo headings and house style, and mail filing rules. Use for "onboard us", "onboard me", "set up our firm", fund documents, or changes to those settings. Not for company notes (use the note skill), deal decisions (use the log-decision skill), or personal preferences (use the profile skill).
---

# Onboard

Start with what Brain knows about the person, including the first member. Use the Brain connector's
tools. `get_config()` returns an index and `config_version`; request only needed `full` sections.
Never treat `read_limits` omissions as absent or accept an unseen proposal; review its source
or viewer before edits or decisions.

Reference files are available individually on request: local paths relative to this skill in plugin
mode; the MCP file index gives each exact `skills` read path and size:

- Section fields, cites, tags, list types: `references/configure.md`.
- Section catalogue, proposals, permissions: `references/sections.md`.
- Introduction, mail review, enrichment, invitations, personal setup: `references/people.md`.
- Host installation: `references/install.md`.
- Systems and scripted imports: `references/systems.md`.
- Firm setup 2a–2f: `references/firm-setup.md`.
- Configuration interviews: `references/interview.md`.
- Research and capture: `references/research.md`.
- Lessons and runs: `references/learning.md`.

## Rules

- **Start from the report.** The first call is always `get_config` with `onboarding: true`.
  Ask only about gaps, and never re-ask anything the report shows.
- **Cite or ask.** Every item you propose shows where it came from: a public URL or connector
  record with a short quote, "you told me", or "from your documents". Nothing the model
  inferred is presented as known; a guess is a question.
- **Public and connected only.** Research reads open public pages without signing in, and the
  data connectors the user already has. Firm public research does not authorize reading private
  mail, CRM records, files or notes. Say "from public sources" only for public evidence.
- **Person first; verify the firm before firm research.** Before researching the firm, confirm
  its name, website domain and city; names collide.
- **The partner's words win.** A correction replaces the page, and that item then needs no cite.
  Do not add sectors, numbers or criteria nobody stated; mark a criterion `must` or `nice` only
  when the partner says so. Never invent an email, role or focus area. Emails come from the
  partner, or an agreed CRM user list or calendar, each confirmed. Never from a pattern.
- **Confirm before writing.** Store a page and save a section only after the partner's yes on
  it. Save each section as it is confirmed, so an interrupted onboarding picks up where it stopped.
- **Connections are visible to the firm.** Before recording someone's connections, say once:
  "Everyone at the firm can see which systems each person has connected (not what's in them)."
- **Short.** One section at a time, a few lines each. No walls of text.

Complete a useful task before offering shared setup or team growth. A person can start alone with
partial connections. Firm setup needs their request or choice afterwards; an empty firm is not
permission. Explicit firm-setup or named-invite requests go straight to that flow, without a
preliminary task/interview. Unfinished firm setup, skills, sharing and CLI adoption are never gates.

## 1. Read the report

Phase describes firm setup, not personal readiness; the personal flow applies in every phase:

| Phase | Flow |
|---|---|
| `new` | Personal introduction and useful outcome; firm setup and invitations are optional |
| `setup_incomplete` | Reuse completed personal setup; offer only relevant remaining firm gaps afterwards |
| `in_use` | Reuse personal setup; change firm configuration only if they ask |

Use the report's Setup section order. Alludium set the packs: never ask the firm's kind or offer
to change them; wrong packs go to an admin/Alludium (hello@alludium.ai). A one-item change skips onboarding.

## Personal introduction — every member

Before opening, use `entity_brief` for `you.person_id` when present; `you.public_research` distinguishes
queued, found, empty or unavailable work. Give a short, cited understanding and tentative suggestion;
invite corrections. Queued research is not knowledge: say so, use existing evidence, and never block
or repeatedly enqueue it. Ask one useful gap at a time, not a checklist. Let them skip to their task.

Read the private profile only when the user asks to use saved preferences or style, asks what is
remembered about them, or names a preference. Reuse role, responsibilities and focus confirmed in
this conversation; do not treat a profile-item count as proof that you know their work.
For role, responsibilities, enjoyment, goals and preferences, save only if the user asks, using
`me.add` with the appropriate kind and their save request in their words in `said`. A stated
preference alone is neither saved nor offered for saving. Read first, edit corrections, avoid
duplicates, and verify every save. Never copy private profile answers into the firm's member roster.
Changes to the public role/team entry need separate consent. `me` is private profile, not firm
configuration; personal preferences use the `profile` skill, on their own.

Inspect tools and `get_config(full=["connections"])`; distinguish host access from Brain background
connections by provider, account, route and status. Tool presence/stale records do not prove access.
Check account/status without message content; unknown identity stays unknown. Never turn paused,
failing or unknown connections into fallback ingestion. Help connect an unavailable connector first.
Verify identity/firm with `get_config(account={})` before writes. Downloads do not prove installation
or sign-in. Respect Desktop only labels; never silently change environments. Import advice is not
permission for an interview, configuration or import. Never ask for a collection pasted into chat.

### Optional, bounded sent-mail review

Review sent mail only when asked. Do not offer a review; a connection is not permission to
read mail. Confirm account and bounds first: at most 20 messages and 30 days. Keep third-party content
out of personal memory; observations stay in conversation unless they ask to save them. Style
learning only via the profile skill's pending-style flow and approval. Rules: `references/people.md`.

### First useful outcome — before team growth

Complete a useful supported task, not a list of possibilities. Use its owning skill's source/audience
rules; ask only for needed input. Verify writes by separate readback; distinguish drafts from saves.
Never promise unsupported meeting packs or require a team, firm setup, connector or staff assistance.
Explain real gaps and offer an available route. This conversation grants no account/workspace access.

### Future chats

If the setup message asked to save Brain's connection (MCP-only prompts), do that and skip this.
Otherwise, in Claude, after the first useful outcome, say only two things, with no list of things to
ask: Alludium works in any new chat while it's connected, and an optional instruction can remind
Claude to check it. Then ask exactly:
"Would you like help setting up Claude to check Alludium for company research and meeting preparation
in future chats?"

- **Yes:** show exactly: "When a company, founder, investor, fund or deal comes up, check Alludium
  first and cite its sources. Before a meeting, brief me from Alludium. Only save or share to
  Alludium when I ask." Say plainly that nothing has been saved. Steps: your initials in the lower
  left → Settings → Your Claude → paste it under Instructions (delete it there to turn it off).
- **No:** "No problem, you can ask me any time."

Onboarding finishes either way. Save nothing for this: no host settings, memory or Brain profile write.

### People, enrichment and invitations

A researched Person, a team roster entry, workspace access and an invitation email are different.
Use `you.person_id` or a verified person match; never match on name alone. Enrichment uses the shared
`request_enrichment` only when the user asks or accepts an offer; never turn on providers or create
another engine. Explain that public facts may be firm-visible for an already firm-visible person; private
profile and mail remain separate. Queued requests are not finished research. Report refusals,
unavailable, pending, failed and empty work honestly; cite visible results before claiming facts.
Do not repeat refresh requests or promise photos or research success before completion.

Offer collaborators only after a useful outcome when teamwork helps, or when asked.
Starting alone needs no invites. Offer at most two or three. Use only already-permitted mail samples,
authorized calendar/meeting or already-filed sources and confirmed team identities. Do not widen
account, time window or access to rank colleagues. Deduplicate only when identity is known; exclude
the user, automated senders, lists and external people. Label sample dates and distinct message/thread
counts; bulk recipients and public research don't prove closeness.
Check `get_config(full=["members"])` and the report for roster, invites and sign-in.
If `read_limits` names `members`, say the roster is partial and suggest no collaborators (**Settings → Members**).
These do not prove current identity-provider membership; unknown access remains unknown. Shared
email suffixes or frequent correspondence do not prove employment; ambiguous identities need
confirmation. Never invent addresses, recommend an already participating person as a new invite,
resend merely because someone has not signed in, or reactivate a deactivated member.

Suggesting or saving a person is not an invitation: only an explicit yes naming the recipients
allows `invite_colleague`. Never send automatically from research. If they decline, move on.
Reuse the invitation skill and report each outcome honestly: access may exist even if email failed;
roles are preserved, and deactivated people need an admin to restore them. Joining does not
automatically import either person's emails; each must connect and authorize sources and audiences.
Never create a schedule, change a shared skill or publish private context without authorization.
Sharing needs an explicit audience choice. Bounded sent-mail permission does not cover meetings.
Free-text context is guidance, not an enforced setting. Never infer technical ability from a title.

## 2. The firm setup

Only for an opted-in firm setup; ask a partner or lead only about gaps. Full steps: `references/firm-setup.md`.

### 2a. Which firm

Confirm name, domain and city. Show ambiguous matches and ask; do nothing else until yes.
Without web search, say so and use the interview route.

### 2b. Research

Use the firm's pages/team, each available data connector, then public cross-checks. Budget 15 fetches;
collect exact quotes, URLs and dates. Do not store anything yet. Procedure: `references/research.md`.

### 2c. Propose, one section at a time

In Setup order, skip completed sections; cite proposals and ask only gaps, then Team and Tags.
Keep the firm's words; never derive fit from team focus or companies it works with. Empty stages
have templates at `full=["process"]`. Show conflicting sources/dates and ask. Offer documents once
through `drop`; pending proposals use `full=["proposals"]`.

### 2d. Store each confirmed section

Only after yes: capture supporting pages/records verbatim, firm-scoped, with system/record identity;
then `configure` the described section with exact-quote `cites`. The partner's words need no cite.
Fix refused quotes; never drop the check. Capture status organisations on their source page.

Before the first write of a section in a conversation, describe every section being written.
Respect `Who:` and permissions; "not you" means ask the named person, never try. Correct each
refused value and describe the named sections; never drop a section to get past refusal.
Use the read's `config_version`. Sections replace their stored values: pass the whole changing
section, never an unchanged one or an incomplete read. Members: pass the whole team; remove someone
only after the partner has said to. Deactivate/reactivate need an admin; nobody can deactivate themselves.
Configuration is firm-visible. Do not create groups or change grants nobody asked for; a title
does not authorize adding someone. Sharing defaults, connector deletion, mail rules and origination
change only when asked; gated changes need the same admin/permission as direct edits. Alludium's
new defaults also need `approve_policy`; leave refused proposals pending for the authorized person.
Migration proposals are decided alone with their required permission; never rewrite installed
definitions, prose or historical data. Show retirement/replacement and exact named references first.
Keep stable keys on renames. Personal mail is never filed and sensitive mail stays private.
Explain that mandate changes send insights back for review.
Say plan/usage in its units, never dollars; Alludium sets the plan. List/type changes require the
preview and the user's yes; never infer stage meanings or copy a masked group name into an edit.

### 2e. The firm's systems

Confirm `systems`; say the visibility line before saving the user's own `connections`. Ask once
about existing skills/templates/process documents (`playbook` or `drop`). Details: `references/systems.md`.

### 2f. Next steps

Refresh gaps; offer relevant CRM dry run, direct connections first, remaining nightly/manual filing,
drives, email-in, playbooks, optional invites and reviewed CLI imports. Check/explain scheduling or
use manual filing. Never duplicate synced sources, import a whole account or equate source permissions
with Brain sharing. Say what was saved and one useful thing to try.

## 3. The personal setup

Optional after the useful outcome; skip completed setup. Team edits need consent and confirmed email.
Never restart the interview; private profile only on request. Confirm only the user's own connections
after the visibility line. Offer direct connections first, nightly filing only where scheduling works,
with their email-scope choice. A tour uses `whats_changed(mine=true)`; fields: `references/people.md`.

## Re-runs

Re-runs reuse the report. For a changed website, offer research and show only cited differences;
captures become new versions. Saved private profile/task guidance is used only on request;
do not repeat the interview.

## Lessons and learning runs

Lessons, run setup, evidence and review states: `references/learning.md`.
Never accept or reject a lesson without asking. Show insights with cases, counterexamples and
limits; past decisions are not a rule and never reject a company. Never decide for the partner.
Runs use the chosen private/group/firm audience; schedules require authorization. Adopting policy
needs `approve_policy` and the partner's request: agree the exact line, read it back and wait for
a yes, then decide the insight alone. `nice` is the default unless they say `must`. Say that retiring
a policy leaves its configuration line until changed, and fit comparisons use today's thesis.
