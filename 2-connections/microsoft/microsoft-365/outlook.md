# Tool: Outlook (email, calendar, contacts)

## What it is
Microsoft's email, calendar, and contacts app.

## What I use it for
- Find emails and summarize threads
- Draft replies for you to send
- Check your calendar and find open times

## How it's connected
Pick one:
- **Claude's Microsoft 365 connector** (claude.ai, Settings, Connectors). Fastest. Sign in with your work account. Your company's Microsoft admin may need to approve it. It can search and read mail, create drafts, and create, update, and answer calendar events.
- **Microsoft Graph** through an app registration (see `../admin/entra.md`) for full control.
- **`Softeria/ms-365-mcp-server`** (open source, MIT) if you want an MCP server you run yourself.

Graph permissions: Mail.ReadWrite, Calendars.ReadWrite (ask for Mail.Read and Calendars.Read if you only want reading).

## What Claude can do with it
- Read: Emails, attachments, calendar events, contacts
- Create or update: Email drafts, calendar events
- Never do without asking: Send any email, accept or decline an invite, delete anything

## Things to know
- Shared mailboxes need their own permission from IT.
- Drafts land in your Outlook Drafts folder. You press send.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
