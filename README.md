# Vitrine MCP server

Vitrine is a motion-first website builder for freelancers and studios. Its MCP server lets your own AI client (Claude, Claude Code, Cursor, VS Code, Zed, Gemini CLI and other MCP clients) read your Vitrine sites, propose changes, and, within the permissions you grant, edit, build and publish them.

This repository holds setup instructions and client config only. The server is hosted by Vitrine; there is nothing to install or run.

- **Server address:** `https://app.buildvitrine.com/mcp` (Streamable HTTP)
- **Plans:** MCP access is included on the paid Personal and Studio plans.
- **Full guide:** https://buildvitrine.com/mcp-setup

## Connect

There are two ways to connect:

1. **Sign in.** In clients that support MCP sign-in, add the server address with no header. The client opens a Vitrine page: sign in, choose permissions, sites and how long access lasts, then click **Allow**. The page names the app asking to connect, as the app reports it, so only allow a request you started yourself.
2. **Access key.** In Vitrine, open **Account** → **Connect your own AI (MCP)** → **Make a key**. The key is shown once. Send it in the header `Authorization: Bearer YOUR_KEY`.

`YOUR_KEY` below is a placeholder. Never commit a real key.

### Claude (web, desktop, mobile)

In your connector settings, choose **Add custom connector**, name it Vitrine, enter `https://app.buildvitrine.com/mcp` and add it. Then click **Connect**, sign in and allow.

With a key instead: depending on your Claude version, send the key as an API key with `Authorization: Bearer`, or add a request header named `authorization` with the value `Bearer YOUR_KEY`.

### Claude Code

```
claude mcp add --transport http vitrine https://app.buildvitrine.com/mcp --header "Authorization: Bearer YOUR_KEY"
```

Add `-s user` after `add` to make it available in every folder. To sign in instead, leave out `--header`, then run `/mcp`, choose `vitrine` and choose **Authenticate**.

### Cursor

Put this in `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project). To sign in instead, leave out `headers`.

```json
{
  "mcpServers": {
    "vitrine": {
      "url": "https://app.buildvitrine.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

### VS Code

Put this in `.vscode/mcp.json`. VS Code asks for the key once and stores it outside the file.

```json
{
  "inputs": [
    { "type": "promptString", "id": "vitrine-key", "description": "Vitrine access key", "password": true }
  ],
  "servers": {
    "vitrine": {
      "type": "http",
      "url": "https://app.buildvitrine.com/mcp",
      "headers": { "Authorization": "Bearer ${input:vitrine-key}" }
    }
  }
}
```

### Zed

Run `zed: open settings file` and add the block below. To sign in instead, leave out `headers`.

```json
{
  "context_servers": {
    "vitrine": {
      "url": "https://app.buildvitrine.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

### Gemini CLI

```
gemini extensions install https://github.com/ouyangevan-ui/vitrine-mcp
```

The extension (`gemini-extension.json`) asks for your key and stores it in the system keychain as `VITRINE_API_KEY`.

## Permissions

You choose one level per key or connection:

| Level | What your AI can do |
|---|---|
| Read only | Look at sites, pages and screenshots. |
| Propose changes (default) | Each batch arrives on your canvas as a card. Nothing changes until you click **Apply**, and you can undo it afterwards. |
| Apply directly | Changes go in at once and can be undone. |
| Full management | Also create and copy sites, publish, connect custom domains, export, and read form messages. |

At every level, your AI cannot touch billing and plans, your account and passwords, keys and connections themselves, or other people's sites, and it cannot delete anything permanently. A key can be limited to chosen sites and given an end date.

**Limits:** every paid account has its own limits, shared by all of its keys and connections. Personal gets 2,000 calls a day and Studio gets 5,000. Both plans allow 60 calls a minute and 2 changes running at once. Your AI writes the copy itself, so these calls don't count against your daily Vitrine AI edits.

## Privacy

- Vitrine sends your AI client the content of the sites the key or connection can reach. What happens to it after that is governed by that client's own terms.
- A key is shown only once. Treat it like a password.
- Keys and sign-in connections are listed together on the Account page, each with when it was last used. **Revoke** cuts one off immediately.
- Privacy Policy: https://app.buildvitrine.com/legal/privacy

## Support

- User guide: https://app.buildvitrine.com/help#mcp
- Email: hello@buildvitrine.com
