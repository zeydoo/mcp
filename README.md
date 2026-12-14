# Zeydoo MCP Connector

The Zeydoo MCP Connector lets you work with your Zeydoo publisher account through a third-party AI assistant application of your choice (e.g. Claude, ChatGPT, Cursor).

The Connector is a hosted (remote) MCP server:

```
https://mcp.zeydoo.com
```

There is nothing to download or install: add this URL to your AI client and sign in with your Zeydoo account.

> The downloadable `.mcpb` bundle previously distributed from this repository is discontinued. If you installed it, remove it from your AI client and connect to the URL above instead.

## What it does

Once connected, your AI assistant can, upon your instructions:

- list the offers connected to your account with the payout rates that apply to you
- browse the Zeydoo offer catalogue with its targeting
- retrieve statistics and earnings for any date range, grouped by day, zone, country, or platform
- check your balance and the amount in hold

All tools are read-only: the Connector never changes anything in your account.

## Requirements

- A Zeydoo publisher account;
- An MCP-compatible AI client that supports remote MCP servers with OAuth (e.g. Claude, ChatGPT, Claude Code, Cursor).

## Setup

1. Add `https://mcp.zeydoo.com` to your AI client as a remote MCP server (see the examples below).
2. When the client opens the Zeydoo sign-in page, log in to your Zeydoo account and approve the access request.

No API token has to be created or stored in a configuration file: the client obtains access through OAuth after you sign in. Without your approval, the Connector has no access to any account.

### Claude (claude.ai and Claude Desktop)

1. Open **Settings → Connectors**.
2. Find **Zeydoo** in the connector directory and click **Connect**. If it is not listed for you, click **Add custom connector** and enter the URL `https://mcp.zeydoo.com`.
3. Sign in to your Zeydoo account.

Step-by-step guide: <https://mcp.zeydoo.com/help/claude>

### ChatGPT

Add the Connector by its URL, `https://mcp.zeydoo.com`, and sign in to your Zeydoo account.

Step-by-step guide: <https://mcp.zeydoo.com/help/chatgpt>

### Claude Code

```sh
claude mcp add --transport http zeydoo https://mcp.zeydoo.com
```

Then run `/mcp` inside Claude Code and authenticate the `zeydoo` server.

### Cursor

Add the server to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "zeydoo": {
      "url": "https://mcp.zeydoo.com"
    }
  }
}
```

Then open **Settings → MCP** and log in to the `zeydoo` server.

### Other clients

Any client that supports the Streamable HTTP transport with OAuth 2.0 authorization works the same way: point it at `https://mcp.zeydoo.com` and complete the sign-in when prompted.
