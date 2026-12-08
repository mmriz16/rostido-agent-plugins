# Rostido for Hermes Agent

Schedule and publish social media posts, answer comments and DMs, run Comment → DM rules and read analytics from Hermes, through Rostido's hosted MCP server (`https://rostido.com/api/mcp`, Streamable HTTP).

Agent Plugins v1 package: `plugin.json` + `mcp.json` + `skills/rostido`. Configuration only, no local code.

## Install

```sh
hermes plugins install rostido
hermes plugins enable rostido
hermes mcp add rostido --url https://rostido.com/api/mcp --auth oauth
```

The last command opens the browser to sign in with your Rostido account (OAuth, no API key). MCP access needs the Rostido **Pro** plan. Sign out with `hermes mcp logout rostido`.

## What it can do

| Need | Tools |
|---|---|
| Connected accounts | `list_accounts` |
| Draft, schedule or publish | `create_post`, `list_posts`, `update_post`, `delete_post` |
| TikTok and YouTube options | `get_tiktok_creator_info`, `list_youtube_playlists`, `create_youtube_playlist` |
| Comments | `sync_comments`, `list_comments`, `reply_to_comment`, `hide_comment`, `mark_comments_read` |
| Direct messages | `list_conversations`, `get_conversation`, `send_message` |
| Comment → DM rules | `list_dm_rules`, `create_dm_rule`, `set_dm_rule_active`, `delete_dm_rule` |
| Analytics | `get_analytics` |

## Disclosure

- Every tool call goes to Rostido's hosted server (rostido.com) and acts on the signed-in user's Rostido account. The tool set is served by that server at runtime.
- Published and scheduled posts go out to the social accounts the user connected at rostido.com. `reply_to_comment` and `send_message` reply from those accounts, `hide_comment` hides comments, and an active Comment → DM rule sends DMs automatically on Instagram and Facebook.
- `delete_post` removes a post from Rostido only, not from a platform where it was already published.
- The package marks the server **untrusted**, so Hermes asks before every tool the server does not mark read-only and refuses them in unattended runs.
- OAuth tokens are stored by Hermes (`~/.hermes/mcp-tokens/rostido.json`). No telemetry.

Docs: https://rostido.com/docs/mcp · Privacy: https://rostido.com/privacy
