---
name: make-a-qr-code-for-a-link
description: Give the user a QR code for one of their Link in Seconds links or albums. Use when the user asks for a QR code for a file, a link or an album.
---

# Make a QR code for a link

## When to use

The user wants a QR code that opens a file, link or album: for a poster, a slide, a menu, a business card.

## Steps

1. If the file is not published yet, publish it first (`upload_file` for one file, `create_album` for several).
2. The result of every publish holds `qr_url`: a PNG image of the QR code for that link. Use it as it is.
3. For a link that already exists, call `list_links` to find it. Its QR image is `https://linkinseconds.com/api/qr?slug=<slug>&format=png`.
4. Do not draw or generate a QR code yourself: a generated picture may not scan. Always use the QR image from Link in Seconds.

## Output

The link, then the QR image (or its URL) on the next line. One sentence that scanning it opens the link on a phone.

## Always

- Only the connected account's own links and albums. If a link or album is not found, say so; do not try other slugs.
- A link is public: anyone who has the URL can open it, and it is not listed anywhere. Say this once if the file looks private.
- If a result is unclear or a call timed out, call `list_links` before sending anything again, so no duplicate is made.
- Deleting a link, changing a password or expiry date, and account settings are done by the user in the dashboard at https://linkinseconds.com/dashboard. No tool is called for those.
- When a file is refused, say what the tool answered in one sentence. Do not retry the same file.
