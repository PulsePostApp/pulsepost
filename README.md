# PulsePost

Hosted social media scheduler with a **Remote MCP server (Streamable HTTP)** and **REST API** for AI assistants, agencies, and developer workflows. Plan once, schedule and publish across **19 social networks** from one calendar.

- **Website & 14-day free trial:** https://nindzia.com (from $12/mo — MCP, REST API & webhooks included on every plan)
- **Interactive MCP & REST Playground:** https://nindzia.com/developers
- **Full MCP Reference:** https://nindzia.com/docs/mcp
- **OpenAPI 3.1 Spec:** https://nindzia.com/openapi.json
- **60-Second Setup Guide (DEV.to):** https://dev.to/pulsepost/connect-claude-cursor-to-19-social-networks-in-60-seconds-with-remote-mcp-no-local-server-2dpn
- **Official MCP Registry:** `com.nindzia/pulsepost`

## Remote MCP Endpoints

| Endpoint | Best for | Auth |
|---|---|---|
| `https://nindzia.com/mcp-oauth-claude` | Claude Connectors (Web / Desktop / Mobile) | OAuth 2.1 + PKCE (S256) + Dynamic Client Registration |
| `https://nindzia.com/mcp` (`https://nindzia.com/api/mcp`) | Cursor, Claude Code, Windsurf, VS Code, n8n, custom agents | OAuth 2.1 or `Authorization: Bearer <API_KEY>` |

Rate limit: **1,200 MCP requests/hour per workspace**.

## Quick Connect

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "pulsepost": {
      "url": "https://nindzia.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_PULSEPOST_API_KEY"
      }
    }
  }
}
```

### Claude Connectors (OAuth 2.1 — zero secrets to copy)

Open **Claude → Settings → Connectors → Add custom connector** and paste `https://nindzia.com/mcp-oauth-claude`. Sign in to PulsePost and approve `mcp:read` and `mcp:write`. Revoke anytime under **PulsePost → Settings → Apps → Approved Apps**.

### Claude Desktop (`claude_desktop_config.json` with API key)

```json
{
  "mcpServers": {
    "pulsepost": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://nindzia.com/mcp", "--header", "Authorization: Bearer ${PULSEPOST_API_KEY}"],
      "env": { "PULSEPOST_API_KEY": "YOUR_PULSEPOST_API_KEY" }
    }
  }
}
```

## Key MCP Tools

- **Channels & Platform Rules:** `integrationList`, `groupList`, `getPlatformRulesTool`, `integrationSchema`, `findFreeSlotTool`
- **Drafting & Safe Scheduling:** `integrationSchedulePostTool` (supports `dryRun: true`), `postsListTool`, `getPostTool`, `updatePostContentTool`, `reschedulePostTool`, `scheduleDraftTool`, `moveScheduledPostToDraftTool`, `deletePostTool`
- **Media Pipeline:** `uploadMediaFromUrlTool`, `uploadAndOptimizeMediaFromUrlTool`, `uploadBase64Tool`, `mediaListTool`, `mediaStatusTool`
- **Multi-Workspace Agency Switching:** `listWorkspacesTool`, `switchWorkspaceTool`, `setWorkspaceTimezoneTool`, `getWorkspaceTimeTool` (plus stateless per-call `workspaceId` overrides)
- **Analytics & Helpers:** `channelAnalyticsTool`, `postAnalyticsTool`, `listPinterestBoardsTool`, `listChatChannelsTool`, `searchCommunitiesTool`, `listBlogTagsTool`

## Supported Networks (19)

X, YouTube, TikTok, Instagram, Facebook, Threads, Bluesky, Mastodon, Pinterest, Telegram, Discord, Slack, Lemmy, DEV.to, Nostr, Kick, Twitch, LINE, and Viber.

## Ecosystem & Integrations

- **n8n Community Node:** [PulsePostApp/n8n-nodes-pulsepost](https://github.com/PulsePostApp/n8n-nodes-pulsepost)
- **Gemini CLI Extension:** [PulsePostApp/pulsepost-gemini-extension](https://github.com/PulsePostApp/pulsepost-gemini-extension)
- **Zapier & REST API:** https://nindzia.com/developers

## Source code

Parts of PulsePost are open-source software under the GNU AGPL-3.0. The source of those parts, including our modifications, is available at https://nindzia.com/source. The files in this repository (configuration and documentation) are under the MIT licence.

## Support

support@nindzia.com · https://nindzia.com/contact

[![AllMCPs Verified](https://allmcps.com/api/badge/pulsepost)](https://allmcps.com/mcp/pulsepost?verify=e0847d36-cae4-44b4-aea2-95c6c0c68a7d)
