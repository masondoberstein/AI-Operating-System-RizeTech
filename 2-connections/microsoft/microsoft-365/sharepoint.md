# Tool: SharePoint (and Lists)

## What it is
The company's shared file storage, plus simple internal web pages. Like Shared drives in Google Drive. Microsoft Lists also live here.

## What I use it for
- Find company documents and policies
- Read and update a List
- Save files to a team site

## How it's connected
Pick one:
- **Claude's Microsoft 365 connector** (claude.ai, Settings, Connectors). Fastest. Sign in with your work account. Your company's Microsoft admin may need to approve it. It can search, upload, update, move, rename, and delete files and folders.
- **Microsoft Graph** through an app registration (see `../admin/entra.md`) for full control.
- **`Softeria/ms-365-mcp-server`** (open source, MIT) if you want an MCP server you run yourself.

Graph permissions: Sites.Read.All (reading) or Sites.ReadWrite.All. IT can limit it to one site with Sites.Selected.

## What Claude can do with it
- Read: Sites, document libraries, files, Lists
- Create or update: Files, List items
- Never do without asking: Delete files or List items, change site permissions

## Things to know
- Ask IT for Sites.Selected so Claude only sees the sites you name.
- Teams channel files live here.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
