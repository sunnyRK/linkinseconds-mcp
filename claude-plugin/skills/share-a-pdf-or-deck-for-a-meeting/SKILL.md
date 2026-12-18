---
name: share-a-pdf-or-deck-for-a-meeting
description: Publish a PDF or slide deck as a link for a meeting and later report who read it. Use when the user wants to send a proposal, deck, report or handout before or after a meeting.
---

# Share a PDF or deck for a meeting

## When to use

The user has a PDF, a slide deck or a report for a meeting, a client or a class and wants a link instead of an email attachment.

## Steps

1. Call `upload_file` with the attached PDF or deck in `file`, as it is. Set `title` to the document's name if the user gave one.
2. Several documents for the same meeting (deck plus handout plus agenda): call `create_album` with all of them, so there is one link.
3. Give the link and mention the QR code (`qr_url`), which is handy on a slide or a printed agenda.
4. After the meeting, when the user asks how it went, call `get_link_analytics` for that link: views, unique visitors and how many pages were read.

## Output

Before the meeting: the link in one sentence, then one line offering the QR code.
After the meeting: views, unique visitors and pages read, exactly as the tool returned them.

## Always

- Only the connected account's own links and albums. If a link or album is not found, say so; do not try other slugs.
- A link is public: anyone who has the URL can open it, and it is not listed anywhere. Say this once if the file looks private.
- If a result is unclear or a call timed out, call `list_links` before sending anything again, so no duplicate is made.
- Deleting a link, changing a password or expiry date, and account settings are done by the user in the dashboard at https://linkinseconds.com/dashboard. No tool is called for those.
- When a file is refused, say what the tool answered in one sentence. Do not retry the same file.
