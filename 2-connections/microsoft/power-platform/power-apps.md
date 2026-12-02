# Tool: Power Apps

## What it is
Microsoft's app builder. Canvas apps are drag and drop screens. Model driven apps are built around a database (Dataverse). Code apps are real React apps hosted by Microsoft.

## What I use it for
- Build a simple internal app from a description
- Change an existing app's screens

## How it's connected
Microsoft's official Claude Code plugins, `microsoft/power-platform-skills`. In Claude Code:

```
/plugin marketplace add microsoft/power-platform-skills
/plugin install canvas-apps@power-platform-skills
```

Needs the .NET 10 SDK installed first. Keep the app open in Power Apps Studio while Claude works on it. Claude walks you through sign in the first time. Restart Claude Code after installing.

Other app plugins: `model-apps`, `code-apps-preview`, `mobile-app` (private preview), `power-apps-mobile-extension`, `pcf`.

## What Claude can do with it
- Read: Apps, screens, data sources
- Create or update: New apps and screens
- Never do without asking: Publish or share an app with other people

## Things to know
- The model driven, mobile, and PCF plugins send usage data to Microsoft by default, and when you're signed in it can include your organization and tenant IDs. Ask Claude to "turn off telemetry" if your company wants it off.
- Many Power Apps features need a Power Apps license.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
