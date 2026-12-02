# Tool: Azure basics

## What it is
Microsoft's cloud: where apps, databases, and scheduled code run.

## What I use it for
- Host an app with a link people open
- Run code on a schedule
- Keep a database

## How it's connected
The Azure command line tool. Install it (Mac: `brew install azure-cli`, Windows: the installer from Microsoft), then:

```
az login --tenant <your company's tenant ID>
```

Get the tenant ID from IT (it's also shown in the Azure portal under Microsoft Entra ID).

If sign in fails with "Found multiple accounts with the same username", your email also belongs to an old personal Microsoft account. Run `az account clear`, then sign in again with `--tenant`.

Microsoft also publishes an Azure MCP server, in its MCP catalog (`microsoft/mcp`).

## What Claude can do with it
- Read: Subscriptions, resource groups, resources, costs
- Create or update: Only inside the folders your role allows
- Never do without asking: Create anything that costs money, delete anything, change who has access

## Things to know
- Check what you have: `az account list` and `az role assignment list --assignee <your email> --all`.
- At work, ask IT for Contributor on one resource group for your project. That's all you need.
- Some subscriptions have no spending limit. Claude checks the price and asks before creating anything.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
