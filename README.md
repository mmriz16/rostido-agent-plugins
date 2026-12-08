# Rostido for AI agents

Plugins, extensions and skills that connect AI agents to [Rostido](https://rostido.com), the social media scheduler. Schedule and publish posts, reply to comments and DMs, run Comment → DM rules and read analytics across Instagram, Facebook, TikTok, YouTube, X, LinkedIn, Threads, Bluesky, Mastodon and more.

Everything here points at one remote MCP server:

```
https://rostido.com/api/mcp
```

It uses streamable HTTP and OAuth sign-in with your Rostido account (no API key). MCP access needs the Rostido **Pro** plan. Full docs: https://rostido.com/docs/mcp

## Install

**Google Antigravity** (app, IDE or CLI): install "Rostido" from the Antigravity Marketplace, or

```
agy plugin install https://github.com/mmriz16/rostido-agent-plugins
```

Then sign in to Rostido when Antigravity opens the OAuth page.

**Gemini CLI** (organizations on Gemini Code Assist only; Google retired it for individual accounts on 18 June 2026)

```
gemini extensions install https://github.com/mmriz16/rostido-agent-plugins
```

**Cursor**: install "Rostido" from the Cursor Marketplace, or add `mcp.json` to your Cursor MCP settings.

**Hermes Agent**: the `hermes/` folder is a Hermes plugin package (submitted to the Hermes plugin catalog). Or set it up by hand:

```
hermes mcp add rostido --url https://rostido.com/api/mcp --auth oauth
hermes mcp login rostido
hermes skills tap add mmriz16/rostido-agent-plugins
```

**OpenClaw**

```
openclaw mcp set rostido '{"url":"https://rostido.com/api/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login rostido
clawhub install rostido
```

**Claude, ChatGPT, Codex, VS Code and others**: see https://rostido.com/docs/mcp

## Contents

| Path | For |
|---|---|
| `.antigravity-plugin/plugin.json`, `mcp_config.json`, `assets/logo.png` | Google Antigravity plugin |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension |
| `.cursor-plugin/plugin.json`, `mcp.json`, `assets/logo.png` | Cursor plugin |
| `hermes/` | Hermes Agent plugin (plugin.json + mcp.json + skill) |
| `skills/rostido/SKILL.md` | Agent skill (Hermes, OpenClaw/ClawHub, any SKILL.md client) |

## Support

support@rostido.com · [Privacy](https://rostido.com/privacy) · [Terms](https://rostido.com/terms)
