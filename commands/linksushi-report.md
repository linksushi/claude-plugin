---
name: linksushi-report
description: "A plain English report on a LinkSushi page for the last 7 days (or a range you give): views, clicks, click rate, top links, where visitors came from and new subscribers."
arguments:
  - name: handle
    description: The page name, as in linksushi.com/<handle> (optional when you have one page)
    required: false
  - name: range
    description: "Days back, for example 7d, 30d or 90d (default: 7d)"
    required: false
---

# LinkSushi report

1. If no handle was given, call `list_pages`. With one page, use it; with several, report on each live page, or ask which one.
2. Call `get_analytics` with the handle and range (default `7d`). Call it again for the previous period of the same length if you need the change.
3. Write the report, short and in plain English:
   - **Headline:** views, clicks and click rate (clicks divided by views), and how each moved on the period before.
   - **Top links:** the three most clicked, with their clicks and share.
   - **Where visitors came from:** the top sources.
   - **New subscribers** from the fan email sign up.
   - **One suggestion** backed by a number, for example moving a link that gets clicks but sits low on the page. Offer to make it with the LinkSushi tools, and only change the page after the user says yes.

Use Australian spelling. Don't invent numbers: if a figure isn't in the tool result, leave it out.
