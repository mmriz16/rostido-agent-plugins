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

**Hermes before v1.0.0: keep the approval prompt.** `hermes mcp add` writes its own `mcp_servers.rostido` entry to `~/.hermes/config.yaml`, and on those versions that entry replaces this package's `trust: untrusted`, so tools would run without asking. Add the trust line to the entry right after the command above, so it reads:

```yaml
mcp_servers:
  rostido:
    url: https://rostido.com/api/mcp
    auth: oauth
    trust: untrusted
```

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
| Plan and quota | `get_usage` |
| Upload a local file | `create_upload_link` |
| Auto Clip (long video → short clips) | `list_clip_projects`, `create_clip_project`, `get_clip_project`, `generate_clips`, `list_clips`, `get_clip_video_url`, `publish_clips`, `get_clip_library`, `get_clip_credits` |

## Disclosure

- Every tool call goes to Rostido's hosted server (rostido.com) and acts on the signed-in user's Rostido account. The tool set is served by that server at runtime.
- Published and scheduled posts go out to the social accounts the user connected at rostido.com. `reply_to_comment` and `send_message` reply from those accounts, `hide_comment` hides comments, and an active Comment → DM rule sends DMs automatically on Instagram and Facebook.
- `generate_clips` spends Auto Clip credits from the user's Rostido balance. `publish_clips` saves clips as draft posts, or with `scheduledFor` or `publishNow` schedules or publishes them to the connected accounts.
- `create_upload_link` returns a one-time URL; a file uploaded to it is stored on Rostido's servers so it can be posted.
- `delete_post` removes a post from Rostido only, not from a platform where it was already published.
- The package marks the server **untrusted**, so Hermes asks before every tool call, read-only ones included, and refuses them in unattended runs. On Hermes before v1.0.0 this holds only once you add `trust: untrusted` to the config entry as shown under Install.
- OAuth tokens are stored by Hermes (`~/.hermes/mcp-tokens/rostido.json`). No telemetry.

Docs: https://rostido.com/docs/mcp · Privacy: https://rostido.com/privacy
