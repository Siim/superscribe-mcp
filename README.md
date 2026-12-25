# Superscribe MCP server

Ask Claude, Codex, Cursor or any other MCP client about your phone calls and meetings:

- "What did the client on Tuesday's call want changed in the contract?"
- "Find every call this month where somebody asked for a discount."
- "List what I promised people this week, with the call each promise came from."
- "How many minutes did I spend on calls in November?"

[Superscribe](https://superscribe.io) is a call notes app for iPhone and Android that works on the number you already have, with no meeting bot. It transcribes your business calls, in-person meetings and dictation. This MCP server lets your AI assistant read them.

The server is hosted, so there is nothing to install or run. This repository holds the setup guide and the [MCP Registry](https://registry.modelcontextprotocol.io) manifest. The server's own code is not here.

## What you need

A Superscribe account with some recordings, and an API key from [superscribe.io/dashboard/api](https://superscribe.io/dashboard/api). Replace `ss_YOUR_KEY` below with it. Use a separate key for each client, so you can remove one without touching the others, and keep keys out of chats and repositories.

## Connect

### Claude Code

```bash
claude mcp add --transport http superscribe https://superscribe.io/mcp --header "x-api-key: ss_YOUR_KEY"
```

### Cursor

This repository is also a Cursor plugin (`.cursor-plugin/plugin.json` and `mcp.json`). The plugin asks for your API key as the variable `SUPERSCRIBE_API_KEY`, and the key is never stored in the repository.

To connect without the plugin, put this in `~/.cursor/mcp.json`, or `.cursor/mcp.json` inside one project:

```json
{
  "mcpServers": {
    "superscribe": {
      "url": "https://superscribe.io/mcp",
      "headers": { "x-api-key": "ss_YOUR_KEY" }
    }
  }
}
```

### Codex

In `~/.codex/config.toml`, for both the app and the CLI:

```toml
[mcp_servers.superscribe]
enabled = true
url = "https://superscribe.io/mcp"

[mcp_servers.superscribe.http_headers]
x-api-key = "ss_YOUR_KEY"
```

### Gemini CLI

```bash
gemini extensions install https://github.com/Siim/superscribe-mcp
```

It asks for your API key and keeps it in the system keychain.

### Claude Desktop

The "Add custom connector" dialog cannot carry an API key. Open Settings, Developer, Edit Config, and add this instead. It needs Node.js. Then quit Claude Desktop and open it again.

```json
{
  "mcpServers": {
    "superscribe": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://superscribe.io/mcp", "--header", "x-api-key:${SUPERSCRIBE_API_KEY}"],
      "env": { "SUPERSCRIBE_API_KEY": "ss_YOUR_KEY" }
    }
  }
}
```

### Anything else

| | |
|---|---|
| Endpoint | `https://superscribe.io/mcp` |
| Transport | Streamable HTTP (POST) |
| Sign-in | `x-api-key: ss_YOUR_KEY`, or `Authorization: Bearer ss_YOUR_KEY` |

A request with an old `mcp-session-id` gets a 404. Send `initialize` again to start a new session.

## Tools

Every key can read:

| Tool | What it does |
|---|---|
| `get_recordings` | Lists calls, meetings and dictations, newest first. Filter by date, type or phone number |
| `get_recording` | One recording with its transcript, speakers and summary |
| `search_recordings` | Searches the transcripts |
| `get_report` | Calls, meetings and dictation with minutes, for a date range |
| `list_time_blocks` | Your work log: time blocks per project |
| `list_worklog_changes` | What was changed in the work log, and when |
| `suggest_billing_balance` | Proposes a more even spread of billed time over the days. Changes nothing |

A key with the "Can edit time reports" box (`worklog:write`) also gets `set_block_project`, `set_block_summary`, `set_block_excluded`, `create_manual_entry`, `delete_manual_entry`, `move_recording`, `merge_block`, `shift_block`, `apply_worklog_changes` and `undo_change`.

A key with the "Can read billing" box (`billing:read`) also gets `get_task_billing`.

A tool your key may not use is not listed at all, so an assistant with a plain key cannot change anything.

## Privacy

A key only reaches the recordings of the person who made it. What your assistant reads goes to the company that runs the assistant, under its terms, so think about which client you connect. Delete a key on the [API page](https://superscribe.io/dashboard/api) and it stops working.

[Privacy policy](https://superscribe.io/privacy.html) and [terms](https://superscribe.io/terms.html).

## More

- [Developer overview](https://superscribe.io/developers), [REST API](https://superscribe.io/api/docs) and [llms.txt](https://superscribe.io/llms.txt), which has every argument
- Outbound webhooks for finished recordings, signed in the [Standard Webhooks](https://www.standardwebhooks.com) format
- Questions or problems: open an issue here, or write to hello@superscribe.io. Please do not paste transcripts or keys into an issue

## Licence

MIT, for the files in this repository.
