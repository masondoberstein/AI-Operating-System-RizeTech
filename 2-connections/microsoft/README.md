# Microsoft: what your AI OS can reach

If your company runs on Microsoft, your AI OS can connect to almost all of it: email, calendar, Teams, files, spreadsheets, decks, automations, apps, and Azure. This folder has one guide per tool, already set up and marked "not connected yet". When you want one, ask Claude "help me connect [tool]" and it follows that guide.

The main facts in these guides were checked against Microsoft's own documentation (Microsoft Learn) on 2026-12-02. Microsoft changes things often, so Claude rechecks a guide the first time it connects that tool.

## The three Microsoft websites

Microsoft is three separate places with one login.

| Website | What it's for | Who uses it |
|---|---|---|
| **Microsoft 365** (m365.cloud.microsoft) | Everyday work: Outlook, Teams, Word, Excel, PowerPoint, OneDrive, SharePoint, Copilot | Everyone |
| **Azure** (portal.azure.com) | Where apps, databases, and scheduled code run. Microsoft's version of Amazon Web Services | IT and builders |
| **Admin center** (admin.microsoft.com) | Who has an account, what licenses they have, billing | The account owner or IT |

**Power Platform** (Power Automate, Power Apps, Copilot Studio) sits between them. You open it from the Microsoft 365 app list.

## Words you'll hear

| Word | What it means | Closest thing you know |
|---|---|---|
| Tenant | Your company's whole Microsoft account | The company itself |
| Subscription | A billing account inside Azure | The card on file |
| Resource group | A folder for one project's pieces in Azure | A project folder |
| Resource | One thing in that folder: an app, a database, a scheduled job | A file in the folder |
| Entra ID | The list of people who can log in, and what they're allowed to do | Your company's login system |
| Role | What you can do in a folder: Reader (look), Contributor (build and change), Owner (also add people) | Viewer, Editor, Admin |
| Environment | A workspace inside Power Platform that holds flows, apps, and data | A workspace |
| Microsoft Graph | Microsoft's one API for most of Microsoft 365 | The door Claude uses |

## How Claude gets in

| Way in | What it opens | Guide |
|---|---|---|
| The Microsoft 365 connector in Claude (Settings, Connectors) | Outlook mail and calendar (including drafts and events), SharePoint files, Teams chats (reading, and starting a chat) | `microsoft-365/outlook.md` |
| Microsoft Graph through an app registration in Entra | Planner, To Do, OneNote, Bookings, plus everything the connector opens, with more control | `admin/entra.md` |
| Microsoft's Power Platform plugins for Claude Code (`microsoft/power-platform-skills`) | Power Automate, Power Apps, Dataverse, Power Pages | `power-platform/power-automate.md` |
| The Azure command line tool (`az login`) | Everything in Azure your role allows | `azure/azure-basics.md` |
| Making the file directly | Word, Excel, PowerPoint files, saved to OneDrive or SharePoint | `microsoft-365/word-excel-powerpoint.md` |

At work, IT decides which of these you're allowed to turn on. Ask them first. Each guide says what to ask for.

## What's in this folder

**`microsoft-365/`** Outlook, Teams, OneDrive, SharePoint, Word, Excel and PowerPoint, OneNote, Planner and To Do, Bookings, Forms, Copilot, and `microsoft-365/cant-connect.md` (the apps with no way in).

**`power-platform/`** Power Automate, Power Apps, Dataverse, Power Pages, Copilot Studio.

**`azure/`** The basics (subscriptions, folders, roles, signing in), App Service, Functions, databases.

**`admin/`** The admin center and Entra.

## What Claude can't reach

Loop, Whiteboard, and Visio have no real way in (Sway is not checked), Forms can't be created (only its answers read), and Clipchamp only moves video files. Details are in `microsoft-365/cant-connect.md`.

## Connect in this order

1. **Microsoft 365 connector** in Claude. Email, calendar, and files in a few clicks.
2. **Power Automate plugin**, if you want Claude to build automations.
3. **Azure sign in** (`az login`), if you'll host apps or run code.
4. **Graph app registration**, only when you need Planner, To Do, OneNote, or Bookings.

Each step that touches company data needs IT's okay first.
