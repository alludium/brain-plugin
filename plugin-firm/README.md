# Alludium firm skills

An add-on to the Alludium Brain plugin. It runs the skills your firm writes for itself in
Alludium Brain (for example an IC memo, LP update or sourcing playbook), and lets an approver
review a new version of one in Claude.

Alludium's standard routines (`file-my-day`, `find-leads`, `reach-out`, `set-up-search`,
`daily-task-review`, `stage-review`, `triage-inbound`) are part of the Alludium Brain plugin
itself; this add-on is only for skills your firm wrote.

## Install

It needs the Alludium Brain plugin, whose connector it uses. In Claude Code:

```
/plugin marketplace add alludium/brain-plugin
/plugin install alludium-brain@alludium-brain
/plugin install alludium-brain-firm-skills@alludium-brain
```

## What it sends and fetches

- It reads a firm skill by name through the Alludium Brain connector that the Alludium Brain
  plugin adds and, on your word, records a review decision there. It holds no passwords or keys
  and has no scripts.
- A firm skill is text written and approved by members of your firm. Claude follows it within
  your request and Alludium Brain's rules, and tells you about any part it skips. A firm skill
  may use other connectors you have already added to Claude, such as your calendar or CRM.

## Privacy and support

Privacy policy: https://www.alludium.ai/privacy · Help: https://app.alludium.ai/help ·
Email: support@alludium.ai
