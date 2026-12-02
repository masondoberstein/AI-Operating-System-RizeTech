# Tool: OneDrive

## What it is
Your personal file storage. Like My Drive in Google Drive. Only you see what's in it unless you share something.

## What I use it for
- Find and read your files
- Save files Claude makes (decks, docs, spreadsheets)

## How it's connected
Pick one:
- **Claude's Microsoft 365 connector** (claude.ai, Settings, Connectors). Fastest. Sign in with your work account. Your company's Microsoft admin may need to approve it. Its file tools are built for SharePoint. Whether they reach your personal OneDrive is not checked. Graph does.
- **Microsoft Graph** through an app registration (see `../admin/entra.md`) for full control.
- **`Softeria/ms-365-mcp-server`** (open source, MIT) if you want an MCP server you run yourself.

Graph permission: Files.ReadWrite.

## What Claude can do with it
- Read: Files and folders in your OneDrive
- Create or update: New files, new versions of files
- Never do without asking: Delete files, share files with anyone

## Things to know
- If OneDrive syncs to your computer, Claude can also read the synced folder directly, no connection needed.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
