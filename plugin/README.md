# Alludium

Alludium is your venture firm's shared memory, used from Claude. This plugin adds skills
for feeding the firm's memory and asking it questions, and connects Claude to Alludium's own
server at `https://app.alludium.ai/mcp`.
Inside the product and its help pages it is called Alludium Brain.

## What it does

- Briefs you on a company, founder or investor before a meeting, from everything the firm holds
- Checks whether the firm has seen a company before, and who met it
- Captures notes, meetings, decks, spreadsheets and fund documents into the firm's memory
- Logs decisions and moves deals through your firm's own process
- Tracks follow-ups and tasks you ask colleagues for, or that colleagues ask of you
- Shows what changed since you last looked

The plugin bundles these core skills: `brief`, `capture-meeting`, `drop`, `get-help`,
`import-data`, `import-from-crm`, `invite-colleague`, `log-decision`, `note`, `onboard`,
`playbook`, `prepare-meeting`, `profile`, `seen-before`, `tasks` and `whats-new`, and Alludium's
standard routines: `file-my-day`, `find-leads`, `reach-out`, `set-up-search`,
`daily-task-review`, `stage-review` and `triage-inbound`. Meeting prep adapts to your role.

## Your firm's own skills

Skills your firm writes for itself in Alludium Brain (VC firms start with `ic-prep`, `lp-update`
and others) run in Alludium Brain's web chat. This plugin lists them, helps you write and propose
one, and records approvals, but never loads or runs one. To run or review them in Claude Code,
also install the add-on from the same marketplace:
`/plugin install alludium-brain-firm-skills@alludium-brain`. In Codex, ChatGPT or another
assistant using the downloadable `brain.zip`, there is no add-on: ask for a firm skill by name and
the Alludium Brain connector reads it.

Every answer cites its sources, so you can open the note, email or document a fact came from.

## Install

Add it from the Claude directory, or in Claude Code:

```
/plugin marketplace add alludium/brain-plugin
/plugin install alludium-brain@alludium-brain
```

You need an Alludium account for your firm. After installing, sign in with your work account
when Claude asks you to connect Alludium.

If you already installed `brain`, reinstall once:

```
/plugin marketplace update alludium-brain
/plugin uninstall brain@alludium-brain
/plugin install alludium-brain@alludium-brain
```

The connector address stays the same. Sign in when asked, keeping one connection to that address.

## What it sends and fetches

- The skills call one remote MCP server, Alludium's own, over HTTPS. You sign in with OAuth;
  the plugin holds no passwords or keys.
- Core skill instructions ship in this plugin. MCP-only clients use the same connector URL
  and can read the core skills as reference.
- What you ask Alludium to capture is sent to Alludium and stored for your firm, visible
  only to the audience you choose: only you, named colleagues, a group, or the whole firm.
- The `drop` skill uploads files you choose through Alludium's Add Source card, which sends them
  straight from your computer to your firm's Alludium. The plugin contains no scripts and never
  downloads or runs code.
- The import and meeting skills read from other connectors you have already added to Claude,
  such as your CRM, calendar or meeting notes, only when you ask them to.
- Nothing is sent anywhere else.

## Command-line tool (optional)

Folder and bulk imports use the separate Brain CLI, which you install and run yourself; the
plugin does not install or run it. This release pins CLI 0.32.234:

- File: `alludium_brain_cli-0.32.234-py3-none-any.whl`, from https://github.com/alludium/brain-plugin/tree/main/downloads
- SHA-256: `91dcb74c5facc65021538ee2e9a55d85803f10d597dfa348c2c040c0a5f11c3e`

Check the file before installing (`shasum -a 256 alludium_brain_cli-0.32.234-py3-none-any.whl`), then run
`uv tool install ./alludium_brain_cli-0.32.234-py3-none-any.whl` and `brain login`. Help: https://app.alludium.ai/help/feed/cli.md

## Privacy

Alludium's privacy policy: https://www.alludium.ai/privacy

## Support

Help: https://app.alludium.ai/help · Email: support@alludium.ai

## Licence

Apache License 2.0. See `LICENSE`.
