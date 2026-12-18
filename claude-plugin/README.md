# Link in Seconds for Claude

Turn files into shareable links and albums from Claude, then see who opened them.

This plugin connects Claude to the Link in Seconds MCP server
(`https://linkinseconds.com/api/mcp`, sign in with your Link in Seconds account) and adds
eight skills that tell Claude how to use it:

- **share-a-file-as-a-link**: one file in, one public link out.
- **share-files-as-one-album**: several photos, videos or documents as one gallery link. Every file stays as it is: nothing is zipped or merged.
- **make-a-qr-code-for-a-link**: a QR code image for any link or album.
- **check-who-opened-my-link**: views, unique visitors, time spent and pages read.
- **share-a-pdf-or-deck-for-a-meeting**: a link before the meeting, who read it after.
- **publish-a-quick-html-page**: a small HTML page Claude writes, as a live link.
- **share-audio-or-a-voice-memo**: a link that plays in the browser.
- **weekly-link-report**: how all your links did this week.

## Install

In Claude Code:

```
/plugin marketplace add sunnyRK/linkinseconds-mcp
/plugin install link-in-seconds --marketplace sunnyRK/linkinseconds-mcp
```

Then sign in with your Link in Seconds account when Claude asks.

## Try it

- "Make a link for this PDF so I can send it to a client."
- "Give me one link for these 4 photos."
- "How many views did my last link get, and from which countries?"
- "Make a QR code for my menu link."

## Data

- **What is sent:** the files you ask Claude to share (or text Claude writes), the title or link name you choose, and your analytics questions. They go to linkinseconds.com over HTTPS.
- **What is stored:** published files stay in your Link in Seconds account until you delete them. Every link is public to anyone who has the URL and is not listed anywhere. Files are type-checked and scanned before they are published. Nothing is deleted when a plan ends; links pause if the account is over its limit.
- **What is not collected:** the plugin does not read your conversation beyond the inputs of a tool call.
- **Sign-in and control:** you sign in with your Link in Seconds account. You can disconnect Claude at any time under Connected apps in your dashboard.

## What it can and cannot do

It creates links and albums, lists your links and reads their analytics. It cannot
delete a link, change a password or expiry date, or change account settings: those are
done in your dashboard at https://linkinseconds.com/dashboard, where you can also
disconnect Claude at any time.

Links are public to anyone who has the URL and are not listed anywhere. Every file is
type-checked and scanned, the same as on the website. Program files such as .exe are
refused.

## Support

https://linkinseconds.com/contact · Privacy: https://linkinseconds.com/privacy · Terms: https://linkinseconds.com/terms
