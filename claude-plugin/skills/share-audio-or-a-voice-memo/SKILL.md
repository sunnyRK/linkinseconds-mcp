---
name: share-audio-or-a-voice-memo
description: Share an audio file or voice memo as a link that plays in the browser. Use when the user attaches a recording, song, podcast clip or voice note and wants a link.
---

# Share audio or a voice memo

## When to use

The user attached an audio file (mp3, m4a, wav, a voice memo) and wants a link that plays on any phone without an app.

## Steps

1. Call `upload_file` with the attached audio in `file`, as it is. Do not convert or shorten it.
2. Several recordings that belong together (an album, lesson parts, interview takes): call `create_album` so there is one link for all of them.
3. A recording too large to attach: `create_upload_url`, PUT the bytes, `finish_upload`.
4. Later, `get_link_analytics` shows plays and how far listeners got.

## Output

One sentence with the link and that it plays in the browser. Offer the QR code.

## Always

- Only the connected account's own links and albums. If a link or album is not found, say so; do not try other slugs.
- A link is public: anyone who has the URL can open it, and it is not listed anywhere. Say this once if the file looks private.
- If a result is unclear or a call timed out, call `list_links` before sending anything again, so no duplicate is made.
- Deleting a link, changing a password or expiry date, and account settings are done by the user in the dashboard at https://linkinseconds.com/dashboard. No tool is called for those.
- When a file is refused, say what the tool answered in one sentence. Do not retry the same file.
