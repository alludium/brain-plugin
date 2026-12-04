## 2. The firm setup

### 2a. Which firm

From the user's email domain, the firm's name in the report and what they say, find the firm's
website and say in one line: "Is this your firm: Northwind Ventures, northwind.vc, London,
early-stage AI infrastructure?" Two candidates: show both and ask. Do nothing else until they
say yes. If the host has no web search, say so and use `references/interview.md`.

### 2b. Research

The research procedure is in `references/research.md`. Before proposing anything:

- open every page of the firm's own site that a Setup section's **Look for** points to, as well
  as its team page: search the site for them rather than stopping at the home page;
- look the firm up in **each** data connector you have (Harmonic, a Crunchbase-style
  connector, CRM enrichment), and the organisations its pages name too;
- then announcements, filings, press and public profile pages, to fill and cross-check.

Budget about 15 fetches. Collect each item with its exact quote, URL and date. Do not store
anything yet.

### 2c. Propose, one section at a time

Walk the report's Setup sections in their order, skipping those already done, each as a few
lines with links and short quotes, then the section's own question for what is not public. Then
the **Team** (names, titles, focus areas, then the gap: their emails) and **Tags** (a short theme
list from the pages above). By what a section fills:

- **`fit`**: the statement and each part the question names, item by item as the firm lists
  them, in its words: regions as listed ("UK, DACH, the Nordics"), not a summary ("Europe").
  Never from team members' focus areas or the organisations the firm works with (those are
  evidence, not the profile). Then ask for criteria that are not public, each a must or a nice
  only when the partner says so.
- **`process`**: rarely public. Offer the template `get_config(full=["process"])` lists first and ask what to
  rename; checklists can wait.
- **`status:…`**: the organisations themselves, as the pages list them: "Are these yours, and
  are any missing?" They are captured, not configured (2d).
- **Anything else** (such as `funds`): what the sources say, as `references/sections.md`
  describes that section.

For anything that disagrees between sources (a partner on a 2023 press release but not on the
team page; two figures for one thing), show both with dates and ask. Offer documents once: "If
you have documents on how the firm works or what it does, drop them and I'll take the setup from
them" (the `drop` skill, then `references/interview.md` step 1a for the proposals).

### 2d. Store each confirmed section

1. `capture` each page or record the section rests on, as `references/research.md` says
   (firm-scoped, `system: "web"` or the connector, the passages word for word). A data
   connector's record you relied on or showed as a match ("matching Harmonic") is captured too,
   as `external_record` with `system` the connector and its record ID, and cited like a page. For a
   `status:…` section, its confirmed organisations go on their page's capture, each with one of
   the section's statuses as the page says (`status:portfolio|exited`: `"portfolio"` or
   `"exited"`).
2. `configure` with the section (described first, as above) and `cites`: one per item that came from a source, with the
   `source_id` the capture returned and the exact quote. Items the partner gave need no cite.
   A refused cite means the quote is not in the captured text: fix the quote, never drop the
   check.

Members: pass the whole team, as `references/configure.md` says.

### 2e. The firm's systems

Look at your own tools and match them (names after the host's prefix):

| Category | Connectors |
|---|---|
| `email` | Gmail, Outlook |
| `calendar` | Google Calendar, Outlook Calendar |
| `crm` | Affinity, Attio, HubSpot (others: record them; the import supports these three) |
| `drive` | Google Drive, SharePoint, OneDrive, Dropbox, Box |
| `meeting_notes` | Granola, Fireflies, Otter, Fathom, Zoom, Teams, Google Meet |
| `data` | Harmonic, Crunchbase, PitchBook, Dealroom |
| `other` | Slack, Notion |

Ask once, with what you have ticked: "Which does the firm use? Email: Google · Calendar: Google
· CRM: Affinity · Drive: Google Drive · Meeting notes: Granola, Zoom. Right?" Save it as
`systems`. The firm's CRM is then its record for its own side of each deal; for an
organisation's own figures it stays an estimate. Then say the visibility line (Rules) and save the user's own `connections`.

Then one question on how the firm works: "Does the firm already have its own Claude skills,
templates for its documents, or a document on how it runs its process?" Skills: the `playbook`
skill imports them. Templates and process documents: drop them, or let the `playbook` skill read
past examples and propose the templates; otherwise note it as a next step.

### 2f. Next steps

End with an ordered list built from the report's `gaps` (call it again), each with what it
buys and the words to say:

1. **CRM import**: "Import our Affinity pipeline" (the `import-from-crm` skill; it dry-runs
   first): "your pipeline and its history, so briefs know every company you've seen". If the
   CRM is not connected here, say how to connect it; where you have a tool that suggests
   connectors, use it.
2. **Ongoing filing**: first offer direct Brain connections for supported mail, calendar and
   meeting-notes accounts where enabled. For what remains, offer "Set up the nightly Alludium
   Brain filing task" (the `whats-new` skill). Check the host's scheduler and explain when it runs;
   use manual filing when scheduling is unavailable. Never duplicate sources already synced.
3. **Drives**: "Ask Alludium to connect your Google Drive" (hello@alludium.ai).
4. **Email-in**: the firm's address from `get_config(full=["email_in"])`, if it has one.
5. **How the firm works**, if not done: "Teach Alludium Brain how we run <a recurring process the
   firm named>" or "Make our <document> a skill" (the `playbook` skill): "so everyone's assistant
   drafts in the firm's format".
6. **The team**: list who has not connected yet (the report's `team`) and offer to invite
   colleagues. When the user asks, use `invite_colleague` with each confirmed work email and
   name; never guess addresses or send automatically from research. Any member can invite.
   It grants ordinary member access and sends an email with app sign-in and AI setup links.
   Report each result honestly: access may exist even when email sending failed. Existing
   roles are preserved, and deactivated people need a firm admin to restore them.
7. **Existing collections**, if the firm has a vault, Notion pages or another source to import:
   offer the Brain CLI guide, for the user to install and run themselves, and access to the private import starter. Begin with a reviewed
   selection; do not import a whole account or assume source permissions become Brain sharing.

Reply with what was saved (the sections, in plain words; no source ID or link: the user does not
need one for a configuration save) and the list. Then offer one thing to try: "Ask me what we
know about <an organisation the firm works with>."
