# How `configure` works

Permissions, limits, templates/routines, list catalogues and mail filing: `references/sections.md`.

- People and Companies are seeded types using `general` behaviour, holding `person` and
  `organization` respectively. Read `get_config(list_types={})` for their keys and IDs. Every workspace has
  core lists keyed `core:people` and `core:companies`, readable through `lists(list=…)` and
  `lists()`. They query existing visible entities; a list never widens source access.
  Additional lists keep independent contexts. Removal keeps the entity and its evidence. Core lists
  cannot be archived or narrowed. Use exact IDs/keys when names coincide.

- Read the member’s current sidebar choices with `get_config(list_navigation={})`. To show or hide
  one list at their request, pass `list_navigation: {choice: {list_id, enabled}}` on its own. Use an
  ID from the readback. To set a default for all visible lists of one type, use
  `list_navigation: {choice: {list_type_id, enabled}}`. An individual list choice wins over its
  type default. Both choices change only their own sidebar for this workspace and leave access intact.

- Firm admins can pause or resume an installed pack with `pack_state: {key: "vc", enabled: false}`.
  Read/describe `pack_state` first, then pass it alone with that `config_version`. The last enabled
  code pack needs Alludium support to pause. Resume with `enabled: true`; work and settings are kept.

  For a firm installed from catalogue files, read the alias from its `key` in the `pack_states`
  returned by `get_config(full=["admission"])` and pass it as `pack_state.key`. Pausing stops that
  instance's actions and keeps its history readable. A firm admin can pause every instance.

- Only a firm admin can deliberately restore deleted pack report templates, criteria or classification
  vocabularies. Describe `restore_defaults`, read a fresh `get_config`, then pass `restore_defaults`
  alone with `config_version`, naming stable origins such as `vc/templates/lp_update`,
  `vc/criteria/screening` or `vc/vocabularies/investor_type`. This restores the current default,
  records who/when/client and keeps every other definition. Repeat calls keep an existing copy.
  Paused packs must resume first; retired defaults are refused. Restore missing criteria before a
  report that needs them. Skills retain `skills: [{op: "restore", name: "…", version: N}]`.

- When making a list, `lists: [{name, scope, list_type: "people"}]` uses the seeded People type and
  infers `item_type`. Pass a visible type's key or ID. Type editing is on by default unless an
  operator has switched it off for the firm.
  If configure says editing is switched off, ask Alludium to restore it. The chosen type must be a
  visible type with the same behaviour (`type`, default `general`). Leave out stages, fields and
  template: the type supplies them. The list's audience must fit inside the type's audience.
  An existing list cannot switch type. Changing one list's stages or fields forks its shared type;
  changing a type for all its lists uses `list_types` (alone, without `config_version`, one operation
  per call). `get_config(list_types={})` reads the visible types. To create a pipeline type, send
  `list_types: {create: {kind: "pipeline", name, scope, stages, fields}}` while a pack offering pipelines
  is enabled. Supply at least one stage. Stage `kind` comes from enabled packs and is inferred if
  omitted. Stages accept `checklist` and `documents`. Omit `meaning`, `requires` and `records`.
  Link a list with `type: "pipeline"` and the new type's ID in `list_type`, then record stage moves with `update_list`.
  A win needs a stage of the firm's win kind to move the entry. Use the key or ID for `type` in
  `duplicate` (`type`, `name`, `scope`), `preview` (`type` plus the whole new
  `stages`, `fields`, `name` or `description`) and `edit` (the same, with the preview's
  `expected_revision` = `revision`, `impact_token` and a `stage_map` for each occupied removed stage).
  To change a field's kind or remove choices in use, include `value_map: {field_key:
  [{from: stored_value, to: replacement}]}` in preview and the same mapping in edit. `to: null` clears.
  Map every incompatible value (`incompatible_kind`); removed choices can stay unchanged when unmapped.
  Preview's `mapped` counts replacements; `incompatible` and `choices` show only values left unmapped.
  Sources match exact JSON types. Invalid replacements/keys or entity mappings refuse `invalid`;
  clearing a required value refuses `requirements_unmet`, writing nothing. Hidden affected values still
  refuse `hidden_impact`, even if mapped. Entity conversions and pipeline stage edits remain refused.
  Always preview first, tell the user what each list would lose, and edit only after their yes. A
  stale or changed preview (`stale_revision`, `impact_changed`) means preview again. After confirmation,
  send `list_types: {archive: "<key or ID>"}` alone to archive a standalone type the caller may edit. Lists
  using it keep their stages, fields, entries and history; it is no longer offered for new lists,
  duplicates or edits. A type with stage actions refuses `type_has_actions` until an edit clears them.
- For "create a task for the owner when an account goes at risk", configure the **list type**:
  `stage_actions: {at_risk: [{key: "owner_follow_up", kind: "create_task", to: {field: "owner"},
  action: "Review account risk", due_in_days: 2}]}`. `owner` must be a `member` field.
  Other `to` forms are `"mover"`, `"admins"` and `{group: "Portfolio"}` (a managed group).
  Instead of `due_in_days`, `due: {field: "renewal_date", offset_days: -30}` makes the task due 30 days
  before the entry's `renewal_date` (a `date` field; offsets -365 to 365). Only a date a member entered
  counts: if it is missing or came from a source, the run skips `no_date`; fill it in, then retry. The due
  date is fixed when the task is made, and the date field can't be removed while a binding uses it.
  `skill` may name an available approved skill or `core:<name>`. In a pipeline, set a way-out key
  in `stage_actions` (for example `stage_actions.passed`) to run when a decision takes the entry out.
  Authoring `on_outcome` bindings is unsupported.
  Other kinds: `{key: "lookup", kind: "request_enrichment"}` (admin-only, one per stage;
  firm-visible companies/people only), or `{key: "segment", kind: "apply_tag", vocabulary: "sector",
  tag: "climate"}` using existing vocabulary/tag keys. Tags cite a note in the list's audience.
  Omitted maps and keys keep their bindings; each supplied key replaces its list, and `[]` clears it.
  Use the same preview and confirmation flow.
  Configure bindings with `list_types`, including for the default pipeline's type. On the built-in
  `pr` and `test_job` types, use `create_task` with `to: "mover"`. A firm-defined record type can
  also assign a task to one person named in a member field and use `due` with a date field it defines.
  For a records run skipped with `no_date`, fill in the date and move the record out of the stage and
  back in. Other targets and kinds refuse `actions_unsupported`.
  Decisions and Tasks types take none. Actions-only edits leave list entries and history unchanged.
  Stage actions default off; `not_enabled` means an operator must enable them for the workspace.
  Removing or clearing bindings remains allowed while off; adding or changing one requires the switch.
  Reads still show `actions.enabled` and stored bindings with `available`, `unavailable` or
  `needs_rebind` state. Stage actions run asynchronously when enabled.
  Existing entries are unaffected.
  Fundraise and leads support comes in a later slice. A group target must fit the type and every
  list using it; admins targets require firm scope. Never copy masked `"a group"` back as a name.
- Set up recurring stage reviews with `kind: "review"` on a settable stage of a general entity
  list type. Read `get_config(describe=["list_types"])` for the cadence, opening day, time zone and
  optional date window. The owner must be a member field. Preview and confirm on the type and
  check `list.actions.reviews` on the linked list. The `stage-review` skill uses the
  declaration when the owner approves a host schedule.
- General/set-stage and firm-created type stages accept optional `meaning`: `open`, `won`, `lost`,
  `declined` or `on_hold`, e.g. `{key: "closed", name: "Closed won", meaning: "won"}`. Never infer it
  from a name. It is informational and triggers nothing. Omit it on an edit to keep the value for that
  stage key; explicit `null` clears it. A meaning-only type edit still uses preview, revision and impact
  token. Pipeline, leads, fundraise and watch stages refuse it and keep their existing kinds. Duplicates,
  forks, firm exports and pack defaults carry the declared value.
- A field's `kind` is text, number, date, choice, member (a colleague at the firm), url or entity. An
  entity field links existing people or companies to an entry, such as an event's "Responded" people:
  `{label, kind: "entity", multiple: true, entity_types: ["person"]}` (leave out `entity_types` for any
  type, `multiple` for one link). `capture` sets it with IDs or names (`{"add": [...]}` or
  `{"remove": [...]}` to change some); it never creates a person, and each member sees only the people
  they may see. A field that has held links can't change kind, narrow or be removed.
  Record types don't take entity fields yet.
- For records, `lists: [{name, list_type: "decision", scope}]` makes a Decisions list. Use
  `records.pr` for a visible seeded pull request type. A firm's own record type accepts its
  key or ID, and its `x.…` alias. Leave out `item_type`, stages
  and fields; the records type supplies them. These create a new records list, never an entity list.
- The connector lists each section by name and one line only. `get_config` with `describe` (alone) and the
  sections you are about to write, e.g. `{"describe": ["fit", "funds", "members"]}`, returns each
  one's fields, allowed values, examples and rules, who may change it and whether you can, and
  its current value with `config_version`. Call it once before the first write of those sections
  in a conversation, and again for a section a refusal names: a refused update lists each wrong
  value (`process.stages[1].kind: …`) and changes nothing.
  `Who:` "not you" means ask the person it names, never try. Never drop a section to get past a refusal.
- `get_config()` gives a short section index with `config_version`. `get_config(full=["process"])`
  reads named sections within a fixed budget; combine section names when needed. `full=["sharing"]` returns
  available people and groups; `full=["admission"]` returns current pack availability and words.
- Targeted reads include `full=["proposals"]` for document/default proposals, `["connections"]`
  for connection readiness, `["enrichment"]` for settings and recent lookups, `["email_in"]` for
  the email-in address, `["members"]` for roster/invitation/sign-in state, `["process"]` for stages
  and, while no stages are set, templates, and `["learning"]` for runs and lessons. Suggested
  tags are included with `["tag_vocabularies"]`. Skill names/text use `skills`, not a settings read.
  These reads carry `config_version`; `read_limits` explicitly identifies omitted data. Never
  replace an incomplete section or accept a proposal whose value was omitted. Inspect its source
  or viewer before deciding. Theme reads leave the server's logo stored, with its size metadata.
- An update returns only what it changed: those sections as they now are, under `config`, and the
  new `config_version`. Request the needed full sections when you need the rest. Pass the
  `config_version` you read with an update: if someone changed a section you are replacing since
  you read it, `configure` refuses and changes nothing, so read again, apply the user's change to
  what is there now and save that.
- With `full=["proposals"]`, `get_config` returns bounded `proposals`: configuration the
  brain proposed from the firm's own documents, waiting for a decision. Each has an `id`, a
  `section` (`process`, `thesis` or `funds`), the proposed `value`, the `quotes` it rests on, and
  what is `configured` now; a thesis proposal also has `adds`, what accepting it adds. Nothing in
  a proposal is applied until someone accepts it.
- Accepting a thesis proposal only adds to the thesis: it fills an empty statement or cheque and
  adds the stages, sectors, regions and criteria it lacks; it never removes or replaces what is
  configured. To change or drop a part, pass the edited `fit` with the acceptance.
- `proposals: [{"id": "cfp_…", "decision": "accept"}]` applies a proposal; `"dismiss"` drops it.
  To accept with changes, pass the edited section in the same call as the acceptance: the
  edited section wins.
  Accepting, editing and dismissing need visibility of the document and the same rights as the
  direct edit. Any member can decide a thesis proposal; gated changes need the same admin or
  permission as the direct edit. Alludium's newer defaults also need `approve_policy`. A refusal
  names who to ask; leave the proposal pending for them. A `value.kind: migration` proposal is for
  a retired upstream default: show its retirement, replacement and exact named references. Decide
  one alone, with accept or dismiss; skill migrations need `approve_skills`, others `approve_policy`.
  Never rewrite the installed definition, prose or historical data. Dismiss suppresses this retirement.
  `config.retired_defaults` lists notices; retirement alone does not stop an installed workflow.
- `funds` is the firm's funds (name, vintage, size, `currency`, `cheque`, strategy); it replaces
  the list, and each fund becomes a Fund in the brain. Always give each fund's currency (an ISO
  code such as GBP); nothing defaults to dollars. `cheque` is the fund's own first cheque,
  `{"min": 500000, "max": 1000000}`, in the fund's currency. `mandate` is what the fund may invest
  in, from its LPA or the partners' words: `{"statement", "stages", "sectors", "regions", "since"}`
  (`since` is the date it took effect). Changing a fund's mandate sends the firm's learning-run
  insights back for review; say so before saving it.
- Each section you pass (`fit`, `process`, `funds`, `custom_fields`, `members`,
  `memo_headings`, `house_style`, `templates`, `routines`) **replaces** the stored one. To add one criterion or one
  person, pass the whole thesis or the whole team. Never pass a section that is not changing.
- The fit profile is the `fit` section (shown to a venture firm as its thesis; `thesis` is its
  older name and still works, and reads return both). It is an object:
  `statement` (one sentence), `stages` (the funding stages the firm invests
  at, such as Seed and Series A, not its deal stages), `in_scope` and `out_of_scope` (sectors and
  themes), `regions`, `cheque` (`{"min": 500000, "max": 3000000, "currency": "EUR"}`, only when
  every fund's cheque is the same range in the same currency; when funds differ, give each fund
  its own `cheque` instead and leave the firm's out) and
  `criteria` (each `{"text": "...", "weight": "must" | "nice"}`, or without a weight). Leave out
  what the partner did not give. Put criteria inside `fit`; the separate `criteria` argument
  is only for older plugins. Alludium Brain checks companies against each part (`entity_brief` with
  `fit_check`), so keep each part short and specific.
- `members` is the whole team: name, email, role, `focus_areas`, `responsibilities` (what each
  person owns at the firm, in the partner's words: "IC prep", "LP reporting"). Who approves the
  firm's own skills is the `approve_skills` permission, not a member field. Focus and
  responsibilities show on each person's page. `configure` refuses a list that leaves out a current member
  and names who would be dropped. To drop someone, name them (name or email) in `remove`, only
  after the partner has said to. `remove` on its own drops those people and keeps the rest of
  the team as stored. A dropped member loses the firm-member role; the person stays.
- **Someone who left the firm** ("Tomas has left"): `deactivate` with their name or email, after
  the partner confirms. They can no longer use Alludium Brain, everything they filed stays under
  their name, and they stay on the team marked as left. `remove` of someone who has signed in does
  the same; only someone who never signed in is dropped outright. `reactivate` lets them back in.
  Both need a firm admin, and nobody can deactivate themselves.
- **Firm admins.** Removing members, `groups`, `permissions`, `email_scope`, `meeting_scope`,
  `connectors` and `origination`'s sharing, caps, models and scoring rubric
  change who sees, approves or pays for what, so once the
  firm has a firm admin (the admin role in its WorkOS organization), only admins can
  change them; `get_config(onboarding=true)` names the admins and says whether the
  caller is one, and `describe` says for each section whether you can (`Who:`). If a non-admin
  asks, say who can do it rather than trying. While the firm has
  none, anyone can, and onboarding asks to have one made. Everything else stays open to every
  member.
- `groups` are the firm's managed groups: who a note or document can be shared with besides the
  whole firm ("Partners", "LP & finance", "Fund II deal team"). Each entry is a `name`, its
  `members` (emails or full names; they replace the group's members) and an optional
  `rename_to`; only the groups named change. `remove_groups` deletes empty ones. Firm admins
  only. When `get_config(full=["members"])` lists `group_suggestions` (from the team's titles), offer them once
  ("Make a Partners group of Alice and Bob, so partner-only notes can be shared with just
  them?"); never create a group nobody asked for, and a title is never a reason to add someone.
- `process` is the deal process. `{"template": "seed_to_series_a"}` alone sets up a template's
  stages (`seed_to_series_a`, the default; `multi_stage`; `growth`; `blank`). `{"stages": [...]}`
  replaces the stages, in order. Each stage has a `name`, a `kind` Alludium Brain understands
  (`sourcing`, `screening`, `evaluation`, `due_diligence`, `decision`, `negotiation`, `closing`,
  `portfolio`), a `description`, an optional `checklist` (plain items a person ticks) and the
  `documents` it expects. A stored stage has a `key`: keep it when renaming the stage, so the
  history of companies at it follows. The kind sets each company's status (screening:
  prospect; evaluation to closing: in_deal; portfolio: portfolio) and what its page leads
  with. The ways out (Passed, Lost, On hold) are always there; never add them as stages.
  Do not pass the older `stages` (a list of names) when you can pass `process`.
- `connectors` (`{"on_delete": "remove"}` or `"keep"`) says what happens to a file deleted from a
  connected drive: `remove`, the default, hides it at once and deletes it with what only it
  supports once it is gone for good; `keep` keeps it, marked as removed from the drive. Change it
  only when a partner asks, and say which they chose.
- `packs` is the kinds of work the brain records for the firm, primary first, set by Alludium
  when it created the organisation. `get_config(full=["admission"])` shows them and `configure` cannot change them: if someone
  says the brain has them wrong, or wants another pack, tell them to ask Alludium. Custom fields,
  funds and tag vocabularies may name only the firm's entity types; `configure` refuses others
  and says which types the firm has.
- `memo_headings` is the firm's IC memo outline, in order: each item a `heading` and an optional
  one-line `guidance` on what goes under it (a plain string is a heading with no guidance).
  The VC pack's `ic-prep` firm playbook drafts under these; `[]` goes back to its default headings.
  `house_style` is a short note on how the firm writes memos (spelling, units, length, tone);
  `""` clears it. Both are a list and a note, not a template: no formatting, fields or logic.
- `extraction_guidance` is a short paragraph (600 characters at most), in the firm's words, on
  what matters to it in documents ("net revenue retention by cohort; customer concentration").
  The brain reads it when it structures uploaded documents, to look harder for those things. It
  never replaces fields: a figure the firm wants tracked is a custom field. `""` clears it.
- `me` is a member's private profile, not firm configuration: never pass it here. A member's own
  preferences ("I like short briefs") go to the `profile` skill; the team entry (role, focus
  areas) stays here and shows in their profile.
- `tag_vocabularies` and `dismiss_tags`: see "Tag vocabularies" below.
- `email_scope` and `meeting_scope` are the firm's defaults for email and meetings filed without
  a scope. Each always reaches the firm members on it (an email's sender and recipients, a
  meeting's invitees). `people_on_it` goes no further (the meeting default); `lists` (the email
  default) also shares it with whoever can see the lists its companies and people are on: the firm
  for a firm-wide list or pipeline, the group for a restricted one, and only that group when any of
  its lists is restricted; lists only one person or specific people can see never count. `firm`
  shares all of it. Old names are still read: `recipients`, `private` and `attendees` are
  `people_on_it`, `pipeline` is `lists`. Anything Alludium Brain finds sensitive stays with the
  people on it under any rule. Each person may set their own for what they file with `my_scope`
  (`{"email": …, "meetings": …}`, `firm_default` to follow the firm's again), in the nightly setup
  or in Settings → Connections and sharing. `my_scope` is not gated: anyone sets their own, the
  firm sees it, and it never changes anyone else's. Change the firm's only when a partner asks.
- `origination` is how inbound pitches are handled: `inbound_sharing` (`ask`, the default:
  the member a pitch reached is asked to share it; `pipeline`; `private`), the nightly caps
  `classify_usd_per_night`, `inbound_fit_check_usd_per_night` and
  `lead_fit_check_usd_per_night` (fit checks of companies added to leads lists; USD, 1 each by
  default) and `route_by` (`recipient`, the default, `focus_areas` or `responsibilities`). Only
  the fields given change; every read shows all five. Sharing and the caps are firm admins only, once the
  firm has one. Nothing acts on `pipeline` sharing or on routing yet: say so if asked. Change it
  only when a partner asks.
- The configuration applies to the whole firm, so everyone at the firm sees it.

- `systems` is the systems the firm uses, by category: `email`, `calendar`, `crm`, `drive`,
  `meeting_notes`, `data` (data providers such as `harmonic`) and `other`, each a list of names
  (`{"crm": ["affinity"], "meeting_notes": ["granola", "zoom"]}`). It replaces the stored section.
- `connections` is the **caller's own** connected systems in their assistant, each
  `{"category": …, "system": …}` (`[]` records none). It replaces only their entry, never
  anyone else's, and **everyone at the firm can see it** (connector names and when, never
  content). Say so before you record it.
- `cites` says where items of the same update came from: each `{"field", "source_id", "quote"}`.
  `field` is `section.part` or `section[item]`: `fit.statement`, `fit.stages`,
  `fit.in_scope`, `fit.out_of_scope`, `fit.regions`, `fit.cheque`,
  `fit.criteria` (`thesis.…` still works), `funds[<fund name>]`, `members[<email, else name>]`, `process.stages`,
  `tag_vocabularies.sector`, `systems.crm`. The source must be shared with the firm and the
  quote must be its exact words; otherwise the whole update is refused and nothing changes.
  Cite only what came from a source; what the partner told you needs no cite (the
  configuration's own record says who saved it). Replacing a section drops its old cites, so
  pass the cites again with an edited section.
- `onboarding: true`, alone, reads the onboarding report: the `phase`, what the brain knows about
  the firm, the data and the team, the caller (`you`) and `gaps`, each a key and a question.

# Tag vocabularies

Tags classify companies, deals, funds and theses by the firm's own lists: sectors, themes,
geographies, stages of interest. Claude tags from them when filing notes and meetings, and the
server when reading decks and email; `search` with `tags` then answers "climate companies we met
this quarter". People are not tagged (a firm member's areas are their focus areas).

- **Setting them up** (optional during the first interview; ask "Do you want to tag companies
  by sector or theme? Which do you use?"). Each vocabulary is a `key` (`sector`, `theme`,
  `geography`), a one-line `description`, optionally `applies_to` (default: organization, deal,
  thesis, fund), and `tags`. Each tag is a `label` the firm uses, a `description` of what
  belongs (it guides Claude and the server's model, so make it specific), `synonyms` its
  sources use, and an optional `parent` for a sub-tag (`Carbon removal` under `Climate`).
  Build the lists from the partner's words and their thesis. Do not add sectors they did not
  name; keep each vocabulary short (tens of tags, not hundreds).
- `tag_vocabularies` replaces the whole list. To add a tag, pass every vocabulary with the new
  tag added. Relabelling a tag keeps its `key` (from `get_config`'s output), so existing tags
  follow; a tag left out stops showing but is not deleted.
- **Suggested tags.** A label outside the vocabulary is never created: captures and the server
  store it as a suggestion, and `get_config(full=["tag_vocabularies"])` lists `tag_suggestions` with how many entities and
  examples. Show them to the partner. For each one they accept, add it to the right vocabulary
  (or as a synonym of an existing tag, if it means the same); stored suggestions are then
  applied (`get_config` says how many). Put the ones they reject in `dismiss_tags`
  (`["sector:Quantum"]`) so they are not listed again. Never accept or dismiss without asking.

