---
name: prepare-meeting
description: Prepare a short cited meeting brief from the calendar and Alludium Brain - attendees, their organisations, what the firm knows, colleagues' notes, open tasks and questions to ask. Use for "prep me for my call with …", "brief me for tomorrow's meeting" or "prepare for the Acme meeting".
---

# Prepare for a meeting

Use the calendar for who and when, and Alludium Brain for the firm's history. Adapt the brief
to the user's role and purpose, using what they say or `get_config(account={})` when needed.
If the user asks for their saved preferences, read them with `get_config(me={})`.

File only when the user asks. Don't offer to file pasted notes, documents, emails or companies on your own; answer what they asked.

1. **Find the meeting.** Use a connected calendar to find the event the user named. Take its
   title, time zone, attendees and description. Ask which event if several match. Without a
   calendar, use the details the user supplies and ask for missing attendees; never invent them.
   If the user supplied a meeting source ID, read it with `search(source_id=…)`; reuse its cited
   prep and look up only what is missing.
2. **Resolve people and organisations.** Search attendees' emails, then names or domains when
   needed. Distinguish colleagues from external attendees and resolve each relevant organisation;
   a domain is a clue, not proof. Ask about ambiguous matches and keep lookalikes separate.
   Read `entity_brief(entity="<id>")` for the resolved people and organisations: roles, prior
   interactions, who has met whom and the most recent state of the relationship.
   For a company, also pass `fit_check: true` and `insights: true` to gather fit evidence and
   comparable past decisions before choosing what belongs in the short brief. Treat past cases
   as context and questions to ask, never a rule or a reason to reject the company.
3. **Find the useful history.** Use `search` for recent notes, meetings and unanswered requests
   about these people or organisations. Include colleagues' observations with author and date,
   distinguishing facts, opinions and conflicting accounts. Use only material the user can see.
   Report thin coverage or a CRM-only record; do not import or backfill during meeting prep.
4. **Check open work.** Review `entity_brief`'s follow-ups and tasks. Read `lists(list="tasks", filters={entity:"<id>"})`
   and `lists(list="tasks", filters={entity:"<id>"}, view="asked")` for relevant open commitments and requests: what the user owes,
   what they are waiting on, owners and due dates. Include relevant colleagues' tasks only when
   visible. Separate recorded open questions from your suggested questions; do not create or
   update tasks while preparing the brief.
5. **Write a short brief.** Start with meeting, time, attendees and purpose. Then cover what the
   firm knows, the latest contact, colleagues' notes, open tasks and unanswered questions. Close
   with three useful questions to ask, marked as suggestions and tied to the gaps above. Put the
   information most relevant to the user's role first and omit empty sections.

Link every factual claim to the returned source link, using its title; never invent a citation
or print a bare source ID. Keep calendar facts tied to the event. Say when evidence is missing
or disputed. Summarise rather than paste whole sources. If using the user's private notes,
head the brief "Contains your private notes: do not forward" and mark those lines "(private)".
The brief stays in this conversation; filing, sharing or asking a colleague requires the user's
request and the corresponding skill's confirmation.

The firm may also have its own `prepare-meeting` firm skill. When the user wants the firm's
procedure, say where it runs: in Claude, through the Alludium Brain firm skills add-on
(`alludium-brain-firm-skills`); in Alludium Brain's web chat or another assistant connected to
Alludium Brain, by asking for the skill by name.
