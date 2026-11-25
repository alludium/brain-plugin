## What the brain has learned

`get_config(full=["learning"])` lists bounded `lessons`: what the brain has learned about the firm, with `counts` by
status. Taught lessons come from members' notes ("FC is Ferncastle", a link fix) and are active
at once; **proposed** ones come from the brain's own observers and wait for a person. Each has an
`id`, a `statement`, its `evidence` (source IDs), who taught it or which observer proposed it, and
how often it has applied.

- **Proposals.** When `lessons.proposed` is not empty, show each statement with its evidence count
  and ask the partner. On a yes, `configure` with `lessons: [{"id": "les_…", "decision":
  "accept"}]`; on a no, `"reject"` (it is never proposed again). A proposed field ("Track 'pilot
  sites' on organizations as a field") becomes a custom field, and the facts stated under that
  name are filed under it. Never accept or reject without asking.
- **Asking it to look.** "What should we be tracking?" or "suggest fields": call `configure` with
  `learn: ["fields"]`; it proposes, never applies. It also runs on its own once a day.
- **Undoing one.** "Stop reading 'Yusuf' as Yusuf Adeyemi": find the lesson in `lessons.active`
  and pass `"retire"`, with the partner's reason as `note`; what it did is taken back. `"restore"`
  brings back a retired or disputed one.

## Learning runs: what the firm's decisions teach

Once the firm has a history of decisions (an imported CRM, or months of use), a partner can ask the
brain what those decisions, taken together, teach: "why do we pass on consumer subscription
companies?", "what has changed since the new fund?". This is a **learning run**.

1. The firm needs a `decision_reason` tag vocabulary: the kinds of reason it records (for a venture
   firm: retention, acquisition economics, team, market size, valuation, stage or cheque fit,
   competition, traction, product risk), each with a description and synonyms in the firm's words.
   Set it up with `tag_vocabularies` like any other vocabulary, from the partner's words.
2. Define and start a run with `configure`: `learning_runs: [{"name": "Consumer passes",
   "kind": "decision_reasons", "outcome": "pass", "cohort": {"tags": ["sector:Consumer"]},
   "run": true}]`. A cohort can also take `decided_from` and `decided_to` (for example since a
   mandate change). `scope: "private"` reads only what the partner can see and keeps the results theirs,
   `scope: "group"` with `group` reads as that group sees and keeps them the group's; the default
   reads what the whole firm can see. Runs cost a little (a few cents; the firm's
   per-run budget) and take a minute or two; `get_config(full=["learning"])` shows each run's status. If the partner
   wants it kept current, add `"after_decisions": 10` (or their number): the run then starts on its
   own once that many new decisions in its cohort have come in (looked at daily). Or, or as well,
   `"every": "month"` (`week`, `month` or `quarter`) runs it on a schedule. `{"id": "lrn_…",
   "after_decisions": 0}` or `"every": "off"` turns either off.
3. Read what it found with `lists` and `list: "insights"`. Show each insight's statement, its cases
   with their quoted reasons, the cases that went the other way, its questions and its limits.
   Say plainly that an insight describes past decisions: it is not a rule and it never rejects a
   company.
4. Ask the partner, for each insight, whether it fairly describes the firm's past decisions. On a
   yes, `configure` with `insights: [{"id": "ins_…", "decision": "observe"}]`; on a no, `"reject"`
   with their reason as `note`. Never decide for them. A run that finds nothing says so: "not enough
   evidence" is an answer. An insight goes **stale** at its review-by date (a year on), when the
   thesis changes, or when a newer run no longer finds it: it leaves prep and briefs. `list:
   "insights"` lists stale ones; ask whether each still holds, then `"observe"` brings it back (due
   for review in a year), or `"reject"` or `"retire"` it.
5. `kind: "fit_vs_decisions"` asks where the firm's thesis and what it actually did differ: parts of
   the thesis that companies it advanced did not meet, and reasons that recur in passes of companies
   that fit the thesis but that the thesis does not mention. It checks each company against the
   thesis as the brain sees it today, so say that the comparison is with today's thesis.
6. **Adopting an insight as policy** makes it the firm's rule. Only holders of `approve_policy` (the
   firm's admins, or the groups `permissions` names) can, and only when the partner asks. Agree the
   exact line first, in their words, and where it goes: a thesis criterion (`adopt_as:
   "criterion"`, `text`, `weight` `nice` unless they say `must`) or an item on one stage's checklist
   (`adopt_as: "checklist"`, `stage`, `text`; it defaults to the insight's first question). Read the
   line back and wait for a yes, then call `configure` with only `insights: [{"id": "ins_…",
   "decision": "policy", …, "note": "why"}]`. The line is written into the configuration and
   recorded with the insight it came from. A policy still never rejects a company: a criterion shows
   in the fit check as met, not met or unknown. Retiring a policy (`"retire"`) leaves the line in
   the configuration until someone changes it; say so.
