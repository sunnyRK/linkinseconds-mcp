yes do# Link in Seconds MCP server

Let ChatGPT, Claude, Cursor or VS Code turn a file into a link anyone can open in the browser, and
read how many people opened it.

[Link in Seconds](https://linkinseconds.com) turns a PDF, video, audio file, image, ZIP or HTML page
into a short link. Viewers need no account and no app. This repository documents the hosted MCP
server; the product itself is closed source.

- Server URL: `https://linkinseconds.com/api/mcp` (remote, streamable HTTP)
- MCP registry name: `com.linkinseconds/mcp`
- Docs: https://linkinseconds.com/docs/mcp

## What your assistant can do

| Tool | What it does |
|---|---|
| `upload_file` | Upload a file and return its link |
| `create_upload_url` / `finish_upload` | Upload large files directly, then finish |
| `list_links` | List your links |
| `get_link_analytics` | Views, time spent, countries and devices for one link |
| `get_account_analytics` | The same across your account |

Every link can have a password, an expiry date, view-only mode (downloads off), a view limit, a QR
code and an "email me when someone opens it" alert. These are on every plan, the free one included.

## Connect

**ChatGPT:** Plugins, Add, Add custom MCP server, paste the server URL and sign in once. No API key.
Guide: https://linkinseconds.com/docs/mcp/chatgpt

**Claude (web and desktop):** add a custom connector named Link in Seconds with the server URL and
sign in. Guide: https://linkinseconds.com/docs/mcp

**Claude Code:**

```sh
claude mcp add --transport http linkinseconds https://linkinseconds.com/api/mcp \
  --header "Authorization: Bearer lis_YOUR_KEY"
```

Add `--scope user` to use it in every project. Create the key in your Link in Seconds dashboard.

**Cursor, VS Code and other clients:** see https://linkinseconds.com/docs/mcp/cursor,
https://linkinseconds.com/docs/mcp/vs-code and https://linkinseconds.com/docs/mcp/other-clients

## Example

> "Upload report.pdf and give me a link I can send to my client, with a password."

The assistant calls `upload_file`, sets the password and replies with the short link. Later:

> "Did my client open it?"

The assistant calls `get_link_analytics` and tells you when it was opened and how far they read.

## Pricing

Free plan: 5 MB in total, no card. Paid plans start at $1.50 a month. Pro is $9 a month or $89 a
year with files up to 20 GB. See https://linkinseconds.com/pricing

## More

- Developer overview and REST API: https://linkinseconds.com/docs/developers
- Tools reference: https://linkinseconds.com/docs/mcp/tools
- Guide: https://linkinseconds.com/blog/publish-files-from-claude-with-mcp
- Support: support@linkinseconds.com
