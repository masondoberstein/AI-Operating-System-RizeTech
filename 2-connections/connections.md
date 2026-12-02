# Connections

The tools and software your AI OS can reach, and whether each one is connected yet. This list is yours: it only holds the software you actually use, however many that is.

`/onboard` starts it from what you tell it. Add to it any time by asking Claude "help me connect [tool]." After each connection, Claude saves a short guide in `2-connections/` (from `_tool-guide-template.md`) so it never has to figure that tool out twice.

| Tool | What you use it for | How it's connected | Status | Last checked |
|---|---|---|---|---|
| _filled in from your answers_ | | | not yet connected | |

**How it's connected** is one of: a Claude connector (turned on in Claude settings), an MCP server, an API key (the value lives in `.env` only), an export (a file you save into this folder), or not yet connected.

## Microsoft

If your company runs on Microsoft, the guides are already set up in `2-connections/microsoft/`, one per tool, all marked not yet connected. Start with `microsoft/README.md`: the three Microsoft websites, the words you'll hear, how Claude gets in, what it can't reach, and the order to connect things. When you connect one, add its row to the table above.
