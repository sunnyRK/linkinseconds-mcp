---
name: share-files-as-one-album
description: Share several photos, videos or other files as ONE album link (a gallery). Use when the user attaches or mentions two or more files and wants one link for all of them.
---

# Share several files as one album

## When to use

The user has two or more files (photos, screenshots, videos, audio, PDFs, any mix) and wants ONE link, a gallery or an album.

## Steps

1. Call `create_album` once with every attached file in `files`, as they are. Files written in the chat go in `items`.
2. Every file is published separately inside the album and kept exactly as it is. Do NOT zip the files and do NOT merge images into one picture or collage. Make a ZIP only if the user asks for a ZIP (then it is one file for `upload_file`).
3. Add `title` if the user named the album.
4. A file too large to attach: `create_upload_url`, PUT the bytes, `finish_upload`, then pass the returned slug in `links` of `create_album` (or of `add_to_album` if the album exists).
5. If the result lists files as `pending`, call `add_to_album` with the album slug and those files.
6. More files later for the same album: `add_to_album`.
7. HTML pages are not taken in albums: publish an HTML page on its own with `upload_file`.

## Output

One short sentence with the album link and the number of files, for example: "Your album with 4 photos: https://lisview.com/b/ab12cd34".
If some files were refused, list them in one line each with the reason the tool gave. Offer the QR code.

## Always

- Only the connected account's own links and albums. If a link or album is not found, say so; do not try other slugs.
- A link is public: anyone who has the URL can open it, and it is not listed anywhere. Say this once if the file looks private.
- If a result is unclear or a call timed out, call `list_links` before sending anything again, so no duplicate is made.
- Deleting a link, changing a password or expiry date, and account settings are done by the user in the dashboard at https://linkinseconds.com/dashboard. No tool is called for those.
- When a file is refused, say what the tool answered in one sentence. Do not retry the same file.
