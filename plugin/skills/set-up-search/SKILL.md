---
name: set-up-search
description: Set up or change an Alludium Brain Search - a nightly source feed, a research hunt or thesis generation that fills a leads list on the server - from the person's own sentence, checked and dry-run before it is switched on; also spawn a Search from a thesis, add a curated vertical, park or revive a thesis, and change thesis generation. Use for "set up a search for new UK robotics companies", "watch LinkedIn for founders leaving DeepMind", "run this Boolean string every night", "change the Robotics feed", "spawn a search from this thesis", "add a vertical: runtime assurance", "pause the hunt", or when the viewer hands over "Use set-up-search". Also makes and tops up watch lists of people the firm knows ("watch the founders and lab people we've met", "add the people I've met since last month to our watch list", "stop watching Ines").
---

# Set up a Search

Alludium's standard routine for every firm whatever its packs, bundled with the Alludium Brain
plugin. It is not the firm's own copy: when the user asks for their firm's copy by name, that
runs through the Alludium Brain firm skills add-on (`alludium-brain-firm-skills`).

A **Search** runs on Alludium Brain's server against the firm's own data-provider accounts and fills
its own leads list, which the Origination inbox shows each morning. You write its plan here, in the
conversation; the brain checks the plan against each source's settings, keeps every version, runs
the dry run and, once someone switches it on, runs it on its schedule. There is no builder screen:
this conversation is the builder. For a one-off list from the user's own connectors, in this
conversation and today, use `find-leads` instead.

## Sales and VC use the same Search

Read the selected workspace's packs and labels from `get_config`. For a sales team, say
**Ideal customer profile** instead of **Thesis**, accounts instead of investment targets, and
customer needs, workflows and adoption timing instead of investability. The existing
`theses`, `thesis` and `thesis_generation` API keys and `write_thesis` tool remain unchanged.
An account's founder is not automatically its buyer or champion. Preserve the team's explicit
criteria; never replace them with VC cheque-size, fund-mandate or founder-quality criteria.
All review, scoring, shortlisting, drafts, parking, resurfacing and watch-list steps below also
apply to sales, with the same evidence, audience and spending rules.

## Rules

- **Score-only refreshes:** when the person asks to rescore existing candidates, first pause the
  Search, read its list, and confirm the exact existing entity IDs covered by their request.
  Send `configure(searches=[{id: search_id, rescore: [entity_ids]}])` alone for that Search (up to
  100 IDs). Follow `rescore_job_id` through `job_status`. It uses current mandates and the
  existing scoring/monthly caps, keeps discovery paused and never drafts outreach. Do not activate
  a Search or run a provider preview merely to refresh scores. Retain the before/after results.

- **Nothing runs until the person says so.** Save as a draft, dry-run, show the result, and switch
  it on only on a clear yes to that question. A dry run may make a few paid lookups within the
  Search's budget per run: say so before the first one.
- **Keep their words.** The request goes in word for word. A LinkedIn Boolean string the person
  gives (AND, OR, NOT, quotes, brackets) goes into `params.query` exactly as written: never
  re-quote, reorder, "fix" or translate it. If it looks wrong, ask; do not edit it.
- **Only what the catalogue offers.** Sources, settings and their values come from the catalogue
  `configure(searches=[])` returns. If the person asks for a source or a filter it does not have,
  say so and offer the nearest; never swap one in silently. Leave out date windows
  (`incorporated_from`, `incorporated_to`): each run sets them from `lookback_days`.
- **Private by default.** A Search is the person's own unless they say who it is for: specific
  people (`scope: "people"`, `people`), a group they are in (`scope: "group"`, `group`) or the firm.
  Whoever sees a Search sees its leads. Anyone may make, change or switch on a Search for any of
  these; what it spends stays within its budget per run and the firm's monthly caps.
- **Never handle keys.** Provider accounts are added by an Alludium operator. If the dry run says a
  source is not connected, say who to ask; never ask for or paste a key.
- **Refusals are reasons.** When `configure` refuses a plan, show the reason in plain words and fix
  the plan with the person. Never loosen a filter or drop a source to make it pass without asking.
- **Never email anyone.** A Search finds and scores leads; writing to them is `reach-out`'s job.

## The firm's words

Speak in the firm's pack's words: `get_config()` heads its fit profile with the pack's word.

| Concept | Venture (`vc`) | Sales (`sales`) |
|---|---|---|
| organization | company | account |
| person there | founder | contact |
| fit profile | thesis, fund profile | ICP |
| leads | origination leads | leads |

## 1. Read

- `configure(searches=[])`: the **sources** a Search can use (each with its settings, its cost class
  and what it is for) and the **Searches** the person can see, with status, last run and last 7
  days. For a Search they named, `configure(searches=[{"id": "<id>"}])` also returns its plan, its
  spec, its latest dry run and its runs.
- `get_config()` once: the fit profile (statement, in and out of scope, criteria, stages, regions) and
  the scoring rubric under Origination. Every Search screens against the fit profile and scores
  against the rubric unless the plan says otherwise.
- From a thesis, or to add a vertical: `configure(theses=[])`.

## 2. Turn the sentence into a plan

Pick the **generator**:

- `source_feed`: the request is a filter a source can run as code ("new UK software companies",
  "people whose title is CTO and who worked at DeepMind", "this Boolean string"). Most requests.
- `hunt`: an open research question no single filter answers ("teams working on runtime assurance
  for robots"): a `brief` and the `allowed_adapters` its research agent may use.
- `thesis_generation`: "find new theses in climate adaptation": the `areas` to look in and
  `allowed_adapters` its researcher may use. `web.fetch` reads known URLs only, not open-web discovery.

Put supplied page addresses literally in the hunt's `brief` or the generation's `areas` to authorize known-URL
fetches; storing them only in `sources`, the request or plan notes does not authorize those fetches.

Then write the **spec** (only these keys; the brain refuses others):

- `sources` (**source feeds only; research ignores these**): `[{"adapter": "<catalogue name>", "params": {…}}]`, settings named as the catalogue
  names them. Companies House for new companies and their officers; LinkedIn people search for
  people by title, past and current companies, location or a raw Boolean `query`, or a LinkedIn
  `search_url` run as it is; LinkedIn profile for named profiles; web fetch for a page.
- `exclude`: `[{"field", "any_of", "contains", "reason"}]` for what the person rules out ("no
  internships", "not dissolved"), on the fields the spec allows; each `reason` is shown in the dry
  run's samples.
- `lookback_days` (at least twice the schedule's interval: 14 for nightly), `max_new_per_run`.
- `max_candidates` caps candidates proposed by research (thesis generation also caps proposals at 10).
  `max_new_per_run` caps kept leads after checks; it does not limit research proposals. Match the
  person's requested bounds separately; neither field caps the number of source lookups.
- `stages`: leave out for all of dedupe, resolve identity, enrich, CRM check, fund screen, score.
- `routes`: destinations (`inbox_and_digest`, `inbox`, `store`); defaults send A to inbox and digest,
  B to inbox, below stored, using this Search's own latest applicable score. Store retains direct
  retrieval; Inbox excludes digest; Inbox and digest still requires the reader's subscription and
  permissions. Score-based delivery waits for a score. Store for Tier A also skips outreach drafting.
  Another eligible Search or an independent inbound entry may still surface the same company.
- `criteria`: leave out to score against the firm's rubric. When the person says what matters for
  this Search, or wants the firm's criteria weighed differently for it: `[{"key", "name", "high",
  "weight"}]`, "high" in their words; to reweigh, copy the firm's components from `get_config()`'s
  rubric and change only the weights. They are this Search's alone and change with its plan.
- `vertical: true` for a hunt in one of the firm's curated verticals.
- For a hunt or thesis generation, `fund` is the managed fund's entity ID from `get_config()`.
  Ask which fund when several are configured; a sole configured fund is used automatically.
  The server supplies current authorised linked-thesis and investment context in both preview
  and scheduled research. Do not paste mandates into the brief. Missing or inaccessible linked
  context fails with a reason; no configured fund/profile is reported as a limitation. The context
  must be visible to the Search's audience. A company score uses its own rubric and evidence;
  a generated thesis's score measures its strength, timing and entry point.
- The plan in words, as the person will read it: `who_counts`, `then`, `send_results` are **arrays of strings**,
  even for one line, for example `"who_counts": ["European founders"], "then": ["Score"]`.
  These lines explain the destinations and pending-score behavior; they do not override `routes`.

And the Search's own settings: `name` (short, theirs), `scope` (`private` unless they say who else;
with `people` or `group` for those),
`holds` (`organization`, or `person` for founders; set from the sources when left out), `schedule`
(`nightly`, or `weekly:mon` … `weekly:sun`), `budget_usd_per_run` (ask; suggest one from the
sources' cost classes: free sources need little, per-profile lookups more). A Search cannot be
switched on without a schedule and a budget per run.

## 3. Show the plan

In plain words, as the viewer's plan reads, before saving anything:

> **New UK robotics companies** (private, nightly, up to $2 a run)
> - **Sources:** Companies House incorporations, SIC 28990 and 62012, England
> - **Who counts:** incorporated in the last two weeks; not dissolved
> - **Then:** check the founders on LinkedIn; score against the firm rubric
> - **Result routes:** tier A to inbox and digest, tier B to inbox, below stored. Apply this Search's
>   latest applicable score; wait for a score before score-based delivery. Store retains direct retrieval.

Wait for a yes or a correction.

## 4. Save it as a draft and dry-run it

`configure(searches=[{"name", "request": "<their sentence>", "generator", "scope", "holds",
"schedule", "budget_usd_per_run", "spec", "dry_run": true}])`. The result names the Search's id, its
plan version and the dry run's job. If it refuses, step 3 again with the fix.

## 5. Show the dry run

Follow the job with `job_status(job_id)` until it is done, then read the Search with
`configure(searches=[{"id": "<id>"}])` and show:

- candidates found, **new after dedupe** (not already known to the firm), and the estimated **cost
  per run**;
- the samples, each with its line, and the excluded ones with their reason;
- anything the run reports wrong (a source not connected, a setting the provider rejected).

If it finds too many, too few, the wrong kind, or costs more than they want, change the spec with
them (step 6) and dry-run again. If the dry run has not started or never finishes, say so: the run
engine may not be switched on for the firm yet.

## 6. Ask before switching it on

Ask once: "Switch it on? It runs <schedule>, up to $<budget> a run, and fills <list> in your
Origination inbox." Only on a yes: `configure(searches=[{"id": "<id>", "status": "active"}])`. A firm
Search the person may not switch on: tell them who can (the refusal names them), and that they can
do it from the Search's page in Alludium Brain.

## Reviewing what it found

When the person asks what their Searches found ("anything good overnight?", "show me my inbox"),
call `lists` with `list: "inbox"` and `limit: 20`, with `filters.tab` (`to_review` by default,
`shortlisted`, `drafts_ready`, `resurfaced`, `parked`) and `filters.type: "person"` for founders only. Each
lead comes with its id, score and tier, why, which Search found it, the firm's history with it and
the next step. Show them as the result gives them, highest score first. For one lead, `entity_brief`
on its id gives each score component's reason with its sources and any outreach draft (the person
sends it themselves). Triage only what the person decides, with `update_list` on the lead's list: `triage` `park`
(`revisit_on` for when to look again), `pass` with their reason; `advance` adds it to the pipeline
with a decision. If the leads look wrong, change the Search (below).

## Changing a Search

Read it (`{"id"}`), restate the change in plain words, then save the **whole** new spec (it replaces
the stored one) with `dry_run: true`: each change is a new version. An active Search keeps running
and uses the new version from its next run: offer to pause it until the dry run looks right
(`"status": "paused"`). `name` (which renames its leads list too), `request`, `schedule`,
`budget_usd_per_run` and `thesis` change on their own; its generator and what its list holds are
fixed: make a new Search for those. `scope` (with `people` or `group`) changes who sees it and its
leads list together; only its owner or a firm admin may. Anyone who sees a Search can change it. If
the change is refused because the Search
"was changed meanwhile", read it again, show what changed, and redo the change on the new version.
Stop it for good: `{"id", "delete": true}` after the person confirms; its leads and sources stay.

## From a thesis

Read the thesis with `configure(theses=[])`: its gap, entry point and why now are the brief. Plan a
hunt (or a source feed, when a filter expresses it) as above, with `"thesis": "<thesis id>"` on the
Search, and `vertical: true` when it is a curated vertical. Its leads then show on the thesis.

## Theses

- **Add a curated vertical**: show `name`, `gap`, `entry_point` and `why_now` in the person's words,
  then `configure(theses=[{"name", "gap", "entry_point", "why_now", "scope"}])` (private unless they
  say firm). It is live at once. Offer to spawn a Search from it.
- **Edit** one: `{"id", "gap" | "entry_point" | "why_now"}`.
- **Park** or **revive**: `{"id", "action": "park" | "revive", "reason": "<their words>"}`; parking
  needs a reason.
- **Thesis generation** (schedule, park threshold, nightly budget):
  `configure(origination={"theses": {"schedule", "park_below", "budget_usd_per_night"}})`, firm
  admins only. The second review is the rubric's `second_review_at`, for leads and theses alike.
  Show the change first.
  These are **preferences only**: they do not create, activate or reschedule a Search. To run
  generation, read existing Searches first, then create or update the identified `thesis_generation`
  Search with areas, allowed sources and its own schedule. Save a draft, preview, show saved
  readback, and ask for activation approval. Reuse its ID for later edits; do not create a duplicate.
  A linked thesis records the relationship; do not claim its content reaches research from that link alone.

## Watch lists

A **watch list** is for people the firm already knows: everyone on it is watched, and their next
professional move (founder, stealth, an accelerator, a new or ended role) becomes a lead. Use one when
the person asks to keep up with people they have met, backed, passed on or been introduced by. Finding
strangers who match a filter is a Search (above), not a watch list. At a firm whose packs offer no
watch lists, `configure` refuses `type: "watch"`: say so.

### Propose people, by group

Read only what the person can see, and propose; add nobody until they confirm. Each person proposed
goes in one group, the first that fits:

| Group | Who | Read with | Proposed |
|---|---|---|---|
| `met` | People on a meeting or an email with a member in the last 24 months, ties `medium` or stronger (a meeting, or three emails) | `lists(list="network", filters={strength:"medium", within_days:730})` | Yes |
| `portfolio_founders` | Founders of portfolio companies | `lists(list="portfolio")`, then `entity_brief` on each company: its founders | Yes |
| `portfolio_alumni` | People whose role at a portfolio company has ended | the same briefs: roles with an end date | Yes |
| `passed_founders` | Founders of companies the firm passed on | `lists(list="companies", filters={status:"passed"})`, then `entity_brief` | Yes |
| `introducers` | People who introduced a company to the firm | `entity_brief`'s "How we found them" | Only when asked |
| `hand` | Anyone the person names | `search(queries=[…])` to find them | Always |

- **Filters** they ask for ("who worked at these labs", "CTOs", "since March") are applied to what
  those reads return (positions and employers in `entity_brief`, dates in the network rows). If a
  read does not say, the person is left out and counted, never guessed.
- **Never proposed:** members of the firm (`kind` `our_team` in the network rows), co-investors
  (`co_investor`), LP contacts (`lp_contact`), and anyone the person has already taken off this list
  unless they name them again. Anyone marked Do not watch is never proposed: `capture` refuses to
  add them to a watch list (`do_not_watch`), so leave them out and count them.
- **Lab lists** (everyone at a named lab, up to 1,000 people, refreshed monthly) are not available
  yet: no source in the catalogue lists a company's staff. Say so, and offer the `met` group filtered
  by those employers instead. Never invent a source or a call for it.
- A person with no LinkedIn profile on file shows **check profile** on the list and is not read: say
  how many there are.

Show the proposal before anything is saved: the count per group, the names (the first 20 of a long
group, and the rest on request), and who was left out and why (in counts). The person confirms,
drops people or whole groups, or adds names.

### Make it and add the people

1. Say what making it does, once: it is watched every night by its own Search, shown to the same
   people as the list; new people are read at once, then about every 28 days, weekly after a move.
   Re-reading profiles is not switched on yet, so until it is the list records who is watched and
   why, and finds nothing. Then make it on a yes:
   `configure(lists=[{"name", "type": "watch", "item_type": "person", "scope", "people" | "group"}])`.
   The reply names the Search it made.
2. **Who sees it** is the person's choice, private by default: `scope` `private`, `people` (with
   `people`), `group` (a group they are in, `group`) or `firm`. Moves become leads only for people who
   can see the list, so a firm-wide watch list should be a deliberate choice; say so if they pick it.
   `share(list=…)` changes it later, and its Search follows.
3. Add the people, one `capture` per group: `capture(kind="note", text="<their words, and who is
   added and why>", entities=[{"type": "person", "id": "<id>", "name": "<name>", "lists": [{"list":
   "<the list's key>", "values": {"group": "<group>"}}]}])`. Leave the note private: each entry shows
   only to readers who can already see that person.
4. Close with the list's key, its Search's name and id, and the counts added per group.

**Companies** can be watched too (`"item_type": "organization"`, entries with no group or `hand`).
Add each with its LinkedIn page, website and company number where known (`external_refs` with
`linkedin` `company/<slug>`, `domain` and `companies_house`); a company with none is found in the
news by its name only. Its Search reads each company weekly (LinkedIn posts and headcount, its news
page, a news search, Companies House officers and charges), labels each new item with the words it
rests on and drops routine posts. Say where news goes: on a portfolio or pipeline company it is filed
on the company; one the firm passed on, held or met resurfaces in the Inbox; one the firm does not
know is scored as a new lead.

### Top up, change and stop

- **Top up** ("add the people I've met since last month"): read the list (`lists(list="<key>")`),
  then propose by group as above, with `within_days` for the period asked, leaving out everyone
  already on it. Confirm, then `capture` as above.
- **How often**: the list's Search reads people every `cadence_days` (28 by default, 7 to 90) of its
  `linkedin.profile` source. Change it as any Search's plan (read it, save the whole spec with the
  new value).
- **Remove from list** (one list): `capture` with `"lists": [{"list": "<key>", "remove": true}]` on
  that person. Anyone who can edit the list may. Their snapshot goes when no watch list holds them.
- **Stop watching** (every watch list the person can edit): `entity_brief` lists the lists they are
  on; remove them from each watch list there, in one `capture`, after naming the lists.
- **Do not watch** (firm-wide: off every watch list, including ones the person cannot see, never
  read or added again, and nothing looked up about them) is for firm admins only, with a required
  note in the person's words. Confirm, then `configure(do_not_watch=[{"entity": "<id>", "note":
  "<why>"}])`; `"undo": true` lifts it (an admin only; it re-adds nobody). For anyone else it is
  refused with the admins' names: offer to ask one through a task (`update_list` on the Tasks list, as the reply
  shows), and only send it once they agree. `entity_brief` shows the mark on the person's page.
- **Archive** the list (`configure(lists=[{"name", "type": "watch", "archived": true}])`): its Search
  pauses; restoring it resumes watching.

## Close

One short summary: the Search's name and id, its status, plan version, the dry run's counts and
cost, and what happens next (it runs tonight, or it waits for someone to switch it on).
