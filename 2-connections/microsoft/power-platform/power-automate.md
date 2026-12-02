# Tool: Power Automate

## What it is
Microsoft's drag and drop automations, like n8n or Zapier. A flow runs when something happens (an email arrives, a form is submitted) or on a schedule.

## What I use it for
- Describe an automation in plain words and have Claude build the flow
- Find out why a flow failed
- List every flow and what it does

## How it's connected
Microsoft's official Claude Code plugins, `microsoft/power-platform-skills`. In Claude Code:

```
/plugin marketplace add microsoft/power-platform-skills
/plugin install power-automate@power-platform-skills
```

Needs Node.js 18 or newer and the Azure CLI. Sign in to Azure once (see `../azure/azure-basics.md`), and the plugin uses that login. Restart Claude Code after installing.

It comes with Microsoft's FlowAgent server (create, edit, run, debug flows) and Microsoft Learn search.

## What Claude can do with it
- Read: Flows, run history, connections
- Create or update: New flows and edits (it validates before saving, and keeps a backup)
- Never do without asking: Delete a flow, turn on a flow that emails or messages people, run a flow on real data

## Things to know
- Microsoft's plugins can send usage data to Microsoft by default, and when you're signed in it can include your organization and tenant IDs. Ask Claude to "turn off telemetry" if your company wants it off.
- Added by Microsoft on 2026-07-09.
- Flows live in an environment. Claude asks which one the first time.
- Some connectors need a premium Power Automate license.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
