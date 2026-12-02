# Installing Amaltash Calculators (for AI agents)

This is a remote MCP server. There is nothing to download, build or run.
It needs no account, no sign-in and no API key. It is read-only.

- Name: `amaltash-calculators`
- URL: `https://tools.amaltash.com/mcp`
- Transport: Streamable HTTP

## Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "amaltash-calculators": {
      "type": "streamableHttp",
      "url": "https://tools.amaltash.com/mcp"
    }
  }
}
```

## Other MCP clients

Use the same URL with the client's remote (HTTP) server option. In Claude Code:

```bash
claude mcp add --transport http amaltash-calculators https://tools.amaltash.com/mcp
```

## Check it works

Ask: "What does $10,000 grow to at 5% in 10 years?" The `compound_interest`
tool should run and return the math, a chart and a link to the same calculator
on amaltash.com.

Results are for education only. They are not investment advice.
