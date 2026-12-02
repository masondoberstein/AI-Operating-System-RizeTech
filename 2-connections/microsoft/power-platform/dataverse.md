# Tool: Dataverse

## What it is
The database behind Power Apps and Power Automate.

## What I use it for
- Design tables for an app
- Query data in plain words

## How it's connected
Maintained by Microsoft in `microsoft/Dataverse-skills`, installed through the `microsoft/power-platform-skills` marketplace. In Claude Code:

```
/plugin marketplace add microsoft/power-platform-skills
/plugin install dataverse@power-platform-skills
```

Restart Claude Code, then ask Claude "Connect to Dataverse". It installs what it needs and walks you through sign in.

Microsoft's quick installer skips this one on purpose. Install it by name.

## What Claude can do with it
- Read: Tables, columns, rows
- Create or update: Tables, columns, rows
- Never do without asking: Delete tables or rows, change security roles

## Things to know
- Dataverse isn't on Microsoft's list of plugins that send usage data. Claude checks when it connects.
- IT has to approve the Dataverse MCP server for your company and for each environment.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
