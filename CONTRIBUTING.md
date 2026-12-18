# Contributing

This repo is the Store.link plugin for Claude Code and for Codex/ChatGPT: one skill plus an MCP config pointing at `https://dashboard.store.link/mcp`. The MCP server itself lives in `microdotcompany/storelink-dashboard` (`server/src/modules/mcp/`).

## Layout

| Path                               | Read by                                                                                      |
| ---------------------------------- | -------------------------------------------------------------------------------------------- |
| `.claude-plugin/plugin.json`       | Claude Code and Anthropic's directory                                                        |
| `.claude-plugin/marketplace.json`  | Claude Code (also the ChatGPT desktop app)                                                   |
| `plugin.json`                      | Codex/ChatGPT (portable Agent Plugins manifest, OpenAI fields under `extensions.com.openai`) |
| `.agents/plugins/marketplace.json` | Codex                                                                                        |
| `.mcp.json`                        | Claude Code (`type: http`)                                                                   |
| `mcp.json`                         | Codex/ChatGPT (`type: streamable-http`)                                                      |
| `skills/storelink/`                | both                                                                                         |

## Rules

- No secrets, hooks, commands, agents or `userConfig`. OpenAI's directory rejects them and Claude's chat surfaces ignore them.
- No `.DS_Store` files, symlinks or submodules.
- `mcp.json` holds only `type` and `url`. The Claude directory refuses an MCP list with `oauth` in it, and Codex skips a server that has the `com.openai` auth block. The server advertises its OAuth setup itself.
- The only image is Claude's icon, named only by `.claude-plugin/plugin.json`. The Claude directory refuses a new plugin with any other image or font, or with other text (the Codex manifest, docs, scripts) that names an image. So the Codex manifest has no `logo` or `composerIcon`; give OpenAI the logo in its submission form. After the plugin is live, every image must stay exactly as it is.
- No `AGENTS.md`, `CLAUDE.md` or other agent instruction files. The directory ships the whole repo as the plugin and refuses any file an agent may take as instructions, which is why these notes live here.
- The skill is provider-neutral: write "the assistant", never "Claude" or "ChatGPT". Keep `SKILL.md` under 300 lines.
- The tools describe themselves. The skill teaches workflow and domain (stores, the Product Sheet, live changes, customer emails, plan limits), not tool parameters. When a tool changes in the dashboard repo, check the recipes still match.
- Bump `version` in `.claude-plugin/plugin.json` and `plugin.json`, and `metadata.version` in `SKILL.md`, together. CI checks they match.

## Validate

```
claude plugin validate --strict .
```

To try the Codex install without touching your own config:

```
CODEX_HOME=$(mktemp -d) sh -c 'codex plugin marketplace add . && codex plugin add storelink@storelink && codex mcp list'
```
