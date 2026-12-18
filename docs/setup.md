# Connect Storelink

Choose your app below and sign in with your Storelink account.

## Claude and Cowork

In [your plugins](https://claude.ai/customize/plugins/yours), choose **Add → Add marketplace** and enter `https://github.com/microdotcompany/storelink-agent-plugin`. Install Storelink, open it and sign in under **Connectors**. A team owner may need to add the connector first.

## Claude Code

```text
/plugin marketplace add microdotcompany/storelink-agent-plugin
/plugin install storelink@storelink
```

Run `/mcp`, choose **storelink** and sign in.

## ChatGPT

Connect Storelink from the app directory or use the [custom connector](#connector-only). Sign in with your Storelink account.

## Codex

```sh
codex plugin marketplace add microdotcompany/storelink-agent-plugin
codex plugin add storelink@storelink
codex mcp list
```

If `storelink` is missing from the list, run the Codex setup below. Otherwise, run `codex mcp login storelink`.

## Connector only

To use the tools without the skill, add `https://dashboard.store.link/mcp` as a custom connector and sign in.

**Claude Code** — sign in through `/mcp` after adding the server.

```sh
claude mcp add --transport http storelink https://dashboard.store.link/mcp
```

**Codex**

```sh
codex mcp add storelink --url https://dashboard.store.link/mcp
codex mcp login storelink
```
