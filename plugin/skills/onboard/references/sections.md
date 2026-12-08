## Additional configuration sections

Section reads, proposal decisions, funds/fit, team changes, process, packs, profile and sharing defaults:
`references/configure.md`. Each rule has one owner; the additional sections below complete the catalogue.

- `permissions` says which groups, besides the admins (who hold every permission), hold each one:
  `approve_skills` (approve, restore or retire the firm's skills, never one's own version;
  everyone by default), `approve_policy` (adopt a learning-run insight as the firm's rule),
  `final_decider` (who decides passes, investments and losses; advisory: a decision notes a
  decider outside it and never refuses; everyone by default), `manage_billing` (the firm's
  money: firm Searches today, the plan, boosters and invoices later; adding packs stays with
  admins) and `run_firm_reports`, each a list of managed group names or `"everyone"`;
  `[]` leaves it with the admins. Only the permissions named change. Firm admins only. The read
  lists who holds each and `You can:` says what the caller can do. Removing a group drops its
  grants and the result says who holds each now. Once the firm has a Partners group (and more
  than about five people), offer once: "Let Partners approve skills and insights as policy, and
  be the deciders of record?"; never change a grant nobody asked for.
- `settings` changes named limits, only those given: `learning_min_cases` (supporting cases an
  insight needs, default 5; holders of `approve_policy`). How many learning runs the firm may run
  a month is its plan's (`plan_usage`); Alludium sets what a run may spend, never in dollars to
  the firm.
- `plan_usage` is the firm's plan, set by Alludium, and this month's use of its allowance in
  units: meetings, emails and notes filed; document pages read; learning runs. Everything else is
  unlimited. When someone asks about the plan, limits or usage, answer from it in those units,
  never in dollars, and point to Settings → Plan and usage in the viewer. `configure` cannot change
  the plan: to change it, ask Alludium.
- `templates` and `routines` are the rest of how the firm works (its other document formats and
  recurring processes); the `playbook` skill captures them. `templates` with key `ic_memo` is the
  same as `memo_headings` and `house_style`: set one or the other.
- `lists` creates or edits lists, matched by key or name: the sets the firm or a member works
  through that are not the deal process, such as an LP raise, co-investors, a sourcing theme,
  talent or a personal watchlist. Each has a `name`, what it holds (`item_type`:
  `organization`, `person`, `deal` or `fund`; inferred when `list_type` defines it, otherwise required
  to create one), `scope` (`private`, the
  default; `people` with `people`, firm members by name or email; `group` with `group`, a group
  the user is in; or `firm`), optional `stages` in order (`[{"name": "Target"}, …]`; keep a stage's
  `key` when renaming it) and `fields` (`label`, `kind` `text`, `number`, `date`, `choice` with
  `choices`, `member` or `url`; `total: true` on a number adds up the list). `stages` and
  `fields` replace the list's. `name` is required to create and may be omitted on edits, as may
  `item_type`. Repeat the same payload, including its current `list_type` ID, to get `unchanged`.
  Archive with `{key, archived: true}` and restore with `{key, archived: false}`. List reads
  show the type's skills and their reader-specific states. A core reference is an Alludium skill; a firm skill runs in Claude
  through the Alludium Brain firm skills add-on (`alludium-brain-firm-skills`), and elsewhere when
  the user asks for it by name. A list's stages and values are the list's, never the company's. Entities go on a list through `capture` (the `note` skill).
  To change who sees a list, call `share` with `list` and the same `scope`, `people` or `group`
  as for a source: only its creator or a firm admin may. A restricted list hides itself, its
  entries and values, never the companies on it. `portfolio` is built in: never create a list
  with that name. Lists are rows, not part of the configuration: each member sees
  only the lists shown to them.

  List-type stage actions, preview/confirmation and runtime availability: `references/configure.md`.

- A list with `type: "fundraise"` (a venture firm's) is a raise for one of the firm's funds:
  `fund` is required, `item_type` is `organization` or `person`, and it comes with the stages
  Target, Contacted, First meeting, Diligence, Soft-circled, Committed, Passed and Lost to another
  fund, and a `commitment` field. It is usually restricted to a group (`scope: "group"`).
  Reaching Committed records the LP in the fund and its commitment, in the list's scope.
- A list with `type: "pipeline"` is another deal pipeline beside the firm's process, for a
  firm that runs one per fund or strategy ("Fund II has its own pipeline"). Ask whether the firm
  runs one pipeline or several before making any. It takes `template` (as `process` does) or
  `stages` in the process's shape (`name`, `kind`, `description`, `checklist`, `documents`), and
  optionally `fund`. Decisions move companies on it (`update_list` with `list`); capture only
  records a CRM record's stage there. The firm's own pipeline is the list keyed `pipeline`:
  its stages are `process` (change them there, never through `lists`), and through `lists` with
  `key: "pipeline"` and `type: "pipeline"` it can be renamed or given a `fund`; a firm admin can
  restrict it with `share`.
- A list with `type: "leads"` (a venture firm's origination list: a sourcing theme or a
  watchlist) holds companies or people (`item_type`) the firm could pursue. Its stages are
  fixed: New and Shortlisted, which a person sets through `capture`, then Contacted and Met,
  which filed email and meetings give; do not pass `stages`. It has `owner`, `revisit_on` and
  `added_via` built in, plus any `fields` the firm adds. Decisions take entries out (hold,
  pass, advance into a pipeline), and the entries stay, marked. A person's sourcing list is
  private; a team's is `firm`.
- `mail_rules` changes which mail the nightly run files. Every read lists the firm's rule under
  **Mail the nightly run files**: its packs' kinds of mail to keep and to skip, each with a key
  and a line. `{"add": [{"key": "board_packs", "description": "board packs from portfolio
  companies", "keep": true}], "off": ["recruiting"]}` adds a kind and switches a default off; it
  replaces the firm's changes, and `{}` goes back to the defaults. Personal mail is never filed
  and sensitive mail stays private whatever the rules. Firm admins only, once the firm has one.
  Change it only when a partner asks.
- Origination's Searches and theses (nightly source feeds, research hunts, curated verticals, thesis
  generation) have their own setup workflow. When a partner asks for one, use the `set-up-search` skill.
