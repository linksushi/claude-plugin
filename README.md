# LinkSushi for Claude

Run your free LinkSushi link in bio page from Claude. Add, edit, reorder, hide and delete links, change your page, make QR codes, read your views, clicks and scans, get a review of your page and a bio that gets clicks.

> "Add my new video to the top of my LinkSushi page."
> "Which of my links got the most clicks this week?"
> "Make a QR code for my menu and show me its scans."

## What's inside

| | |
| --- | --- |
| **LinkSushi connector** | Sign in with your LinkSushi account. Claude only reaches the pages in workspaces you belong to. |
| **page-review** skill | Reads your page and its numbers, suggests what to move, rename or hide, and makes the changes when you say yes. |
| **bio-writer** skill | Three bio options within LinkSushi's limits, plus clear names for your buttons. |
| **linksushi-report** command | Views, clicks, click rate, top links, sources and new subscribers for the week, in plain English. |

### Tools

| Tool | What it does | Changes your page |
| --- | --- | --- |
| `list_pages` | Pages in every workspace you're in | No |
| `get_page` | A page's details and its links, in order | No |
| `get_analytics` | Views, clicks, unique visitors, subscribers, clicks by day, top links, sources | No |
| `update_page` | Name, bio, socials, template and colours, sign up box | Yes |
| `set_page_status` | Publishes or unpublishes a page | Yes |
| `import_linktree` | Copies a Linktree page into LinkSushi | Yes |
| `add_link` | Adds a link to the top | Yes |
| `update_link` | Renames, changes the address, hides or shows a link | Yes |
| `move_link` | Moves a link to a position (1 is the top) | Yes |
| `delete_link` | Removes a link for good | Yes |
| `list_templates` | Your saved page templates | No |
| `save_template` | Saves a page template | Yes |
| `delete_template` | Deletes a page template | Yes |
| `list_qr_codes` | Your QR codes | No |
| `get_qr_code` | One QR code and where it points | No |
| `create_qr_code` | A QR code for a page, a link, any address or a survey | Yes |
| `update_qr_code` | Changes where a code points, its colours, or pauses it | Yes |
| `delete_qr_code` | Removes a QR code for good | Yes |
| `get_qr_analytics` | Scans by day, devices and survey answers | No |

Changes need an owner or editor role in the page's workspace. Viewers can read only.

## Getting started

Find LinkSushi in the Claude directory and connect it, then sign in with your LinkSushi account. You need a LinkSushi page; it's free.

## Privacy and support

The connector only sees the pages in workspaces you belong to, and only changes them when you have editor access. The privacy policy, help pages and support contact are linked from the plugin's listing.

LinkSushi is made by SearchFIT.
