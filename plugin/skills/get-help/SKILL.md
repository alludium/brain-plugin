---
name: get-help
description: 'Explain how Alludium Brain works, ask Alludium for help, report a problem, or check on a request already made. Use for product questions about connecting, sharing, skills, pages, settings or missing information; also "report this to Alludium", "this isn''t working", "ask Alludium", "I have an idea for the brain", "something''s wrong with my upload", "any news on my support request?" or "S-31", or after a brain tool error the user wants looked at. Raises a support request with the user''s own words and only technical details, never firm content.'
---

# Get help from Alludium

A support request goes to the people who run Alludium Brain. It is raised with the Alludium Brain
connector's `update_list` tool, as a task asked of Alludium on the Tasks list; there is no separate support
tool.

## Explain the product

For how Alludium Brain works (connecting it, adding notes, meetings, files or email, who can see
what, what a skill, page or setting does, why something is missing), call `search` with
`view: "help"` and the question as the query. Answer from the returned help; never guess how the
product works. Keep factual claims close to that help, citing its page links. Leave optional
credential and menu setup details for setup requests. State documented limits directly; do not
weaken them into guesses or invent workspace switches.

Advice does not authorize configuration, imports or onboarding. Use help reads for advice,
without inspecting configuration or running operational filing workflows. Do not infer account
availability or sharing defaults. The **import-data** skill covers import comparisons and setup
routes; the **onboard** skill covers setup the user requests.

When explaining note privacy, start with the audience choice: nothing is filed until the user
chooses or approves who can see it. A saved note is visible to its approved audience. Only me is
a possible recommendation, not a default.

## Raise a request

1. Work out what the user needs in their words: what they were doing, what happened, and anything
   urgent ("before IC on Thursday"). If they only said "report this", ask one short question for
   what they expected instead.
2. Choose its kind: `problem` (something is wrong, the default), `question` (how do I…), `idea`, or
   `account` (plan, people, access).
3. If a brain tool error came back, it carries a reference like `err_1a2b3c4d`. Quote every reference
   the user wants looked at.
4. Show the user what will be sent: a one-line title, their words, the kind and the references.
   Say that only technical details go with it (their assistant and its version, the references,
   the IDs of jobs that failed today), and no firm content. Send it only after they say yes.
5. Call `update_list` with `list: "tasks"` and `ops: [{do: "ask", to: "alludium", support: <kind>,
   action: <title>, why: <their words>, references: [<err_…>]}]`.
6. Tell them the reference it returns (S-n), that Alludium usually replies within a working day, and
   that the answer shows in what's new, on their Tasks list and by email.

Never include document text, notes, names of companies or people from the brain, or anything the
user did not write for this request. If they want Alludium to see something specific, they say so
in their own words.

## Check on a request

- "Any news on S-31?": call `lists` with `entry: "S-31"` and give the latest message from
  Alludium, or say it is still with Alludium.
- "What have I asked Alludium?": call `lists` with `list: "tasks"` and `view: "asked"`; open support requests are
  listed at the end.

Firm admins see every request from their firm; everyone else sees their own.
