# Installing the PerfDelta MCP server (for AI agents)

PerfDelta is a hosted remote MCP server. There is nothing to clone, build or run locally.

## 1. Get an API key

The user needs a PerfDelta API key. If they do not have one yet, ask them to:

1. Create a free account at https://perfdelta.com/register
2. Create a key at https://perfdelta.com/api-keys (keys start with `pdk_live_`)

A free key allows one scan every 24 hours and unlimited read tools. `initialize`, `ping` and `tools/list` also work without a key.

## 2. Add the server to the client configuration

- Name: `perfdelta`
- Transport: Streamable HTTP
- URL: `https://perfdelta.com/api/mcp.php`
- Header: `Authorization: Bearer <API_KEY>`

Example for clients that use an `mcpServers` object (Cline, Cursor, Claude Code `.mcp.json`):

```json
{
  "mcpServers": {
    "perfdelta": {
      "type": "streamableHttp",
      "url": "https://perfdelta.com/api/mcp.php",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

Use `"type": "streamableHttp"` in Cline and `"type": "http"` in Claude Code. Cursor needs no `type` field. Replace `YOUR_API_KEY` with the user's key. Do not commit the key to a repository.

Clients that cannot send headers (Claude.ai, Claude Desktop custom connectors, ChatGPT) use the key as URL parameter instead: `https://perfdelta.com/api/mcp.php?key=YOUR_API_KEY`.

## 3. Verify

Call `get_usage`. It returns the plan and the remaining scan quota. Then try `scan_url` with a public URL, poll `get_scan` every 15 to 30 seconds until `status` is `done`, and read the result with `get_report_details`.

## Support

- Documentation: https://perfdelta.com/api-docs
- Contact: https://perfdelta.com/contact or info@perfdelta.com
- Privacy policy: https://perfdelta.com/privacy-policy
