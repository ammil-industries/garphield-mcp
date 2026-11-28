# Set up Garphield with an AI assistant

Instructions an AI coding assistant can follow to connect Garphield. Give your
assistant this file's URL and ask it to set Garphield up.

Garphield needs no account, no sign-in, no API key and no download step. Add
the server to the client, restart, and it works.

## Choose a server

- **Hosted** (`https://mcp.garphield.com/mcp`): no install and no account. Use
  this unless the user wants their graph files kept on their own disk.
- **Local** (`npx -y garphield-mcp`): graphs are `.gph` files on the user's
  disk. Needs Node.js 22.19 or later; check with `node --version`, and if it
  is older, point the user to https://nodejs.org/ and stop.

The local server reads and writes files in one folder. Clients that start
servers in `/` or the home directory (Claude Desktop, Codex) need
`--root <folder>`. Ask the user which folder their data is in.

## Add the server to the client

Find the user's client from the first config file that exists:

| Client | Config file |
| --- | --- |
| Claude Code | `~/.claude.json` (or run the command below) |
| Claude Desktop | `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS), `%APPDATA%\Claude\claude_desktop_config.json` (Windows) |
| Cursor | `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` |
| VS Code | `.vscode/mcp.json` |
| Codex | `~/.codex/config.toml` |

If none exists, ask the user which client they use. Claude and ChatGPT on the
web or in their apps take the hosted URL as a custom connector, under
Settings, then Connectors (Claude) or Apps (ChatGPT).

**Claude Code:**

```sh
claude mcp add --transport http garphield https://mcp.garphield.com/mcp   # hosted
claude mcp add garphield -- npx -y garphield-mcp                          # local
```

**Claude Desktop:** for the hosted server, add the custom connector in
claude.ai (Settings, then Connectors); it appears in Claude Desktop too. For
the local server, add this to `claude_desktop_config.json`:

```json
{ "mcpServers": { "garphield": { "command": "npx", "args": ["-y", "garphield-mcp", "--root", "/path/to/graphs"] } } }
```

**Cursor** (`.cursor/mcp.json` or `~/.cursor/mcp.json`):

```json
{ "mcpServers": { "garphield": { "url": "https://mcp.garphield.com/mcp" } } }
```

For the local server, use `"command": "npx", "args": ["-y", "garphield-mcp", "--root", "${workspaceFolder}"]`
in place of `"url"`.

**VS Code** (`.vscode/mcp.json`):

```json
{ "servers": { "garphield": { "type": "http", "url": "https://mcp.garphield.com/mcp" } } }
```

**Codex** (`~/.codex/config.toml`), hosted:

```toml
[mcp_servers.garphield]
url = "https://mcp.garphield.com/mcp"
```

Merge the `garphield` entry into the file's existing object, and keep the
other servers.

## Finish

Tell the user to restart the client or start a new session, then try:

> Make a network graph of who emailed whom from this CSV, colour people by
> team, and give me a link.

More detail for each client is in the
[agents guide](https://garphield.com/docs/agents/).
