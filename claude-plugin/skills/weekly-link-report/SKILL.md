---
name: weekly-link-report
description: Summarize how all of the user's links did over the last week or another period. Use when the user asks for a weekly report, a summary of views, or which link got the most views.
---

# Weekly link report

## When to use

"How did my links do this week?", "Give me a weekly report", "Which link got the most views?"

## Steps

1. Call `get_account_analytics` with `range` `7d` (or `14d`, `30d`, `90d`, `all` when the user names another period).
2. For a closer look at the top link, call `get_link_analytics` for it with the same range.
3. Use only the numbers the tools returned. If there were no views, say so plainly.

## Output

- Total views and unique visitors, and the change against the period before if the tool gave it
- Top 3 links with their views and URLs
- Top countries and devices
- The busiest day or hour

Keep it under 10 lines. No advice unless the user asks for it.

## Always

- Only the connected account's own links and albums. If a link or album is not found, say so; do not try other slugs.
- A link is public: anyone who has the URL can open it, and it is not listed anywhere. Say this once if the file looks private.
- If a result is unclear or a call timed out, call `list_links` before sending anything again, so no duplicate is made.
- Deleting a link, changing a password or expiry date, and account settings are done by the user in the dashboard at https://linkinseconds.com/dashboard. No tool is called for those.
- When a file is refused, say what the tool answered in one sentence. Do not retry the same file.
