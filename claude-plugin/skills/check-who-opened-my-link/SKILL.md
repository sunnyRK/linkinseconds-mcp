---
name: check-who-opened-my-link
description: Report how a shared link did, with views, unique visitors, time spent, pages read, countries and devices. Use when the user asks whether someone opened a link or how many views it has.
---

# Check who opened my link

## When to use

"Did anyone open my proposal?", "How many views does my link have?", "Did they read the whole PDF?"

## Steps

1. If the user gave the link or its slug, call `get_link_analytics` with it. Default range is the last 30 days; use `7d`, `14d`, `90d` or `all` when the user names a period.
2. If the user described the link ("my proposal", "the last one"), call `list_links` first and pick the match. If two links could match, ask which one.
3. Report only the numbers the tool returned. Zero views is a valid answer. Never estimate or invent a number.
4. Analytics shows counts, countries and devices. It does not name people unless the link collects emails; do not guess who a viewer is.

## Output

A short summary, most useful number first:

- Views and unique visitors in the period
- Average time on the file, and for a PDF how far readers got
- Top countries and devices, if there are views
- The busiest day or hour, if the tool gave one

End with the link itself.

## Always

- Only the connected account's own links and albums. If a link or album is not found, say so; do not try other slugs.
- A link is public: anyone who has the URL can open it, and it is not listed anywhere. Say this once if the file looks private.
- If a result is unclear or a call timed out, call `list_links` before sending anything again, so no duplicate is made.
- Deleting a link, changing a password or expiry date, and account settings are done by the user in the dashboard at https://linkinseconds.com/dashboard. No tool is called for those.
- When a file is refused, say what the tool answered in one sentence. Do not retry the same file.
