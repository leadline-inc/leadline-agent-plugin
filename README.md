# Leadline Agent Plugin

Connect [Cursor](https://cursor.com), [ChatGPT](https://chatgpt.com), Codex, VS Code Copilot, and other [Agent Plugins](https://agent-plugins.org/compatible-clients) clients to **Leadline** — positions, candidates, workflows, and messaging — with the same playbooks Leadline ships over MCP.

This package is [Agent Plugins](https://agent-plugins.org/) v1.0.0: skills on disk, tools on the hosted MCP server. Licensed under Apache 2.0. See [`LICENSE.md`](LICENSE.md).

## Connect

`mcp.json` already points at production:

`https://rover-api.leadline.io/api/mcp/leadline/mcp`

There are **no API keys in this repo**. After the plugin loads, the client hits that URL, gets a `401` with protected-resource metadata, and starts **OAuth 2.1 + PKCE**. Sign in with your Leadline account and approve access.

If OAuth fails, **skills still load**. You can add the same MCP URL in the client and paste an `llmcp_` key there — never commit a key into this package.

You need an active Leadline subscription. Tool calls run as you; they respect your ATS permissions.

## Install

Marketplace listing is not available while this repository is private. Load the **repository root** (the folder that contains `plugin.json`).

### Cursor

1. Clone this repository.
2. Copy the clone into `~/.cursor/plugins/local/leadline` so `plugin.json` is at that folder’s root. Do not symlink from outside `plugins/local` — Cursor skips those links.
3. Reload the window (Developer: Reload Window).
4. Open **Customize** and confirm Leadline skills and the Leadline MCP server.
5. Complete Sign in when the client prompts.

### Other Agent Plugins clients

Point the client at this directory the same way it loads any Agent Plugin (`plugin.json` at the root). Then complete OAuth when the MCP server asks.

## Other environments (dev / staging / local)

Do **not** edit `mcp.json`. Add a **second** streamable-http MCP server in the client with that environment’s resource URL so OAuth `aud` matches.

Dev:

`https://rover-api-dev.leadline.io/api/mcp/leadline/mcp`

Keep `llmcp_` keys in the client only.

## What you get

| Path | Purpose |
| --- | --- |
| `plugin.json` | Agent Plugins 1.0.0 manifest |
| `mcp.json` | Production streamable-http MCP URL |
| `skills/` | ATS playbooks (positions, candidates, workflows, messaging) |
| `LICENSE.md` | Apache-2.0 |

Tools always come from the live server. Skill files are a snapshot of the playbooks.

## Maintainers

`skills/`, `plugin.json`, and `mcp.json` are generated from [rover-server](https://github.com/leadline-inc/rover-server). Do not edit them here. From `rover-server`:

```bash
pnpm codegen:agent-plugin -- --release
```

Then copy the output into this repository (except keep this README and `LICENSE.md` if you already customized them).
