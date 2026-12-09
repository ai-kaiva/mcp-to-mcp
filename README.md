# Kaiva Bridge · MCP to MCP (Remote MCP Server Gateway)

> Part of [Kaiva Bridge](https://github.com/ai-kaiva/bridge): one product, one CLI (`npx @kaiva/cli`). This repo holds only the remote MCP server docs; the product, its issues and everything else are at [ai-kaiva/bridge](https://github.com/ai-kaiva/bridge).

Put an MCP server you already run, or a third-party one, behind one managed address that Claude, ChatGPT, Cursor, VS Code, Codex and any other AI client can use.

## A remote MCP server behind Bridge

Put an MCP server you already run, or a third-party one, behind a Bridge address, with the same keys, sign-in and
call log as your other servers. You choose which of its tools to offer.

```bash
npx @kaiva/cli login
npx @kaiva/cli bridge push vendor-tools --mcp https://mcp.example.com/mcp
```

If it needs a token, pipe it in so it stays out of your shell history:

```bash
printf %s "$TOKEN" | npx @kaiva/cli bridge push vendor-tools --mcp https://mcp.example.com/mcp --secret-stdin
```

Bridge works with servers that use Streamable HTTP or the older SSE connection, and finds `/mcp` and `/sse` on the
same host. In the console: New server → MCP server, with its URL and its token if it needs one.

Your AI client gets the same tools the server offers, called through Bridge.

## Connect an AI client to a Kaiva Bridge MCP server

Every Bridge server has one address, shown on its Connect tab in the console:

```
https://api.kaiv.ai/api/bridge/mcp/<your-server>
```

It is a standard MCP server over Streamable HTTP, so Claude, ChatGPT, Cursor, VS Code, Codex, Windsurf, Cline, Zed
and any other AI client that speaks Streamable HTTP can use it. A client either signs in with your Kaiva account
(no key to copy), or sends a gateway key (`kv_live_...`) as `Authorization: Bearer <key>`.

A gateway key calls one server. Create it on the server's Connect tab, or with the CLI. Use one label per client;
`--replace` revokes the earlier key with that label:

```bash
npx @kaiva/cli bridge key <server-id> --label codex --replace
```

The key is shown once. Keep it out of git.

### Claude (claude.ai and Claude Desktop)

Open Settings → Connectors, click Add, then Add custom connector. Paste the server's address as the connector URL
and click Add, then Connect, and sign in with your Kaiva account. Leave the advanced settings (client ID and secret)
empty. A connector added on claude.ai is in Claude Desktop too.

### Claude Code

```bash
claude mcp add --transport http your-server https://api.kaiv.ai/api/bridge/mcp/your-server
# with a key instead of signing in:
claude mcp add --transport http your-server https://api.kaiv.ai/api/bridge/mcp/your-server \
  --header "Authorization: Bearer kv_live_..."
```

Or let the CLI write the project's `.mcp.json` (`--global` for every project):

```bash
npx @kaiva/cli bridge install your-server --client claude-code
```

Run `/mcp` in Claude Code, choose the server and sign in.

### ChatGPT

On the web, open chatgpt.com/plugins, click +, then Add custom MCP server. Give it a name, paste the server's
address as the Server URL, choose OAuth, tick I understand and want to continue, and click Create as a plugin.
Install it and sign in with your Kaiva account. In a chat, type @ and choose the plugin.

OpenAI lists custom MCP servers for ChatGPT Pro, Business, Enterprise and Edu. After you switch tools on or off in
Bridge, refresh the plugin from its details page in ChatGPT.

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "your-server": {
      "url": "https://api.kaiv.ai/api/bridge/mcp/your-server"
    }
  }
}
```

Then open Cursor's Settings → MCP and click Connect next to the server to sign in with your Kaiva account. With a
key instead:

```json
{
  "mcpServers": {
    "your-server": {
      "url": "https://api.kaiv.ai/api/bridge/mcp/your-server",
      "headers": { "Authorization": "Bearer kv_live_..." }
    }
  }
}
```

Or: `npx @kaiva/cli bridge install your-server --client cursor` (`--project` for this folder's file).

### VS Code (GitHub Copilot agent mode)

`.vscode/mcp.json`. VS Code nests servers under `servers`, not `mcpServers`:

```json
{
  "servers": {
    "your-server": {
      "type": "http",
      "url": "https://api.kaiv.ai/api/bridge/mcp/your-server"
    }
  }
}
```

Or open the Command Palette, run MCP: Add Server, choose HTTP and paste the address. VS Code opens a browser to sign
in with your Kaiva account; no key is stored in the file. With a key instead, add
`"headers": { "Authorization": "Bearer kv_live_..." }` next to `url`.

MCP in VS Code needs the GitHub Copilot extension, signed in, and agent mode in Copilot Chat. MCP: List Servers
shows whether it connected.

### Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.your-server]
url = "https://api.kaiv.ai/api/bridge/mcp/your-server"
http_headers = { "Authorization" = "Bearer kv_live_..." }
```

### Any other client

Give it the address and, if it does not offer sign-in, the header `Authorization: Bearer kv_live_...`. For your own
code, see [Call an MCP server from your code](#call-a-kaiva-bridge-mcp-server-from-your-code).

### Check the connection

```bash
npx @kaiva/cli bridge doctor your-server
npx @kaiva/cli bridge doctor your-server --call get_orders --args '{"limit": 1}'
```

`doctor` checks the address, sign-in, that the server is live with tools switched on, the MCP handshake and the
tool list. Each step passes, fails with a code and a fix, or says it did not run. A client usually needs restarting
before it lists a new server's tools. Error codes: [Errors and fixes](https://github.com/ai-kaiva/bridge/blob/main/docs/README.md#errors-and-fixes).

## Call a Kaiva Bridge MCP server from your code

A Bridge server is a standard MCP server over Streamable HTTP. Your code sends JSON-RPC requests to its address
with a gateway key (`kv_live_...`, made on the server's Connect tab or with
`npx @kaiva/cli bridge key <server-id> --label my-app --replace`).

```bash
export KAIVA_MCP_URL=https://api.kaiv.ai/api/bridge/mcp/your-server
export KAIVA_MCP_KEY=kv_live_...
```

### Plain HTTP (curl)

```bash
curl -s "$KAIVA_MCP_URL" \
  -H "Authorization: Bearer $KAIVA_MCP_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"my-app","version":"1.0.0"}}}'

curl -s "$KAIVA_MCP_URL" \
  -H "Authorization: Bearer $KAIVA_MCP_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'

curl -s "$KAIVA_MCP_URL" \
  -H "Authorization: Bearer $KAIVA_MCP_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_orders","arguments":{"limit":5}}}'
```

The answer is JSON, or one server-sent event (`data: {...}`) carrying the same JSON-RPC message. A tool's result is in
`result.content[0].text`; `result.isError` is true when the tool refused or failed, with an error code and a message
that says the fix (see [Errors and fixes](https://github.com/ai-kaiva/bridge/blob/main/docs/README.md#errors-and-fixes)).

### Node, no dependencies

[`examples/call-from-your-app.mjs`](../examples/call-from-your-app.mjs) lists the tools and calls one, with Node's
built-in `fetch`:

```bash
node examples/call-from-your-app.mjs                          # lists tools, calls the first tool with no inputs
node examples/call-from-your-app.mjs get_orders '{"limit":5}' # calls a tool you name
```

### TypeScript or JavaScript, with the MCP SDK

`npm install @modelcontextprotocol/sdk`, then:

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const transport = new StreamableHTTPClientTransport(new URL(process.env.KAIVA_MCP_URL!), {
  requestInit: { headers: { Authorization: `Bearer ${process.env.KAIVA_MCP_KEY}` } },
});
const client = new Client({ name: "my-app", version: "1.0.0" });
await client.connect(transport);

const { tools } = await client.listTools();
const result = await client.callTool({ name: "get_orders", arguments: { limit: 5 } });
```

### Python, with the MCP SDK

`pip install mcp` (Python 3.10 or later), then:

```python
import asyncio, os
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

url = os.environ["KAIVA_MCP_URL"]
headers = {"Authorization": f"Bearer {os.environ['KAIVA_MCP_KEY']}"}

async def main():
    async with streamablehttp_client(url, headers=headers) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()
            tools = await session.list_tools()
            result = await session.call_tool("get_orders", {"limit": 5})
            print(result.content[0].text)

asyncio.run(main())
```

### The OpenAI Responses API

Add the server to the `tools` array. The key goes in `authorization` without the `Bearer` prefix; the API adds it.

```json
{
  "model": "gpt-5",
  "tools": [{
    "type": "mcp",
    "server_label": "your-server",
    "server_url": "https://api.kaiv.ai/api/bridge/mcp/your-server",
    "authorization": "kv_live_...",
    "require_approval": "never"
  }],
  "input": "..."
}
```

### Gemini

Inside the `async with ClientSession(...)` block of the Python example above, pass the session to the Gemini SDK as
a tool:

```python
from google import genai
from google.genai import types

res = await genai.Client().aio.models.generate_content(
    model="gemini-2.5-flash", contents="...",
    config=types.GenerateContentConfig(tools=[session]))
```

### Claude Managed Agents

Name the server in the agent's `mcp_servers` and keep the key in a vault as a `static_bearer` credential for that
address. The full steps: [kaiv.ai/bridge/docs/claude-managed-agents](https://kaiv.ai/bridge/docs/claude-managed-agents).

## More

- Everything Kaiva Bridge converts (APIs, databases, documents, spreadsheets and remote MCP servers), the Management API and errors: [the Kaiva Bridge docs](https://github.com/ai-kaiva/bridge/blob/main/docs/README.md), Context7 library `/ai-kaiva/bridge`
- On the website: https://kaiv.ai/bridge/docs/remote-mcp
- A new Postgres database for your app, with an MCP server built in: Kaiva Cloud, Context7 library `/ai-kaiva/cloud`

<!-- Generated by scripts/gen-context7-libraries.mjs from packages/bridge-cli/docs/README.md in Kaiva's source. Changes go there. -->
