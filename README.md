# Recast for Cursor

This plugin lets Cursor generate images and videos through the [Recast](https://recast.meme) MCP server. Sign-in uses OAuth, so there is no API key. Each generation spends Recast credits. The agent shows the estimated cost and waits for confirmation before submitting.

## Install locally

1. If Cursor already has a global `recast` MCP server (for example in `~/.cursor/mcp.json`), turn it off in Cursor's MCP settings. Otherwise two Recast servers connect at once.
2. Copy this repository to `~/.cursor/plugins/local/recast-plugin/`. The copy must include `.cursor-plugin/plugin.json`.
3. Open the command palette and run **Developer: Reload Window**.
4. In Customize, confirm the plugin is loaded. The MCP server name in approval prompts is `plugin-recast-api`.

## Sign in

The first Recast tool call opens Recast's OAuth consent screen. Approve `mcp:read` and `mcp:generate`.

## Privacy

The plugin only calls `https://recast.meme`. This repository contains no API key, token, or cookie, and it does not send requests anywhere else.

## License

MIT. The full text is in `LICENSE`. Copyright Recast.
