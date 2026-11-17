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
- Prepares IC material in your firm's house style

Every answer cites its sources, so you can open the note, email or document a fact came from.

## Install

Add it from the Claude directory, or in Claude Code:

```
/plugin marketplace add alludium/brain-plugin
/plugin install brain@alludium-brain
```

You need an Alludium account for your firm. After installing, sign in with your work account
when Claude asks you to connect Alludium.

## What it sends and fetches

- The skills call one remote MCP server, Alludium's own, over HTTPS. You sign in with OAuth;
  the plugin holds no passwords or keys.
- What you ask Alludium to capture is sent to Alludium and stored for your firm, visible
  only to the audience you choose: only you, named colleagues, a group, or the whole firm.
- The `drop` skill uploads files you choose to your firm's Alludium, using a small
  standard-library Python script in the plugin.
- The import and meeting skills read from other connectors you have already added to Claude,
  such as your CRM, calendar or meeting notes, only when you ask them to.
- Nothing is sent anywhere else.

## Privacy

Alludium's privacy policy: https://www.alludium.ai/privacy

## Support

Help: https://app.alludium.ai/help · Email: support@alludium.ai

## Licence

Apache License 2.0. See `LICENSE`.
