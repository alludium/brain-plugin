# Alludium Brain

Install the plugin from this marketplace, or download [brain.zip](downloads/brain.zip)
for manual import. The marketplace also lists `alludium-brain-firm-skills`, a small add-on for
Claude Code that runs and reviews the skills a firm writes for itself; install it alongside.
brain.zip contains both Claude and OpenAI manifests, skills and the hosted MCP connection.
Sign in with your own work account after installation.

In Codex, run `codex plugin marketplace add alludium/brain-plugin`, then install
**Alludium Brain** from that marketplace in the plugin browser and start a new chat.
Marketplace approval is not required for this private distribution route.

## CLI 0.32.234

Download [alludium_brain_cli-0.32.234-py3-none-any.whl](downloads/alludium_brain_cli-0.32.234-py3-none-any.whl), then run:

```sh
uv tool install ./alludium_brain_cli-0.32.234-py3-none-any.whl
brain login
brain tools
```

Python 3.12+ and an OS keyring are required; uv can install Python. Upgrade by downloading the
new wheel and running the same command with `--upgrade`.
[CLI source and usage guide](downloads/alludium_brain_cli-0.32.234.tar.gz) · [SHA-256 checksums](downloads/SHA256SUMS)

The CLI calls the same MCP tools as your AI, without a model in the transfer path. Folder uploads
are private by default and additive: changed files become additional snapshots, not replacements.
Use `brain upload /path/to/vault --namespace research-vault --dry-run` to preview the selection.
[Detailed help](https://app.alludium.ai/help/feed/cli.md)
