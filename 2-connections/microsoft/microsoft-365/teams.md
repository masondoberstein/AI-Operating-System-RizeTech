# Tool: Teams

## What it is
Chat, channels, and meetings. Files shared in a Teams channel are saved in SharePoint behind the scenes.

## What I use it for
- Summarize a channel or chat
- Find what was decided in a thread
- Pull meeting details

## How it's connected
Pick one:
- **Claude's Microsoft 365 connector** (claude.ai, Settings, Connectors). Fastest. Sign in with your work account. Your company's Microsoft admin may need to approve it. It can search chats, read channel messages, and start a chat. It has no tool for posting messages.
- **Microsoft Graph** through an app registration (see `../admin/entra.md`) for full control.
- **`Softeria/ms-365-mcp-server`** (open source, MIT) if you want an MCP server you run yourself.

Graph permissions: Chat.Read, ChannelMessage.Read.All (reading). Posting needs ChannelMessage.Send.

## What Claude can do with it
- Read: Chats, channel messages, meeting details
- Create or update: Messages, only if IT allows sending
- Never do without asking: Post or reply in any chat or channel, start a chat

## Things to know
- Meeting transcripts need the meeting organizer's settings to allow them.
- Channel files are in SharePoint, see `sharepoint.md`.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
