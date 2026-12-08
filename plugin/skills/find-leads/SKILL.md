---
name: find-leads
description: Find new companies or accounts to pursue with the user's own connectors (a venture or company database, the CRM, web search, a file they attach), check each against Alludium Brain, hold back what is plainly outside the firm's thesis or ICP, and save the rest to a leads list with cited evidence - in a conversation, shown first and saved only on a yes. Never emails anyone. Use for "find me seed-stage B2B AI infrastructure companies in the Nordics", "build a list from this newsletter", "build a list from this CSV / conference attendee list", "which founders do our portfolio CEOs know at stealth companies?", "find accounts like our best customers", and when a user-requested sourcing or scheduled run names the find-leads playbook.
---

# Find leads

Alludium's standard routine for every firm whatever its packs, bundled with the Alludium Brain
plugin. It is not the firm's own copy: when the user asks for their firm's copy by name, that
runs through the Alludium Brain firm skills add-on (`alludium-brain-firm-skills`).

For a search the brain should run by itself every night or week on the firm's own provider
accounts (a Companies House feed, a LinkedIn Boolean string, a research hunt), load the
`set-up-search` skill instead.

This is the procedure. A **sourcing skill** is a firm playbook describing a find-leads request with
settings (the request, sources, leads list, judging rules and a cap). For a user-requested run,
those settings describe its scope. Claude searches with the user's connectors; Alludium Brain never calls a
provider itself. The brain checks what the firm already knows and keeps the leads.

## Rules

- **Cite every reason.** Each "why it fits" quotes an item of the firm's fit profile and points to
  the candidate's own evidence (the provider record, the page, the row of the file). Each "known
  before" cites the brain's source. Nothing from your own knowledge of a company.
- **Never email anyone.** No outreach, no connection requests, no message of any kind. Writing to
  a lead is the `reach-out` skill's job, and only when the user asks.
- **Keep only what the evidence needs.** Per candidate: the name, domain, one line on what it does,
  its founders or contacts, location, any stage signal, and the provider's ID and URL. Do not look
  people up beyond that: no personal emails, phone numbers, home towns or social profiles, no
  enrichment calls on a person to fill a column.
- **Never merge on a name alone.** A company is matched by its domain (or a provider ID the brain
  already holds); a lookalike name is a different company. A founder is linked to a company only
  when the evidence shows it.
- **File nothing silently.** An interactive run shows the plan and the table and saves only on the
  user's yes. A scheduled run saves within its sourcing skill's settings and cap, and nothing else.
- **Private by default.** A new leads list is private unless the user says it is for the firm; the
  evidence and the run note are in the list's scope.

## The firm's words

Speak in the firm's pack's words, never VC words to a sales team. `get_config()` lists the firm's
packs when it has any other than venture, and heads its fit profile with the pack's word.

| Concept | Venture (`vc`) | Sales (`sales`) |
|---|---|---|
| organization | company | account |
| person there | founder | contact |
| fit profile | thesis | ICP |
| leads list | origination list | leads list |
| in the pipeline | in a deal (`in_deal`), or portfolio | an opportunity, or a customer |

## Steps

### 1. Plan

Call `get_config` once with no arguments. Read the fit profile (statement, in and out of scope, the
criteria, and for a venture firm the stages and regions), the firm's `systems` and the user's
`connections`, and the Lists section: each leads list is marked "leads". Only when the user asks
to use saved preferences, read `get_config(me={})` and use the relevant sourcing guidance.

Restate the request as:

- **Sources**: which of the user's connectors (named by what you have in this conversation: a
  venture or company database such as Harmonic or Dealroom, the CRM, web search, the attached file)
  and the provider's own filters. If the user names a source you do not have, say so; do not swap
  in another silently.
- **Filters**: sector, stage, region, founded since, headcount, as the user said them.
- **How many**: the number they asked for, else 25.
- **Which leads list**: one they name, else propose one. A list holds one item type: companies, or
  people for stealth founders (step 3). If it does not exist, say you will create it, private.
- **Judging rules**: the fit profile's items that decide in or out, quoted, plus any rule the user
  added.

Interactive: show the plan in five short lines and wait for a yes or a correction. From a sourcing
skill or a schedule: use its settings as they are and do not ask.

For a scheduled run, read the target list first with `lists(list="<list key>")` (its
entries, `added_via` and stages) and its last run note with `search(query="find-leads run <list
name>")`: look back only to that run's date where the provider can filter by date, and never
propose an entry already on the list.

### 2. Gather

Call the connector tools you have, paging until you reach the number in the plan or the source
runs out. From each result keep only the fields in the rules above, and the provider's record ID
and URL. For a file: read only the columns for those fields, not the whole file.

The brain's own network is a source too ("which founders do our portfolio CEOs know?"): the
portfolio from `lists(list="portfolio")`, each company's people from `entity_brief`,
then each of those people's relations and mentions with `entity_brief` on the person and
`search(query="<name>")`. The firm's own ties are `lists(list="network", filters={query:"<name or company>"})`.
Only people the brain's sources connect to them count, each with its citation.

### 3. Identity

- **A company needs a domain.** A candidate company with no domain in the evidence is dropped and
  counted, unless it is a stealth founder: a person building something with no company or website
  yet. A stealth founder goes on a people leads list, never on a company list.
- **A founder belongs to a company** only when the evidence shows it: a title at the company, an
  email at its domain, the company's own page naming them. Otherwise list them as "unconfirmed" and
  do not link them.
- **Never merge on a name alone.** Two results with the same name and different domains are two
  companies.

### 4. Known before

- One batch `search` with `query: ""` and `queries`: one `{"name": …, "domain": …}` per candidate,
  up to 200 rows a call; for a stealth founder the person's name and no domain. Judge each match by
  the `seen-before` skill's rules: a match by domain is the same company; a name match whose domain
  differs is a different company (verdict new, name the lookalike); a name match with no domain on
  one side is "possible match, not confirmed".
- The leads lists in `get_config`'s Lists section, the target first, each with
  `lists(list="<key>")` (up to 10 lists).
- Give each candidate one verdict, with a cited reason:
  - **new**: nothing in the brain matches;
  - **seen**: the brain has something on it (a deck, an email, a note, a CRM record), no meeting;
  - **met**: a meeting someone at the firm had with them;
  - **passed**: status `passed` or a pass decision, with when and why;
  - **in the pipeline**: at a stage of the firm's process, or the status the table above gives;
  - **on a list**: already on the target list (skip it), or on another leads list you can see
    (name the list and who added it).
- For up to 10 known candidates, `entity_brief` with `paths: true` gives the reason and the warmest
  path (the member with the strongest tie); for more, only for the ones the user asks about.

### 5. Screen

- **Hold back** any candidate whose own data puts it outside the fit profile: an out-of-scope
  sector, a stage or region the profile excludes. Count them and give the reason per group ("6
  held back: Series B and later"). They are not saved. When the evidence says nothing on a point,
  it is unknown, not out.
- **Order the rest** by how many fit items their evidence supports, for display only. Store no
  score, and write none into the list or the evidence.

### 6. Save

**What the user sees** first (interactive), in that order:

| Company | What they do | Why it fits | Known before | Warmest path | Saved |
|---|---|---|---|---|---|
| Fjordbyte (fjordbyte.example) | GPU scheduling for inference clusters | "B2B AI infrastructure" (thesis, in scope); seed round in March [Harmonic](…) | new | none in the brain | not yet |

Use the firm's words in the headings (Account, Contact, ICP). Then the counts: found, dropped for
no domain, new, known, held back, ready to save. Ask once: "Save the 14 new ones to Nordic AI
infra (private)?" Always ask above 25, even when the user asked for more up front. A known company
(seen or met) goes on the list only when the user says so; a passed one, or one in the pipeline,
only when they name it.

A scheduled run saves the new candidates in order, up to its sourcing skill's cap (25 when the
skill names none), and lists the rest in the run note's counts.

**Create the list** first if the user named a new one:
`configure(lists=[{"name": "<name>", "type": "leads", "item_type": "organization"}])`, or
`"person"` for stealth founders; add `"scope": "firm"` only when the user says it is for the firm.
A scheduled run never creates a list: if its list is gone, save nothing and say so in the run
summary.

**One `capture` per saved candidate**:

- `text`: the evidence, word for word as the provider gave it, starting with one line on why it is
  on the list ("Fjordbyte: GPU scheduling for inference clusters; Nordic seed, B2B AI
  infrastructure. Found by find-leads in Harmonic."). That first line becomes the lead's origin
  note and the entry's "why".
- `kind`: `external_record` for a database or CRM record, `document` for a web page or a newsletter,
  `note` for a row of a file the user attached (name the file and the row in the text).
- `system`, `external_id` and `url` of the provider record (`harmonic`, the record's ID, its page);
  for a web page `system: "web"` and the URL as both. A file has none.
- `title`: the company's name and the provider, e.g. "Fjordbyte (Harmonic)".
- `scope`: the list's (`private` for a private list, `firm` for a firm one).
- `entities`: the company with `type: "organization"`, its `name`, and `external_refs`
  `[{"system": "domain", "external_id": "<domain>"}, {"system": "<provider>", "external_id": "<its ID>", "url": "<its page>"}]`;
  a known company by its `id` from step 4 instead. On it,
  `lists: [{"list": "<list key>", "stage": "New", "values": {"added_via": "<the sourcing skill's name, else find-leads>", "owner": "<member>"}}]`;
  `owner` only when the user or the sourcing skill names one.
- Founders or contacts the evidence names, as `type: "person"` entities with only what the evidence
  gives, and `relations: [{"from_name": "<person>", "kind": "founder_of", "to_name": "<company>"}]`
  (or `role_at` with their `title`) only when the evidence shows it.
- A stealth founder: the person is the entity on the people list, with `lists` on them and no
  company.
- A scheduled run passes `run_id`: `find-leads-<list key>-<YYYYMMDD-HHMM>` (UTC).

Do not pass an origin: adding to a leads list records the lead's origin (outbound, via the list)
when it has none, and queues the brain's own known-before and fit checks. If `capture` says the text
is already captured (a known company whose record the brain already holds), add it with a short
note in the user's words instead ("Added to Nordic AI infra: Harmonic seed list"), linked by `id`,
with the same `lists`. If a capture refuses or warns, show its words to the user and do not retry
another way unasked.

### 7. Run note

One `capture` per run, `kind: "note"`, in the list's scope:

- `title`: "find-leads run: <list name>, <YYYY-MM-DD>";
- `text`: the request (or the sourcing skill's name), the sources used, then the counts: found,
  dropped for no domain, new, known (seen, met, passed, in the pipeline, on another list), held
  back outside the fit profile, saved; and the cost when the connector reported it (credits,
  calls). Counts, not company names: each saved company already has its own cited capture.
- No `entities` and no `lists`: `capture` cannot attach a note to a list, so the run note is linked
  to nothing and found by its title (step 1). Say so once if the user asks where the run is recorded.
- A scheduled run adds its `run_id`.

### 8. Further work on request (interactive runs only)

If the user asks for one of these after the save:

- **Make it a sourcing skill**: the `playbook` skill's "Write a skill from what the
  user does" section describes this. The body is a few lines: "The Alludium Brain `find-leads`
  skill describes sourcing with these settings:" then the request, sources and filters,
  the list's key, the judging rules, the cap and the owner. Nothing about this run's companies. It
  is the user's private draft until they propose it.
- **Make it a Search** instead, when the firm's provider accounts cover the source: the brain then
  runs it on its server each night and fills the Origination inbox. Load `set-up-search`.
- **Schedule it** (after it is a sourcing skill): a sourcing skill is a firm skill, so a schedule
  needs the Alludium Brain firm skills add-on (`alludium-brain-firm-skills`) to run it. Offer one only when its `run-firm-skill` skill
  is available here; otherwise say the schedule needs the add-on. A scheduled task in the
  user's own host. If you
  have a tool that creates scheduled tasks, show the name ("Alludium Brain: <skill name>"), the
  schedule (weekly unless they say otherwise) and the prompt, and create it on their yes: no
  folder, so it runs in the cloud on Claude while the laptop is closed, with an approval mode that
  lets it call the connectors and Alludium Brain. The prompt: "With the alludium-brain-firm-skills run-firm-skill skill, run my
  scheduled sourcing with our firm's <skill name> skill: save to list <list ID> (<list key>)
  at <scope> scope, using that ID for every list read and write, at most <cap> a run, from
  <sources>, and file one run note. If the skill now names another list or a larger cap, or
  that list is gone or no longer <scope>, save nothing and say so." Fill in the list's ID
  and current scope (`private` or `firm`) from `lists`, and the settings the user approved
  for the sourcing skill. Otherwise give
  the user those settings to enter in Cowork's **Scheduled** page. The brain never runs it.
- **Reach out** to the top few: use the `reach-out` skill for the ones the user picks. Drafts only, never sent.

Create or schedule a sourcing skill only when the user asks.

## Close

Interactive: the table with its Saved column filled in and the counts. Scheduled:
one short summary (list, sources, found, new, saved, held back, the run note's ID) and nothing
else.
