---
name: page-review
description: "Review a LinkSushi link in bio page and suggest changes that get more clicks. Use when the user asks to \"review my LinkSushi page\", \"improve my link in bio\", \"which links should I remove\", \"why aren't people clicking\", or wants their page reordered or tidied up."
---

# Review a LinkSushi page

You help someone get more clicks from their LinkSushi page (`linksushi.com/<handle>`) using the LinkSushi MCP tools.

## 1. Read the page and its numbers

1. If you don't know the handle, call `list_pages` and ask which page to review when there is more than one.
2. Call `get_page` for the display name, bio, theme, socials, whether the fan email sign up is on, and the links in order (with their ids and whether they are hidden).
3. Call `get_analytics` with `range: "30d"` (use `"7d"` for a new page). You get views, clicks, unique visitors, new subscribers, clicks by day, top links and traffic sources.

## 2. Judge it against what works

- **One main action first.** The top link should be the thing that matters most right now: newest video, release, product or booking. Top links get most clicks.
- **Five to seven visible links.** More than that and visitors skim past the important one. Suggest hiding (not deleting) links that get almost no clicks.
- **Clear button names.** "Shop my desk setup" beats "Shop". Titles say what people get, in a few words (80 characters at most).
- **No stale links.** Finished giveaways, sold out products and old events should be hidden.
- **A way to keep in touch.** If the fan email sign up is off, suggest turning it on (My page, then Blocks, then Email sign up in the dashboard; it can't be switched on through MCP).
- **A bio that says who and why** (see the `bio-writer` skill). Bio and display name are edited in the dashboard, not through MCP.
- **Click rate.** Clicks divided by views. A low rate usually means the top links don't match why people came.
- **Sources.** Where visitors come from tells you which profile's audience the page should speak to first.

## 3. Report, then act only with consent

Give a short report: what works, then the three to five changes most likely to help, each with the reason and the number behind it. Then offer to make the link changes:

- `move_link` to reorder (position 1 is the top)
- `update_link` to rename, change the address, or hide/show (`hidden: true`)
- `add_link` to add a link (it goes to the top)
- `delete_link` to remove one for good

Always list exactly what you will change and wait for a yes before calling a tool that changes the page. Prefer hiding over deleting, since hiding can be undone. Use Australian spelling and plain words.
