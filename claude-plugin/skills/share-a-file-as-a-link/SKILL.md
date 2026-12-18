---
name: share-a-file-as-a-link
description: Share one file as a public link. Use when the user attaches or writes a single file (PDF, image, document, audio, video) and wants a link to send to someone.
---

# Share a file as a link

## When to use

The user has ONE file and wants a link for it: "turn this into a link", "give me a link I can send", "host this file".
For two or more files that should share one link, use the skill `share-files-as-one-album`.

## Steps

1. If the file is attached in the chat, call `upload_file` with the attachment in `file`, as it is. Do not convert, compress or re-encode it.
2. If the file was written in the chat (text, Markdown, CSV, SVG, JSON), call `upload_file` with `filename` (with its extension) and the full text in `content`.
3. Add `title` only if the user gave one. Add `slug` only if the user asked for a specific link name.
4. If the tool says the file is too large to send this way, use `create_upload_url`, PUT the bytes to the returned URL, then call `finish_upload` with the returned path.

## Output

One short sentence with the link, for example: "Here is your link: https://lisview.com/report-k3f9x2qa".
Then one line: a QR code is available if they want it, and views can be checked later.
If the result says the file is being reviewed or scanned, say the link goes live once that is done.

## Always

- Only the connected account's own links and albums. If a link or album is not found, say so; do not try other slugs.
- A link is public: anyone who has the URL can open it, and it is not listed anywhere. Say this once if the file looks private.
- If a result is unclear or a call timed out, call `list_links` before sending anything again, so no duplicate is made.
- Deleting a link, changing a password or expiry date, and account settings are done by the user in the dashboard at https://linkinseconds.com/dashboard. No tool is called for those.
- When a file is refused, say what the tool answered in one sentence. Do not retry the same file.
