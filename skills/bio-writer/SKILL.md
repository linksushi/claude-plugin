---
name: bio-writer
description: "Write a short bio and clear link button names for a LinkSushi page or any social profile. Use when the user asks to \"write my bio\", \"fix my link in bio\", \"what should my buttons say\", \"rewrite my Instagram bio\", or is setting up a new LinkSushi page."
---

# Write a bio that gets clicks

A good bio answers three questions in a line or two: who you are, what people get from you, and why they should tap the link.

## Ask first (only what you don't know)

- Who they are: creator, business or brand, or an agency making a page for a client.
- What they make or sell, and for whom.
- The one thing they want visitors to do this month.

If the LinkSushi MCP tools are connected, call `get_page` to read the current display name, bio and links instead of asking.

## Limits

- **LinkSushi bio:** 160 characters (80 during first setup).
- **Display name:** 60 characters.
- **Link titles:** 80 characters, but aim for under 30 so they fit on one line on a phone.
- **Instagram bio:** 150 characters. **TikTok bio:** 80 characters.

## Write

Give three options for the bio, each a different angle (plain, playful, results), and count the characters for each. Then suggest button names for their links: start with a verb or the thing people get ("Watch the tiny flat tour", "Shop my desk setup", "Book a shoot"), never "Click here" or "My website".

The bio and display name are changed in the LinkSushi dashboard (My page, then Profile). Link titles can be changed for them with `update_link` once they say yes. Use Australian spelling, no hype, no emojis unless they ask.
