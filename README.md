# LinkSushi for Claude

Run your free [LinkSushi](https://linksushi.com) link in bio page from Claude. Add, edit, reorder, hide and delete links, read your views, clicks and traffic sources, get a review of your page and a bio that gets clicks.

> "Add my new video to the top of my LinkSushi page."
> "Which of my links got the most clicks this week?"
> "Hide the giveaway link, it's finished."

## What's inside

| | |
| --- | --- |
| **MCP server** | `https://linksushi.com/api/mcp`. Sign in with your LinkSushi account (OAuth), no keys to copy. |
| **page-review** skill | Reads your page and its numbers, suggests what to move, rename or hide, and makes the changes when you say yes. |
| **bio-writer** skill | Three bio options within LinkSushi's limits, plus clear names for your buttons. |
| **/linksushi-report** | Views, clicks, click rate, top links, sources and new subscribers for the week, in plain English. |

### MCP tools

| Tool | What it does | Changes your page |
| --- | --- | --- |
| `list_pages` | Pages in every workspace you're in | No |
| `get_page` | A page's details and its links, in order | No |
| `get_analytics` | Views, clicks, unique visitors, subscribers, clicks by day, top links, sources | No |
| `add_link` | Adds a link to the top | Yes |
| `update_link` | Renames, changes the address, hides or shows a link | Yes |
| `move_link` | Moves a link to a position (1 is the top) | Yes |
| `delete_link` | Removes a link for good | Yes |

Changes need an owner or editor role in the page's workspace. Viewers can read only.

## Install

**Claude (web and desktop):** find LinkSushi in the directory and connect, or add a custom connector with `https://linksushi.com/api/mcp`.

**Claude Code:**

```bash
/plugin marketplace add linksushi/claude-plugin
/plugin install linksushi@linksushi
```

Or just the MCP server: `claude mcp add --transport http linksushi https://linksushi.com/api/mcp`

You need a LinkSushi page. It's free: [claim yours](https://linksushi.com/claim/).

## Privacy and support

The server only sees the pages in workspaces you belong to, and only changes them when you have editor access. See the [privacy policy](https://linksushi.com/privacy-policy/). Help: [linksushi.com/help](https://linksushi.com/help/) or hi@linksushi.com.

LinkSushi is made by [SearchFIT](https://searchfit.ai).
