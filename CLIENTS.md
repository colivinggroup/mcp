# Connect Coliving to AI assistants

Use the same hosted Streamable HTTP endpoint in every supported client: https://mcp.coliving.com/mcp. Public search needs no credentials. Merge examples into existing settings rather than replacing other connections. Availability of connection features varies by plan, client version and organization policy.

## ChatGPT

Install [Coliving in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a8fec2856d081919b8b866c45fb3dde), or search the Plugins directory for Coliving by Coliving.com. Enable it in a conversation. See the [official guide](https://mcp.coliving.com/guides/chatgpt).

## Claude

Use the [Claude directory](https://claude.ai/directory/mcp-coliving-com) where offered, or add a custom remote connector in Customize → Connectors using the endpoint above. Choose no sign-in for public searches, or sign in when needed for protected operations. Leave manual headers and client credentials empty for public discovery. See the [official guide](https://mcp.coliving.com/guides/claude).

## Codex

```sh
codex mcp add coliving --url https://mcp.coliving.com/mcp
codex mcp list
```

Alternatively merge this into ~/.codex/config.toml:

```toml
[mcp_servers.coliving]
url = "https://mcp.coliving.com/mcp"
```

For protected actions, use `codex mcp login coliving` when necessary. See the [official guide](https://mcp.coliving.com/guides/codex).

## GitHub Copilot / VS Code

Use the [one-click installation guide](https://mcp.coliving.com/guides/vscode), or add an HTTP MCP server named coliving in Chat: Open Customizations. See the README for configuration JSON.

## Gemini CLI

Merge into your Gemini settings.json:

```json
{
  "mcpServers": {
    "coliving": {
      "httpUrl": "https://mcp.coliving.com/mcp"
    }
  }
}
```

See [Gemini CLI MCP documentation](https://google-gemini.github.io/gemini-cli/docs/tools/mcp-server.html). This is a protocol-compatible configuration example, not a claim of marketplace approval or tested account authorization.

## OpenCode

```sh
opencode mcp add coliving --url https://mcp.coliving.com/mcp
opencode mcp list
```

See [OpenCode MCP documentation](https://opencode.ai/docs/mcp-servers/). This is a protocol-compatible example, not a verified end-to-end integration.

## Other assistants and custom agents

For Cursor, Windsurf, Cline, Grok, or any other assistant, use its documented remote MCP connection interface if it supports Streamable HTTP. Set the name to coliving and the endpoint above. Do not use a legacy SSE-only URL or configure a local command for this hosted service. Clients without remote MCP support need a compatible integration layer; this repository does not grant automatic access or marketplace approval.

## Verify your connection

Ask: "Use Coliving.com to find private rooms in Lisbon for two months, within €1,500 per month. Include listing URLs and full-stay availability evidence. Do not prepare or submit a booking."

A configured connection alone does not prove that tools work. Check the assistant actually invokes Coliving and returns grounded results. For protected actions, follow the client OAuth flow; compatibility with incremental scopes and resource-bound booking writes must be tested separately.

## Troubleshooting

Check the URL, client permissions and https://mcp.coliving.com/health. For public discovery, do not add an API key. Never commit tokens, credentials or private data. See https://mcp.coliving.com/docs for the authoritative connection contract.
