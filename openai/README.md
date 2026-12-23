# ValorBrain for ChatGPT and Codex

The package for the directory that ChatGPT and Codex share. It is separate from the plugin at the root of this repository because the server answers this host with a different set of tools: an entry is prepared, shown to the user and only then saved, and work items are resumed by reference.

| File | What it is |
|---|---|
| `plugin.json` | Listing, review cases and release notes, in the [Agent Plugins format](https://developers.openai.com/plugins/deploy/submission) |
| `mcp.json` | The server and its OAuth settings |
| `skills/valorbrain-memory` | How to answer from memory, resume work and save |

Build the ZIP from this folder:

```bash
cd openai && zip -r ../valorbrain-openai-1.0.0.zip plugin.json mcp.json skills assets
```

To try the same tools in Codex before the listing is out:

```bash
codex mcp add valorbrain --url "https://mcpbrain.valor.digital/mcp?profile=chatgpt"
```
