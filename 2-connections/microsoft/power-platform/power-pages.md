# Tool: Power Pages

## What it is
Microsoft's website builder for sites that people outside the company can log into.

## What I use it for
- Build a customer or partner portal

## How it's connected
Microsoft's official Claude Code plugins, `microsoft/power-platform-skills`. In Claude Code:

```
/plugin marketplace add microsoft/power-platform-skills
/plugin install power-pages@power-platform-skills
```

Needs Node.js, the Power Platform CLI (PAC) and the Azure CLI. Claude checks for them and walks you through sign in. Restart Claude Code after installing.

## What Claude can do with it
- Read: Sites, pages, settings
- Create or update: Pages, settings
- Never do without asking: Activate or publish a site, change who can see it

## Things to know
- Microsoft's plugins can send usage data to Microsoft by default, and when you're signed in it can include your organization and tenant IDs. Ask Claude to "turn off telemetry" if your company wants it off.
- Power Pages has its own licensing.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
