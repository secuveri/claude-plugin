# Installing the secuveri MCP server

These notes are for AI agents such as Cline that set up MCP servers for a user.

secuveri runs a hosted, remote MCP server. Do not clone this repository, install packages or start a local process. Only add a server entry to the client's MCP settings.

- Server name: `secuveri`
- URL: `https://mcp.secuveri.com/mcp`
- Transport: streamable HTTP
- Auth: OAuth, handled by the client. There is no API key or environment variable to set.

## Cline

Add this entry to `cline_mcp_settings.json`, keeping any servers that are already there:

```json
{
  "mcpServers": {
    "secuveri": {
      "type": "streamableHttp",
      "url": "https://mcp.secuveri.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Keep `autoApprove` empty. `publish_workflow`, `update_workflow`, `screen_person_aml` (charged per call) and `remove_list_entry` change things in the user's account, so the user should confirm each call.

## First connection

When the server first connects, a browser window opens with **Connect with secuveri**. Tell the user to sign in to their secuveri account, choose the organization and the environment and approve the requested access. Suggest the sandbox environment for a first try: it involves no real people and nothing is charged. A user without an account can sign up at https://secuveri.com.

If this Cline version can't complete an OAuth sign-in for remote servers, use the mcp-remote bridge instead (requires Node.js):

```json
{
  "mcpServers": {
    "secuveri": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.secuveri.com/mcp"],
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

## Check that it works

Call `get_account_info`. It returns the organization, the environment (sandbox or production) and the scopes the user approved. If a tool answers that a scope is missing, the user needs to reconnect and approve that scope.

Docs: https://app.secuveri.com/docs/mcp
