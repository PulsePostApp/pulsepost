# PulsePost

Hosted social media scheduler: plan, schedule and publish posts to your social networks from one calendar, with a remote MCP server for AI assistants.

- Website: https://nindzia.com
- Plans: https://nindzia.com/#pricing (14-day trial)
- Remote MCP server (Streamable HTTP): `https://nindzia.com/mcp`, sign in with OAuth ("Sign in with PulsePost") or send `Authorization: Bearer <API key>`
- Setup guides: https://nindzia.com/ai-agents and https://nindzia.com/docs/mcp
- Official MCP Registry: `com.nindzia/pulsepost`

## Connect

Cursor / VS Code / most MCP clients (`.mcp.json`):

```json
{ "mcpServers": { "pulsepost": { "url": "https://nindzia.com/mcp" } } }
```

Your client opens the PulsePost sign-in page the first time; approve access and you are connected. Access is limited to your own workspace and can be revoked in PulsePost under Settings > Apps.

## What the assistant can do

List your connected channels and groups, read each channel's posting rules, create drafts, scheduled or immediate posts, list and delete posts, change post settings, and add images or videos from a URL to your media library.

## Supported networks

X, Bluesky, Mastodon, Telegram, Discord, Nostr, YouTube, Lemmy, Tumblr, Slack, DEV.to and more. Available channels depend on what you connect.

## Source code

Parts of PulsePost are open-source software under the GNU AGPL-3.0. The source of those parts, including our modifications, is available at https://nindzia.com/source. The files in this repository (configuration and documentation) are under the MIT licence.

## Support

support@nindzia.com, https://nindzia.com/contact


[![AllMCPs Verified](https://allmcps.com/api/badge/pulsepost)](https://allmcps.com/mcp/pulsepost?verify=e0847d36-cae4-44b4-aea2-95c6c0c68a7d)
