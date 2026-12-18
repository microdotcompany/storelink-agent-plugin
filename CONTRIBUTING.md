# Contributing

This repo is the Storelink plugin for Claude Code and for Codex/ChatGPT: one skill plus an MCP config pointing at `https://dashboard.store.link/mcp`. The MCP server itself lives in `microdotcompany/storelink-dashboard` (`server/src/modules/mcp/`).

## Layout

| Path                               | Read by                                                                                      |
| ---------------------------------- | -------------------------------------------------------------------------------------------- |
| `.claude-plugin/plugin.json`       | Claude Code and Anthropic's directory                                                        |
| `.claude-plugin/marketplace.json`  | Claude Code (also the ChatGPT desktop app)                                                   |
| `plugin.json`                      | Codex/ChatGPT (portable Agent Plugins manifest, OpenAI fields under `extensions.com.openai`) |
| `.agents/plugins/marketplace.json` | Codex                                                                                        |
| `.mcp.json`                        | Claude Code (`type: http`)                                                                   |
| `mcp.json`                         | Codex/ChatGPT (`type: streamable-http`, CIMD OAuth)                                          |
| `skills/storelink/`                | both                                                                                         |

## Claude directory

Edit the shared README, skill and icon on `main`. The Validate workflow builds and checks the Claude package on each push and pull request. After a successful push to `main`, it publishes the validated files to the generated `claude` branch if the contents changed. Never edit that branch by hand.

In the Claude developer portal, select the `claude` branch and leave the plugin folder blank. The workflow puts the icon at `.claude-plugin/icon.png` and updates the listing path. Only Claude's `.mcp.json` ships there. Keep OpenAI's `mcp.json` with its OAuth settings on `main`.

When adding a file the Claude plugin needs, include it in the build step in [the workflow](.github/workflows/validate.yml).

Keep installation steps and terminal commands in [the connection guide](docs/setup.md). The directory scans even README examples for commands, so the shared README links to the guide on `main`.

## Rules

- No secrets, hooks, commands, agents or `userConfig`. OpenAI's directory rejects them and Claude's chat surfaces ignore them.
- No `.DS_Store` files, symlinks or submodules.
- No `AGENTS.md`, `CLAUDE.md` or other agent instruction files.
- The skill is provider-neutral: write "the assistant", never "Claude" or "ChatGPT". Keep `SKILL.md` under 300 lines.
- The tools describe themselves. The skill teaches workflow and domain (stores, the Product Sheet, live changes, customer emails, plan limits), not tool parameters. When a tool changes in the dashboard repo, check the recipes still match.
- Bump `version` in `.claude-plugin/plugin.json` and `plugin.json`, and `metadata.version` in `SKILL.md`, together. CI checks they match.

## Validate

```
claude plugin validate --strict --profile directory .
```

To try the Codex install without touching your own config:

```
CODEX_HOME=$(mktemp -d) sh -c 'codex plugin marketplace add . && codex plugin add storelink@storelink && codex mcp list'
```

Codex CLI 0.177.4 and 0.179.0 install the skill but skip the server when its entry contains `extensions`. Keep the OAuth block for [ChatGPT submissions](https://developers.openai.com/plugins/build/plugins#configure-mcp-authentication). The [Codex setup](docs/setup.md#codex) covers adding the server separately.
