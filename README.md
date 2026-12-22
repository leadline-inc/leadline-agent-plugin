# Leadline Agent Plugin

Connect [ChatGPT](https://chatgpt.com), [Grok Bot](https://grok.com), [Hermes Agent](https://hermesagent.com), [OpenClaw](https://openclaw.ai), and other [Agent Plugins](https://agent-plugins.org/compatible-clients) clients to **Leadline** - positions, candidates, workflows, and messaging - with the same playbooks Leadline ships over MCP.

This package is [Agent Plugins](https://agent-plugins.org/) v1.0.0: skills on disk, tools on the hosted MCP server. Licensed under Apache 2.0. See [`LICENSE.md`](LICENSE.md).

## Connect

`mcp.json` points at production:

`https://rover-api.leadline.io/api/mcp/leadline/mcp`

When the plugin loads, the client calls that URL. The server responds with `401` and protected-resource metadata. The client then starts **OAuth 2.1 Authorization Code + PKCE**. Sign in with your Leadline account and approve access. Tool calls run as you and respect your ATS permissions.

You need an active Leadline subscription.

## Install

Load the **repository root** - the folder that contains `plugin.json` - from [github.com/leadline-inc/leadline-agent-plugin](https://github.com/leadline-inc/leadline-agent-plugin). Each client has its own install UI; follow that client's setup instructions on [Compatible clients](https://agent-plugins.org/compatible-clients). After the plugin loads, complete Leadline sign-in when the client starts OAuth.

### ChatGPT

In ChatGPT, add this repository as an Agent Plugin (`plugin.json` at the root). Follow [ChatGPT & Codex](https://agent-plugins.org/compatible-clients) setup instructions, then complete Leadline sign-in.

### Grok Bot

In Grok Bot, add this repository as an Agent Plugin (`plugin.json` at the root). Follow [Grok Bot](https://agent-plugins.org/compatible-clients) setup instructions, then complete Leadline sign-in.

### Hermes Agent

In Hermes Agent, add this repository as an Agent Plugin (`plugin.json` at the root). Follow [Hermes Agent](https://agent-plugins.org/compatible-clients) setup instructions, then complete Leadline sign-in.

### OpenClaw

In OpenClaw, add this repository as an Agent Plugin (`plugin.json` at the root). Follow [OpenClaw](https://agent-plugins.org/compatible-clients) setup instructions, then complete Leadline sign-in.

### Other clients

Cursor, VS Code, GitHub Copilot, and the rest of the [compatible clients](https://agent-plugins.org/compatible-clients) list load the same package. Point the client at this directory (`plugin.json` at the root) and complete OAuth when the MCP server asks.

## What you get

| Path | Purpose |
| --- | --- |
| `plugin.json` | Agent Plugins 1.0.0 manifest |
| `mcp.json` | Production streamable-http MCP URL |
| `skills/` | ATS playbooks (positions, candidates, workflows, messaging) |
| `LICENSE.md` | Apache-2.0 |

Tools always come from the live server. Skill files are a snapshot of the playbooks.

## Maintainers

`skills/`, `plugin.json`, and `mcp.json` are generated from the Leadline MCP skill catalog. Do not edit them in this repository.
