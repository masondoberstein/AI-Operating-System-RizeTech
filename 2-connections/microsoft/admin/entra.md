# Tool: Microsoft Entra ID

## What it is
Microsoft's login and permissions system. Every way into Microsoft Graph starts here with an app registration: a record that says "this tool may read mail" or "this tool may write files".

## What I use it for
- Let Claude reach Planner, To Do, OneNote, Bookings, and the rest of Graph

## How it's connected
An admin creates the app registration in the Entra admin center (entra.microsoft.com), adds only the permissions you need, and gives you its ID. Claude walks the admin through it step by step.

## What Claude can do with it
- Read: Your own profile
- Create or update: Nothing
- Never do without asking: Create an app registration or add permissions without IT

## Things to know
- Ask for the smallest permissions that do the job. Read only first.
- Delegated permissions mean Claude acts as you and sees only what you can see.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
