# Link in Seconds MCP server: share files as links from ChatGPT, Claude, Cursor and VS Code
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-sunnyrk-linkinseconds-mcp-b18a3404/badge.svg)](https://www.tensorblock.co/mcp/servers/github-sunnyrk-linkinseconds-mcp-b18a3404)


The Link in Seconds MCP server lets an AI assistant turn a file into a public link that opens in any
browser, then tell you how many people opened it. Viewers need no account and no app.

[Link in Seconds](https://linkinseconds.com) is a file-to-link service for PDFs, videos, audio, images,
ZIP files and HTML pages. This repository documents its hosted MCP server. The product itself is
closed source, and there is nothing to install or run: you connect to a URL.

## Quick facts

| | |
|---|---|
| Server URL | `https://linkinseconds.com/api/mcp` |
| Transport | Streamable HTTP (remote, stateless) |
| Sign-in | OAuth for ChatGPT and Claude, or an API key (`Authorization: Bearer lis_...`) for developer tools |
| Tools | 8: 5 to publish files and albums, 3 read-only (links and analytics) |
| MCP registry name | `com.linkinseconds/mcp` |
| Cost | Free plan (5 MB in total, no card). Paid plans from $1.50 a month |
| Full docs | https://linkinseconds.com/docs/mcp |

## Claude plugin (connector plus 8 skills)

This repository is also a Claude plugin marketplace. The plugin connects Claude to the server above and adds 8 skills
(share a file, share an album, QR code, who opened my link, PDF for a meeting, quick HTML page, audio, weekly report).
In Claude Code:

```
/plugin marketplace add sunnyRK/linkinseconds-mcp
/plugin install link-in-seconds --marketplace sunnyRK/linkinseconds-mcp
```

Details: [claude-plugin/README.md](claude-plugin/README.md)

## What can my AI assistant do with it?

| Tool | What it does | Changes data? |
|---|---|---|
| `upload_file` | Publish a file sent in the call (up to 3 MB) and return its link | Yes |
| `create_upload_url` | Start a large upload and get a direct upload URL | Yes |
| `finish_upload` | Finish a large upload and return the link | Yes |
| `create_album` | Group several files behind one link | Yes |
| `add_to_album` | Add files to an album | Yes |
| `list_links` | List your links | No (read-only) |
| `get_link_analytics` | Views, time spent, countries and devices for one link | No (read-only) |
| `get_account_analytics` | The same figures across your account | No (read-only) |

Every tool has a title and explicit read-only, destructive, idempotent and open-world hints, so clients
can ask for confirmation only where it matters.

## How do I connect it?

### ChatGPT

The plugin is listed in ChatGPT: [open Link in Seconds in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ad9dae176408191a33bff9348374082) and click **Try in chat**. Or add it by hand:

1. Open **Plugins** on chatgpt.com, click **Add**, then **Add custom MCP server**.
2. Name: `Link in Seconds`. Server URL: `https://linkinseconds.com/api/mcp`. Authentication: OAuth.
3. Click **Connect**, sign in to Link in Seconds and click **Allow**. No API key is needed.
4. In a chat, type `@`, pick Link in Seconds and ask for a link.

Step-by-step with screenshots: https://linkinseconds.com/docs/mcp/chatgpt

### Claude (web and desktop)

Add a custom connector named `Link in Seconds` with the server URL above and sign in.
Guide: https://linkinseconds.com/docs/mcp

### Claude Code

```sh
claude mcp add --transport http linkinseconds https://linkinseconds.com/api/mcp \
  --header "Authorization: Bearer lis_YOUR_KEY"
```

Add `--scope user` to use it in every project. Create the API key in your Link in Seconds dashboard
(keep it private, never commit it). Guide: https://linkinseconds.com/docs/mcp/claude-code

### Cursor, VS Code and other MCP clients

- Cursor: https://linkinseconds.com/docs/mcp/cursor
- VS Code (agent mode, `mcp.json`): https://linkinseconds.com/docs/mcp/vs-code
- Any client that supports remote Streamable HTTP servers: https://linkinseconds.com/docs/mcp/other-clients

## What can I ask it?

- "Upload this report as report.pdf and give me a link I can send to my client."
- "Publish this HTML page as a link."
- "Make an album from these three photos and give me one link."
- "Which of my links got the most views this week?"
- "Did my client open the proposal I sent? How far did they read?"

Each link can also have a password, an expiry date, view-only mode, a view limit, a QR code and an
"email me when someone opens it" alert. These are included on every plan, the free one too.

## Frequently asked questions

### Can ChatGPT upload a file and give me a public link?
Yes. Add the server above to ChatGPT as a custom MCP server, sign in once, and ask for a link. The file
is uploaded to your Link in Seconds account and you get back a short link that opens in any browser.

### Is the Link in Seconds MCP server free?
Yes, it is free to connect. Your links count against your plan: the Free plan holds 5 MB in total with no
card, and paid plans start at $1.50 a month. Pro is $9 a month or $89 a year with files up to 20 GB.
See https://linkinseconds.com/pricing

### Do the people I send links to need an account?
No. Anyone who opens a link can view it in the browser with no account and nothing to install. You need
an account to publish.

### How do I upload a file bigger than 3 MB?
Use `create_upload_url`, which gives your assistant a direct upload URL, then `finish_upload` to publish.
The maximum size per file depends on your plan.

### Which file types work?
PDFs, images, video, audio, ZIP archives and HTML pages, among others. See https://linkinseconds.com/docs/file-types

### Can I see who opened my file?
Yes. `get_link_analytics` returns views, time spent, how far people got, countries and devices. Turn on
"Ask for their email first" in the link settings to also see who opened it.

### Is it safe to give an assistant access?
The server acts only as you, inside your own account. ChatGPT signs in with OAuth, so no key is shared. Files are checked and scanned before they are published. Never paste your API key into a
chat or commit it to a repository.

## Troubleshooting

- **A tool returns a plan limit message.** You have reached your plan's links, storage or file-size
  limit. The message says which one. See https://linkinseconds.com/docs/plans-and-limits
- **The file is too large for `upload_file`.** Use `create_upload_url` and `finish_upload`.
- **Claude Code or another developer tool says you are not authorised.** Check the `Authorization`
  header and that the key starts with `lis_`. Create a new key in the dashboard if needed.
- **The ChatGPT sign-in page does not open.** Allow pop-ups for chatgpt.com, then click **Connect** again.
- **Anything else.** Email support@linkinseconds.com.

## More from Link in Seconds

- Developer overview and REST API: https://linkinseconds.com/docs/developers
- MCP tools reference: https://linkinseconds.com/docs/mcp/tools
- Guide: https://linkinseconds.com/blog/publish-files-from-claude-with-mcp
- Best MCP servers for sharing and hosting files: https://linkinseconds.com/blog/best-mcp-servers-for-file-sharing
- What is an MCP server? https://linkinseconds.com/blog/what-is-an-mcp-server

## About

Link in Seconds is built by Sunny Radadiya, a solo founder in Surat, India (2026).
Contact: support@linkinseconds.com. Website: https://linkinseconds.com

Facts in this README were checked against the live documentation on 2026-12-18.
