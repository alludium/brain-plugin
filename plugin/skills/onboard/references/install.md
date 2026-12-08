# Connect Alludium Brain

The default setup is the remote MCP connection at https://app.alludium.ai/mcp with OAuth. The plugin bundles core
operating skills and their reference files. MCP-only clients can read the same core reference from Brain without a separate skills
installation. In Claude, the firm's own skills run through the Alludium Brain firm skills add-on (`alludium-brain-firm-skills`). Reuse an existing working
connection to this address, including a plugin connection; do not add duplicates or silently
change environments.

## Claude Web, Desktop and Cowork

Customize → Connectors → Add custom connector: name Alludium, URL https://app.alludium.ai/mcp, detected
OAuth settings, Connect. On Team or Enterprise an Owner or authorized administrator first adds
it under Organization settings → Connectors → Add → Custom → Web. Every member signs in with
their own account. Remote connectors connect from Anthropic's cloud, including in Desktop:
a loopback or private-network server is not reachable directly.

## Claude Code

Reuse an existing connection, including a synced one. Otherwise add
`claude mcp add --transport http --scope user alludium-brain https://app.alludium.ai/mcp` and let the user
authenticate through `/mcp`. Preserve other configuration.

## ChatGPT Web and desktop

Plugins → Add → Add custom MCP server. Name Alludium Brain, URL https://app.alludium.ai/mcp, OAuth. The user
reviews the warning, selects Create as a plugin, installs it when prompted and signs in.
This is a custom MCP connection, not a ZIP upload. Organization permissions can require an admin.
Respect Desktop only labels on imported packages; they are not the default web route.

## Codex desktop, CLI and IDE

Settings → MCP servers → Add server: Streamable HTTP, URL https://app.alludium.ai/mcp. Save, restart when
prompted and Authenticate. Or `codex mcp add alludium-brain --url https://app.alludium.ai/mcp`, then
`codex mcp login alludium-brain`. Explain the settings change first and preserve other entries.
These local Codex surfaces share configuration on the same host.

## Hermes and other assistants

Use the host's remote MCP settings and OAuth. In Hermes, merge the alludium-brain entry with
`url: "https://app.alludium.ai/mcp"` and `auth: oauth` into the active profile, then run
`hermes mcp login alludium-brain` in that profile. Keep the gateway in the same profile. Never
copy tokens from another host or paste credentials into Discord. For Discord trials use a private
DM/test server restricted to the user; channel readers can still see replies.

## Verify before onboarding

Let the user sign in; never claim success from a download or a sign-in page alone. Start a fresh
session if tools are missing. Read `get_config(account={})` and verify person, workspace and the
intended endpoint. Keep the returned workspace_context on subsequent calls. `skills()` lists firm
skills by name; the connector lists its reference names. Connection readiness is available with
`get_config(full=["connections"])`; use the onboard skill for onboarding.
`get_config(onboarding=true)` reports the live state and permissions. Do not file, import or share during a connection check.

Other services such as calendar, mail and meeting tools need their own connections. The Brain CLI
for bulk imports has its own installation and sign-in, which the user does themselves in their own
terminal: https://app.alludium.ai/help/feed/cli.md. Do not install or run it for them. Tell them to sign in with
`brain --server https://app.alludium.ai/mcp login` and to pass that same `--server https://app.alludium.ai/mcp` on their later CLI
commands, including imports. Never silently substitute the default hosted server for this environment.

## Optional plugin

For native skill discovery, the package remains available at https://github.com/alludium/brain-plugin.
Marketplace source: alludium/brain-plugin. Plugins are optional distribution;
public approval is distinct from custom installation. A working plugin connection should be reused.
