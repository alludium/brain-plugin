---
name: drop
description: Do not offer to file on your own. Upload files (pitch decks, data-room documents, memos, spreadsheets) to the firm's Alludium Brain without reading them. Use when the user attaches or points to files and says to drop, file, add or upload them to the brain, for example "drop this deck into the brain" or "file the Acme data room". Also uploads the firm's Word reference document (reference.docx) that styles Word exports.
---

For a user choosing a local file in chat, call `request_upload(interactive=true)` first. If the
user said what the file is, add only `title`, `doc_type` (e.g. `pitch_deck`), `entities` (the
company it is about) or `hints`; the card files the chosen file with them. Pass no other field
with the picker: it is refused. The Add Source card shows their signed-in firm and name, lets
them choose Only me or Whole firm, and transfers the original directly from their computer. It
does not need a code sandbox or a desktop extension. The card follows processing and offers View
source. Do not report a completed upload until processing is done. If the host cannot display the
card, offer the browser Add Source link returned by the tool; it does not keep the title, type,
entities or hints. For task outcomes, revisions, original dates or provenance from another
system, use the script flow below when its helper is available, so that context is preserved;
do not silently replace it with an ordinary picker upload (see "Without the helper" below). Never
request or display a card's transfer token. If sign-in changed, open a fresh card so the user can see the current firm and identity.


# Drop files into Alludium Brain

The files go straight from this machine or sandbox to Alludium Brain storage through upload URLs.
Alludium Brain extracts and indexes them afterwards, so you never need their content.

Never paste file contents into the conversation. After `request_upload`, the helper PUTs bytes to
each exact `upload_url` with every `upload_headers` value, then `job_status` reports processing.
For a separate note the user supplied alongside a file, the full catalogue is
[fact keys](../note/references/fact-keys.md). Do not read the file to populate facts.

## Rules

- **Do not read the files.** Do not open, view, preview, `cat`, extract text from or summarise
  them, and do not use a file-reading tool on them. Work only with the script's output: names,
  types, sizes and hashes.
- File only when the user asks. Don't offer to file pasted notes, documents, emails or companies on your own; answer what they asked.
  Sharing a file is not permission to upload it. When asked
  to file, confirm the files and who sees them before writing. Recommend an audience from the
  file context, only the user when sensitive or unclear. Check for an existing source unless
  plainly new; do not upload a file the brain already has again unless it is a requested revision.
- Upload only what the user asked for. If it is unclear which files they mean, list them and ask.
- **Source IDs.** If a file came from another system (a Gmail attachment, a Drive or SharePoint
  file), pass that system's `system`, `external_id` and `url` to `request_upload`: `gdrive` for a
  Google Drive file, `sharepoint_file` for SharePoint or OneDrive, `gmail` for an attachment.
  Never pass `google_drive` or `sharepoint`: those belong to drives the firm connects to the brain
  and are refused. Files attached to this chat or on local disk have none; leave them out. Never
  invent them.
- **Original dates.** When the source system provides the file's date, pass it as `occurred_at`
  on that file (an ISO timestamp with its timezone). Use the provider's documented original-file
  timestamp; the CRM import reference gives its field mapping. Never guess from names or contents.
  Leave it out when unknown; never use the download time or local file modification time.
  The brain keeps its import time separately. A repeated upload keeps the stored date and warns
  if the supplied date differs; report that warning rather than claiming the date was corrected.
- Do not print upload URLs back to the user.

## Where the helper is

The steps below use the helper `scripts/upload.py`, which uses only the Python standard library.

**When Alludium Brain's MCP server supplied it.** You have the helper when Brain served this skill
(`core:drop`) together with it, by any of these routes: the `skills` tool result includes its
source or lists `scripts/upload.py` with a `load_ref` you read with `skills`; the skill's resource
`skill://core/drop/scripts/upload.py` sits beside this SKILL.md; or a `configure` result includes it
inline. If this host can run Python, save that exact source to a temporary file and use its
absolute path as `<helper path>` in the commands below.

**Without the helper.** The installed Alludium Brain plugin ships no scripts. When this skill came
from the installed plugin with no helper beside it, there is no helper: do not look for it, fetch
it from Alludium Brain or anywhere else, download it or write a replacement. When this host
cannot run Python, you cannot run a helper Brain supplied either. In both cases skip the steps,
the reference-document section and the fallback below. Instead:

- **One ordinary file:** use the Add Source card (`request_upload(interactive=true)`) as described
  at the top, or its browser link if the host cannot display the card. It takes one file up to
  25 MiB at a time.
- **A folder, a data room or many files, or a file over 25 MiB:** offer the Brain CLI
  (`brain upload`), which the user installs and runs themselves; its uploads are private by default.
  It accepts PDF, Word (.docx), PowerPoint (.pptx), Excel (.xlsx), Markdown, text, CSV and HTML
  files only: it refuses other types and skips them in a folder, so name any such files. Use the
  Add Source card for each JSON, PNG, JPEG or WebP file up to 25 MiB; the card does not take other
  types (for example ZIP archives or legacy Office files), so say so. Email-in is the other route:
  `get_config(full=["email_in"])` gives the firm's address, and anything sent there is shared with
  the whole firm.
- **Original dates, external-system provenance, task outcomes, revisions or the firm's Word
  reference document:** say that this assistant cannot preserve that context here. Offer an
  ordinary upload without it only if the user agrees to lose it; otherwise leave it for now. Do not
  silently discard that context to make an upload succeed.

## Steps

1. If the user did not give paths, list the attached files (names and sizes only):

   ```bash
   python3 "<helper path>" --list
   ```

   Pass a directory to look elsewhere: `--list /path/to/dir`.
2. Hash and type the files (a file or a directory; prints one JSON line per file):

   ```bash
   python3 "<helper path>" --prepare <file or directory> ...
   ```

   JSON evidence files must be valid UTF-8 JSON; their saved text and original bytes are preserved.
   For an interactive HTML report, upload its machine-readable evidence JSON as well: script-created
   report content may not appear in extracted text. HTML previews disable uploaded scripts; native disclosures and trusted report links remain available.
   Still PNG, JPEG and WebP images are supported (up to 20 megapixels); animated images are not.
   Tell the user about any `SKIP` lines (unsupported types such as zip files or legacy Office files).
3. Call the Alludium Brain connector's `request_upload` once, with `files`: one entry per file,
   with `filename`, `content_type` and `sha256` copied exactly from its line (up to 50 files a
   call). Add `entities` to an entry if the user said who that file is about. Resolve all the
   names first in one `search` call with `query: ""` and `queries` (one `{"name": …}` row per
   company), then pass `{"type": "organization", "name": "<exact name>", "id": "<org_…>"}`.
   These upload entities describe the file's subjects. Do not add email participant roles or
   invent attendees to make an upload qualify as an email or meeting; actual email/meeting
   participant assertions belong on the corresponding `capture` call with recorded identifiers.
   Add `doc_type` to an entry when the user said what the file is ("Acme's board pack" →
   `board_pack`, "the financial model" → `financials`; at a venture firm, "our LPA" → `lpa`,
   "the IC charter" → `investment_process`, "Acme's term sheet" → `term_sheet`), and `hints` with
   the folder path when the files come from a folder. Otherwise the brain works out the type. The
   types come from the firm's packs: if a type is refused, the error lists the firm's types; pick
   the one that fits, or leave `doc_type` out.
   For engineering validation artifacts (test logs, browser captures, reviewer receipts), explicitly
   use `doc_type: "validation_report"`. This preserves searchable originals without automatic
   company facts or name links. Do not use it for company diligence, market research or IC evidence.
   If the deployed server refuses this type, report the compatibility gap; do not silently omit it.
   Relabelling an existing report retains earlier facts and links: disclose the returned warning.
   When the user says a file is a new version of one already in the brain ("the revised Acme
   memo", "v3 of the LP letter"), find the earlier one (`search`), confirm it in one line, and add
   `revision_of: "<src_…>"` to that entry: the earlier version's comments follow to the new one.
   A Word file's own comments (and replies, and done) come in as comments on it, under their Word
   authors' names; say so in your report when the user mentions them.
   Add `scope: "private"` (for the whole call) if the user asked. Sharing is available on request
   (`share` with each source ID and the confirmed scope). When the user names who should see them, pass `scope: "people"` with
   `people`, or `scope: "group"` with `group`. Without
   a scope, fund documents (LPA, side letter, subscription booklet, administrator's statement)
   stay private to the user, and every file is private until the brain has read what it is; tell
   them, and that `share` shows one to the firm. Each upload in the
   result has an `upload_url`, `upload_headers` and a `job_id`; if it says no upload is needed,
   the brain already has that file. If your host exposes only text, read the JSON transfer plan
   in that text: it contains the same exact URLs, headers and job IDs as the structured result.
   Never reconstruct a signed URL or replace it with the field name `upload_url`.
4. Check that this machine can reach the upload host, using any one `upload_url`:

   ```bash
   python3 "<helper path>" --check "<upload_url>"
   ```

   If it prints `EGRESS FAIL`, stop and offer the fallback (below), quoting the `EGRESS FAIL`
   line.
5. Write the upload plan to a file named `vcbrain-upload-plan.json`, in a scratch or temporary
   directory if you have one, else the working directory. Use your file-writing tool, not a
   shell heredoc (Claude Code's shell check rejects JSON heredocs). One entry per file that
   needs uploading:

   ```json
   [{"path": "<path from step 2>", "upload_url": "<upload_url>", "upload_headers": {"Content-Type": "<type>"}}]
   ```

   Then upload them all in one call. The script deletes the plan when it finishes:

   ```bash
   python3 "<helper path>" --put <path to vcbrain-upload-plan.json>
   ```

   Copy each `upload_url` exactly; they are signed and expire after about 15 minutes. If the
   script reports `FAIL … expired` or `storage refused the upload`, call `request_upload` again for
   those files: it reuses the same documents and jobs with fresh URLs. If it reports `headers differ`,
   a fresh URL would fail the same way: rewrite those files' plan entries with the exact
   `upload_headers` from the result (every header, same values) and run `--put` again once. If it reports `try again
   once` (a 5xx or a timeout), run `--put` again once for those files with a fresh plan; if they
   fail again, report the `FAIL` line and offer the fallback options without saying the sandbox
   blocks storage. If files fail because the host cannot be reached or a proxy or network refused
   it, offer the fallback for those files, quoting one `FAIL` line.
6. Call `job_status` with the job IDs. If any job is still `waiting_for_upload` or
   `processing`, wait about ten seconds and check again, up to four times. Then stop waiting.
7. Report, from the script's summary and `job_status`: how many files were uploaded, which jobs
   are done, each file's type (its `Type:` line), any failures or warnings (for example "no
   text layer, OCR needed", or one kept private), a failed file's reason as `job_status` gives
   it (and, when it says so, that Try again is on its source page), and each file as its link from `job_status`
   (never its source ID). Do not describe what the
   files contain: you have not read them.
8. If a job's `Type:` line says the brain is not sure, ask the user what that file is, using the
   types it suggests. When they answer, call `request_upload` with only that file's `source_id`
   and the `doc_type` they gave; nothing is uploaded or created.

## The firm's Word reference document

When the user gives a `.docx` to style the firm's Word exports ("use this as our Word template",
"our reference.docx", "make exported memos look like this"), it is configuration, not a document
to file: its styles, page setup, header, footer and logo dress every draft exported to Word. Do
steps 1 and 2 for that one file, then call `request_upload` with `asset: "reference_docx"` and
the single-file fields (`filename`, `content_type`, `sha256`), no `files`, scope or entities. It
replaces the firm's current one for everyone, so say so first. If the result has an
`upload_url`, do steps 4 and 5 for it; there is no job to follow. Report that exports now use it.

## Fallback when the upload cannot get through

This section follows a helper run (`EGRESS FAIL` or `FAIL`). This sandbox cannot reach Alludium Brain's storage, so the files never left. Offer these options in order:

1. **Add Source in chat.** For an ordinary upload (the result includes `browser_upload_url`),
   call `request_upload(interactive=true)` and ask the user to select the original. The card
   transfers from their computer, without the sandbox. Follow its processing receipt, not
   the earlier untransferred job. If the card is unavailable, offer `browser_upload_url`.
   The user signs in to the same firm, selects the original file and explicitly chooses its
   audience. It supports one ordinary document at a time, up to 25 MiB. Follow the browser's
   receipt/source afterwards, not the earlier job that never received bytes. This page does
   not preserve original dates, task-outcome links, external-system provenance or reference-document settings;
   do not substitute it for those operations. Never describe the file as uploaded until the
   browser confirms receipt, or as indexed until processing finishes.
2. **Email them in.** Call `get_config(full=["email_in"])`. If `email_in.address` is set, tell
   the user they can send or forward the files as attachments from their own firm address to
   it (to file them under a company, the `+<deal-name>` form it shows). Say that anything sent
   there is shared with the whole firm, so it is not a way to file something privately. If
   `get_config` gives no address, say the firm has none set up yet and go to 3. Skip this option
   for imports carrying original dates or external-system provenance: email-in cannot preserve
   that metadata. Resolve the transfer restriction and retry the original upload instead.
3. **Allow the upload host, where supported.** On Team/Enterprise an org owner can allow the host from the `EGRESS FAIL` or `FAIL`
   line under Organization settings → Capabilities → Code execution → network egress. Then run
   the drop again. The personal-plan package-manager toggle alone does not promise access to this host.
   In Claude Code, the sandbox's own network allowlist decides: the user can add the host from the
   `FAIL` line to the sandbox's allowed domains, or run the `--put` command themselves outside the
   sandbox. Do not turn the sandbox off yourself.

The browser page and the Add Source card take one file up to 25 MiB. For a larger file, go straight
to 2 or 3 and say why.

The jobs from `request_upload` wait for the files for about an hour, then fail; nothing else
needs undoing.
