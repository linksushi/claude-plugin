---
description: "A plain English report on a LinkSushi page for the last 7 days, or the number of days the user asks for: views, clicks, click rate, top links, where visitors came from and new subscribers."
---

# LinkSushi report

The user may name the page they want, and how many days back to look. When they don't, report on the last 7 days.

1. If the user didn't name a page, call list_pages. With one page, use it. With several, report on each live page, or ask which one.
2. Call get_analytics for that page and range. Call it again for the period before, of the same length, to show the change.
3. Write the report, short and in plain English:
   - **Headline:** views, clicks and click rate (clicks divided by views), and how each moved on the period before.
   - **Top links:** the three most clicked, with their clicks and share.
   - **Where visitors came from:** the top sources.
   - **New subscribers** from the fan email sign up.
   - **One suggestion** backed by a number, for example moving a link that gets clicks but sits low on the page. Offer to make it with the LinkSushi tools, and only change the page after the user says yes.

Use Australian spelling. Don't invent numbers: if a figure isn't in the tool result, leave it out.
