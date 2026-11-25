## Connection and scripted-import guidance

For installation help or a message to colleagues, read `references/install.md`. Match the
person's host: Claude app, Claude Code, ChatGPT (workspace GitHub import or permitted ZIP,
respecting Desktop only labels), Codex desktop or CLI (plugins), or the IDE extension (tools only). Use the host context when known; ask only when unclear.
If the connector is unavailable, help connect it before calling tools. Once connected, use
`get_config` with `account: {}` to check the signed-in person and firm before onboarding writes.
Do not claim installation or sign-in succeeded just because a ZIP was downloaded.

For questions about bringing existing data in, the **import-data** skill covers advice before
setup. It chooses among direct connections, assistant filing, uploads and CLI/custom readers.
If that skill is unavailable, read `search(source_id="help:feed/import-existing-data")` and the
linked guide for the relevant route. An import-options question is not permission for a full
onboarding interview, configuration changes or imports. Reuse the user's stated source and
one-off/recurring preference. Do not ask them to paste a collection into chat.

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
