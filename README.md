# secuveri plugin for Claude Code

Identity and age verification with [secuveri](https://secuveri.com) from Claude Code.

- **MCP server** (`https://mcp.secuveri.com/mcp`): create verification links, read outcomes, build and publish workflows, manage block and allow lists, run AML screenings, search the docs. You sign in to your secuveri account and approve what the connection may do.
- **`secuveri-integration` skill**: Claude builds or reviews an integration in your code the safe way: sessions with idempotency keys, the hosted or embedded flow, decisions only from the signed result, webhook signature checks, sandbox tests.
- **`secuveri-workflows` skill**: Claude designs a workflow with you from the live catalog and prices, tests it in the sandbox, and publishes only after you confirm.

## Install

```
/plugin marketplace add secuveri/claude-plugin
/plugin install secuveri@secuveri
```

Then run `/mcp`, pick **secuveri** and sign in. Use a sandbox (`sk_test_`) setup while you build: sandbox sessions are free and can finish at once with a chosen outcome.

## Try it

- "Add a secuveri age check to the checkout, minimum age 18."
- "Review our secuveri webhook handler."
- "Build a KYC workflow with document, liveness, face match and AML screening."

## Use with Cline and other MCP clients

The secuveri MCP server is a remote server, so there is nothing to install or run locally.

- URL: `https://mcp.secuveri.com/mcp`
- Transport: streamable HTTP
- Auth: OAuth. The first time your client connects, it opens **Connect with secuveri** in the browser. You sign in, choose the organization and the environment (sandbox or production) and approve what the client may do. There is no API key to paste. You can see the connection and disconnect it in the secuveri dashboard under Settings, Connected apps.

You need a secuveri account to sign in. Start in the sandbox: no real people are involved and nothing is charged.

### Cline

Open the MCP Servers panel in Cline, choose **Configure MCP Servers** and add this to `cline_mcp_settings.json`:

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

Leave `autoApprove` empty. Some tools change live workflows or run charged AML screenings, and you want Cline to ask before it calls them.

### Cursor

Add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "secuveri": { "url": "https://mcp.secuveri.com/mcp" }
  }
}
```

### Claude Desktop and claude.ai

Go to Settings, Connectors, add a custom connector and enter `https://mcp.secuveri.com/mcp`.

### Clients that only run local (stdio) servers

If a client can't connect to a remote server or can't sign in with OAuth, bridge it with [mcp-remote](https://www.npmjs.com/package/mcp-remote) (needs Node.js):

```json
{
  "mcpServers": {
    "secuveri": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.secuveri.com/mcp"]
    }
  }
}
```

### Tools

| Tool | What it does | Scope |
| --- | --- | --- |
| `get_account_info` | The organization, environment, allowed scopes and go-live status | none |
| `create_verification_link` | Starts a verification and returns the link for the person | `sessions:write` |
| `search_verifications`, `get_verification` | Outcomes: status, verdict and reason, never personal data | `results:read` |
| `list_workflows`, `get_workflow`, `get_workflow_catalog` | Your workflows, and the steps, options and prices to build one | `workflows:read` |
| `create_workflow` | Saves a draft workflow | `workflows:write` |
| `update_workflow`, `publish_workflow` | Changes or publishes a workflow, after asking you | `workflows:write` |
| `screen_person_aml` | Screens a name against sanctions and PEP lists; charged per call, asks first | `aml:screen` |
| `list_list_entries`, `add_list_entry`, `remove_list_entry` | Block and allow lists | `lists:read`, `lists:write` |
| `explain_reason_code`, `search_docs`, `get_code_sample` | Reason codes, the API docs, and Node.js and Python samples | none |

The server also offers the guides and the OpenAPI description as resources, and three prompts: `integrate_age_check`, `build_workflow` and `review_declined_verifications`. Answers never include documents, faces, names, birth dates, session tokens or signed results. Full details: https://app.secuveri.com/docs/mcp

## Links

- Docs: https://secuveri.com/docs
- Support: hello@secuveri.com

## Licence

MIT
