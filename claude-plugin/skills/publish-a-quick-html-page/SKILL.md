---
name: publish-a-quick-html-page
description: Write a small HTML page and publish it as a live link. Use when the user asks for a quick web page, landing page, invitation, one-page site or HTML demo they can share.
---

# Publish a quick HTML page

## When to use

"Make a page for my event and give me the link", "Turn this into a web page", "Publish this HTML".

## Steps

1. Write ONE self-contained HTML file: CSS and JavaScript inline, no build step, images as external https URLs or inline SVG. Keep it small.
2. Tell the user in one line that the page will be public to anyone with the link, then publish it.
3. Call `upload_file` with `filename` ending in `.html` and the complete page in `content`. One page per call.
4. HTML pages are published alone: they are not taken inside albums.
5. Do not put sign-in forms, password fields or payment forms on the page: such pages are held for review.
6. To change the page, publish a new version as a new link. Replacing a file is done in the dashboard.

## Output

One sentence with the live link. If the tool says the page is being reviewed, say it goes live once that is done.
If the tool says HTML pages are not available on the account, say so in one sentence and stop.

## Always

- Only the connected account's own links and albums. If a link or album is not found, say so; do not try other slugs.
- A link is public: anyone who has the URL can open it, and it is not listed anywhere. Say this once if the file looks private.
- If a result is unclear or a call timed out, call `list_links` before sending anything again, so no duplicate is made.
- Deleting a link, changing a password or expiry date, and account settings are done by the user in the dashboard at https://linkinseconds.com/dashboard. No tool is called for those.
- When a file is refused, say what the tool answered in one sentence. Do not retry the same file.
