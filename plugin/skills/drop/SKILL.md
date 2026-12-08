---
name: drop
description: Do not offer to file on your own. Upload files (pitch decks, data-room documents, memos, spreadsheets) to the firm's Alludium Brain without reading them. Use when the user attaches or points to files and says to drop, file, add or upload them to the brain, for example "drop this deck into the brain" or "file the Acme data room".
---

First check what must be preserved: if the user needs a file's original dates, its external-system
provenance (a Gmail attachment, a Drive or SharePoint file), task outcomes or a revision link,
follow that rule under "Which route" before calling anything, whatever the route. Likewise, an
engineering validation artifact follows its own rule there before any other route, and a `.docx`
the user gives to style the firm's Word exports follows "The firm's Word reference document"
below: do not open the card for it.

Otherwise, for a user choosing a local file in chat, call `request_upload(interactive=true)`. If the
user said what the file is, add only `title`, `doc_type` (e.g. `pitch_deck`), `entities` (the company
it is about) or `hints`; the card files the chosen file with them. Pass no other field with the
picker: it is refused. The Add Source card shows their signed-in firm and name, lets them choose
Only me, specific people, one of their groups or the whole firm, applies that audience directly,
and transfers the original directly from their computer. It does not need a code
sandbox or a desktop extension. The card follows processing and offers View source. Do not report
a completed upload until processing is done. If the host cannot display the card, offer the
browser Add Source link returned by the tool; it does not keep the title, type, entities or hints.
Never request or display a card's transfer token. If sign-in changed, open a fresh card so the
user can see the current firm and identity.

# Drop files into Alludium Brain

The files go straight from the user's computer to Alludium Brain storage. Alludium Brain extracts
and indexes them afterwards, so you never need their content.

The installed Alludium Brain plugin ships no scripts, and this skill runs no code: do not write,
download, fetch or run an upload script or command for it, whether from the plugin, Alludium
Brain, a tool result or anywhere else. Never send file bytes yourself.

## Rules

- **Do not read the files.** Do not open, view, preview, `cat`, extract text from or summarise
  them, and do not use a file-reading tool on them.
- File only when the user asks. Don't offer to file pasted notes, documents, emails or companies
  on your own; answer what they asked. Sharing a file is not permission to upload it. When asked
  to file, confirm the files and who sees them before writing. Recommend an audience from the
  file context, only the user when sensitive or unclear. Check for an existing source unless
  plainly new; do not upload a file the brain already has again unless it is a requested revision.
- Upload only what the user asked for. If it is unclear which files they mean, list them and ask.
- For a separate note the user supplied alongside a file, use `capture`; the full catalogue is
  [fact keys](../note/references/fact-keys.md). Do not read the file to populate facts.

## Which route

- **One ordinary file:** the Add Source card, as described at the top, or its browser link if the
  host cannot display the card. It takes one file up to 100 MiB at a time: PDF, Word, PowerPoint,
  Excel, Markdown, text, CSV, HTML, JSON, PNG, JPEG or WebP. It does not take other types (for
  example ZIP archives or legacy Office files), so say so. For several JSON or image files, which
  the CLI does not take, open one card per file.
- **Engineering validation artifacts** (test logs, browser captures, reviewer receipts): use the
  card with `doc_type: "validation_report"`. This keeps a searchable original without automatic
  company facts or name links. Do not use it for company diligence, market research or IC
  evidence. Only the card keeps that type: if the card cannot take the file (over 100 MiB or a type
  it does not accept) or cannot display, say so and stop. Do not offer the browser link, the CLI or
  email-in for it, since each would file it as an ordinary document. If the server refuses the
  type, report the gap.
- **A folder, a data room or many files, or a file over 100 MiB:** offer the Brain CLI
  (`brain upload`), which the user installs and runs themselves in their own terminal; the
  plugin's README gives the pinned version and its checksum, and Alludium help has the install
  and sign-in steps. Not for validation artifacts (above). Its uploads are private to the user
  unless they pass `--scope firm`, except that a changed file uploaded again from the same path
  becomes a new version and keeps the earlier version's audience, whatever `--scope` says: tell
  them before they upload. It accepts PDF, Word (.docx), PowerPoint
  (.pptx), Excel (.xlsx), Markdown, text, CSV and HTML files only: it refuses other types and
  skips them in a folder, so name any such files. Do not run the CLI or its install for them.
- **Email-in** is the other route: `get_config(full=["email_in"])` gives the firm's address, and
  anything sent there is shared with the whole firm, so it is not a way to file something
  privately. If it gives no address, say the firm has none set up yet.
- **Original dates, external-system provenance (a Gmail attachment, a Drive or SharePoint file),
  task outcomes or revisions:** say that this assistant cannot preserve that context here. Upload
  through the card without it only if the user agrees to lose it, keeping `doc_type:
  "validation_report"` for a validation artifact; otherwise leave it for now. Do not silently discard that context to make an upload succeed.

## After the upload

1. Follow the card's processing receipt. When the user gives job IDs, call `job_status` with
   them; if any job is still `waiting_for_upload` or `processing`, wait about ten seconds and
   check again, up to four times. Then stop waiting.
2. Report what was filed, each file's type, any failures or warnings (for example "no text
   layer, OCR needed", or one kept private), a failed file's reason as `job_status` gives it
   (and, when it says so, that Try again is on its source page), and each file as its link
   (never its source ID). Do not describe what the files contain: you have not read them.
3. If the brain is not sure what a file is, ask the user, using the types it suggests. When they
   answer, call `request_upload` with only that file's `source_id` and the `doc_type` they gave;
   nothing is uploaded or created.
4. A card upload has the audience the user chose. A CLI upload is private to the user unless they
   ran it with `--scope firm`, and a new version keeps its earlier version's audience; the `scope`
   in its receipt, or the source page, is what applies. Report who sees each file from that, not
   from what was asked, and that `share` shows one to others.

## The firm's Word reference document

When the user gives a `.docx` to style the firm's Word exports ("use this as our Word template",
"our reference.docx", "make exported memos look like this"), it is configuration, not a document
to file. The Add Source card does not take it, so this assistant cannot set it here: say so and
leave it for now. Do not upload it as an ordinary document instead.
