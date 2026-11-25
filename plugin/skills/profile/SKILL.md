---
name: profile
description: 'Save and manage the user''s own private memory in Alludium Brain, on their request. Use for explicit requests to remember or save something about the user, including how the assistant should respond to or address them (recurring format, language or tone) even without a named Brain task ("Remember: start every brief with risks", "remember that I…", "save this"); a remember request is saved, not just kept in this chat. Also use for requested corrections, "forget that", "show my profile", reading saved preferences or style when the user asks to use them, learning a writing style from text the user chooses, and turning learning from sent mail on or off. A stated preference without a save request is neither saved nor offered for saving. Not for company/person facts (use note) or firm-wide conventions (use onboard).'
---

# Your profile

The profile is the user's own memory in Alludium Brain: their preferences, remembered instructions and
writing style. Only they can see it; it is never searched, summarised or shared with the firm, and
it follows them to any host connected to the brain (Claude, ChatGPT, the nightly run). Use the
connector's `get_config` and `configure` tools with `me`, always on its own (no firm sections in the same call).
`get_config(describe=["me"])` gives its fields, allowed values and rules; use it before writing
profile fields you don't know.

## Rules

- **About the user, not about others.** "Remember that I sit on Ferrolith's board" goes here.
  "Remember that Acme's CFO left" is a note about a company: use `note`. A firm-wide rule ("our
  memos use these headings", "deal stages are…") is firm configuration: use `onboard`.
- **Save only on explicit request.** Save when the user asks ("remember…", "save…"), passing
  their request in their words in `said` on every added item. "Remember…" or "save…" is the request
  itself: save it in that turn; keeping it only in this chat does not remember it. A stated
  preference without a save request is neither saved nor offered for saving. General response preferences use `general`.
  Tell them what was saved only after the write succeeds.
- **Keep one-off requests in the current task.** Quoted examples, another person's preferences,
  hypothetical statements, behaviour and repeated edits are not authorization to save.
- **Inferred writing styles need approval.** A writing style is saved pending; the server uses it
  only after `approve_style`, which you call only on the user's yes. This separate style approval
  does not apply to preferences the user directly stated.
- **The profile never changes who can see what.** An instruction about sharing never shares
  anything: share only when the user asks and confirms the audience.
- **Never store secrets.** No passwords, keys, personal data about others beyond a name, or
  anything the user asks you not to keep.
- **Role and focus come from the team.** The profile shows the user's role and focus areas from
  their member entry in the firm configuration. To change those, use `onboard` (the team is
  visible to the firm). A private note about their role ("I lead our climate deals") can be an
  `about` item.

## Remember something

1. Read the current profile with `get_config(me={})`. For an explicit correction, edit the matching
   item rather than leaving contradictory old and new items. If the same preference already exists
   for the same topic, keep it once; the same wording for different topics is separate guidance.
   If a save cannot be verified, say so; do not claim it was remembered.
2. Turn what the user said into one or more faithful, concise items. Preserve exact requested
   headings, limits, exceptions and scope; do not invent a broader rule or save conversational filler.
   Keep their exact original words in `said` when rephrasing:
   - `preference`: how they like work done, with a `topic`: `briefs`, `meeting_prep`, `digest`
     (what's new), `notes`, `writing`, `never` (what never to do) or `general`. For example
     "Briefs: lead with the decision needed, then the numbers; at most 10 lines."
   - `instruction`: a standing rule, for example "Always cc Priya Raman on portfolio updates",
     "Don't offer intros for crypto companies". Give it a `topic` if it is about one kind of task.
   - `about`: their role or focus in their own words.
   - **For one firm skill**: a preference or instruction with `topic: "skill:<name>"`, for example
     `skill:ic-prep` "Lead my IC memos with the risks", or `skill:reach-out` "Never mention our
     fund size". It is used when they ask for their saved guidance while running that skill. Use the
     skill's name as `configure`'s description lists it. If they want the procedure itself to
     differ, not just a line of guidance, offer their own version of the skill (the `playbook`
     skill).
3. Call `configure` with `me: {"add": [{"kind": …, "topic": …, "text": …, "said": "<their words>"}]}`,
   or `edit` for a matching correction. Use the returned saved item and its ID to verify the result.
   If the tool fails, do not promise future recall: explain that saving failed. A conversational
   acknowledgement by itself is not a save.
4. After success, briefly say what was saved, for example "Remembered: always cc Priya on portfolio
   updates [prf_…]. Only you can see this." When also producing requested work, lead with that work,
   not the save acknowledgement. Put the concise confirmation after the work when it fits, or keep
   it clearly separate from the deliverable. Never let administrative confirmation displace the
   requested opening or ending, or exceed an applicable length limit.

## Show, change or forget

- **Show**: `get_config` with `me: {}`. Show the profile grouped as it comes back, with each item's
  ID, where it came from and when. Do not add anything of your own.
- **Change**: `me: {"edit": [{"id": "prf_…", "text": "…", "topic": "…"}]}`.
- **Forget**: `me: {"forget": ["prf_…"]}`; forgetting the writing style's ID also removes its
  examples. "Forget everything about me" is `me: {"forget": ["all"]}`: confirm once first,
  wait for the user's yes, then delete. Permission to save a preference does not waive this check.
- When the user names an item by its words rather than its ID, read `get_config(me={})` to identify
  the saved item; if two could match, ask which.

## Learn my writing style

Only when the user asks, and only from text they wrote themselves.

A style is for one **purpose**. `general` is for anything drafted in their name. Five more are for
one kind of message each, and a draft of that kind uses that style in place of the general one:

| Purpose | Learn from their own… | They might say |
|---|---|---|
| `outreach_cold` | first messages to people they had not met | "learn how I write cold emails" |
| `intro_request` | messages asking someone to introduce them | "look at my past intro asks" |
| `intro_double_opt_in` | introductions they made between two people | "learn from my intros" |
| `follow_up` | nudges and follow-ups after no reply or a meeting | "how I follow up" |
| `decline` | messages saying no | "learn how I pass on companies" |

Pick the purpose from what they asked for. If it is unclear, ask: "Is this for your general
writing, or one kind of message, such as cold emails?" Keep to one purpose per style. Never mix
cold emails and declines into one style.

1. **Ask which text**, if they have not said: their sent emails (through the mail connector, for
   example "my last 10 emails to founders"), memos or documents they wrote (through Drive or
   another connector), or notes they wrote in the brain (`search`, then only sources whose author is
   them: the server refuses anyone else's). For a purpose, keep only messages of that kind: a
   decline style learns from declines, not from every sent email. Skip forwarded or quoted text and
   other people's replies. Six to twelve pieces are enough (five for a purpose, if that is all
   they have).
   **Mail fetched through a connector**: file the messages only if the user asks, privately with
   `capture` (their system and message IDs, `scope: "private"`). Cite filed messages by `source_id`
   so excerpts stay references into their filed mail and go if deleted. Otherwise cite the messages
   by system and external ID.
2. **Describe the style** in five to eight short lines: tone, typical length, structure (bullets
   or prose, what comes first), how they open and sign off, words or habits they use, and what
   they avoid. Pick two or three short excerpts (a few sentences each, word for word) that show it
   best and hold nothing they would not want kept in their profile.
3. **Save it pending** with `me: {"style": {"purpose": "<purpose>", "description": …, "learned_from": "<what, as they
   chose it, e.g. 10 sent emails to founders, October 2026>", "sources": [{"system": "gmail",
   "external_id": …, "title": "<subject>"}, …], "examples": [{"text": "<excerpt>", "system": …,
   "external_id": …, "title": …}]}}`. For a brain note, give `{"source_id": "src_…"}`, and for its
   excerpt `{"source_id": "src_…", "text": "<exact words from it>"}`: the server keeps only its
   place in the note, so the excerpt goes if the note is deleted. A new pending style replaces an
   earlier pending one of the same purpose. The current style for that purpose stays in use
   meanwhile, and styles for other purposes are not touched.
4. **Show it to the user** exactly as the result gives it (description and examples) and ask: "Save
   this as your writing style?" For changes, save it again (step 3). On a no, `forget` its ID.
5. **On their yes**, call `me: {"approve_style": "prf_…"}` with the pending style's ID. It replaces
   the current style of the same purpose. Reply in one line: "Saved your writing style for cold
   emails (learned from …) [prf_…]" (or "your writing style" for the general one).

## Sent-mail classification

Only on the user's request "Turn on learning my style from my sent mail", call
`configure(me={"learn_style_from_sent_mail": true})`. For "Turn off learning from my sent mail",
call `configure(me={"learn_style_from_sent_mail": false})`. Do not offer either action.
This opt-in is off by default and covers newly filed sent mail. With it on,
`get_config(me={})` lists counts and source IDs per purpose the user can ask to learn from. Counts are data, not an offer
to learn; learn a style only when the user asks, from text they choose, using the pending approval
flow above. `false` turns classification off.

## How other skills use it

When the user asks to use saved preferences or style, asks what is remembered about them, or
names a preference, `get_config(me={})` reads their whole profile, while
`get_config(me={"task":{"topic":"briefs"}})` reads one task's active guidance (choose its topic;
add `skill` for a firm workflow). For a requested draft in their style, topic `writing` and an
optional `purpose` return the approved style or its general fallback. Saved skill guidance is
read this way on request; firm-skill reads do not attach it.
When requested, relevant active guidance shapes format, order, length and voice, never citations
or access. Pending styles and unrelated topics are not used. The current user request takes
precedence. The firm's template still determines the required content. A request in the
moment overrides the profile for that task. Drafts in the user's name (a memo, an email)
use the writing style when requested; firm documents keep the firm's own conventions (headings, sections) from the
firm configuration.


For “open my account/settings” or workspace switching, call `open_account()` to show
the account card. For “which workspace am I in?” or a background identity check, use
`get_config(account={})` to read the data without opening a card. Reuse the current
`workspace_context`; do not repeat this lookup before every Brain call. Include that
context on either tool to retain the current selection. Pass `account` alone to get_config or configure.
The card can approve an additional workspace in the signed-in browser and select it for
this chat without reconnecting the assistant. Approval is explicit, revocable and lasts
up to eight hours; membership alone is not approval.

Use the returned `workspace_context` on **every Brain tool call**, including uploads,
profile changes and skill loading. After the user changes the card selection, read its
visible selection message and replace the previous reference. If the host places the message
in its composer, the user sends it to confirm; “Tell assistant” retries a failed handoff.
Never retry a rejected context by omitting it. Open a fresh account card and let the user
choose again. Do not claim success until the authenticated result names the selected
workspace. Existing work already admitted keeps its original workspace. Other chat
contexts retain their selections; removing workspace approval invalidates all contexts
using that approval. These references route calls, not isolate chats sharing one credential.
