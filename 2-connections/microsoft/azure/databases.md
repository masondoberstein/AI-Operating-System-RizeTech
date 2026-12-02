# Tool: Azure databases and storage

## What it is
Places to keep data: Azure Database for PostgreSQL, Azure SQL, and Storage accounts for files.

## What I use it for
- Give an app a real database
- Store files an app makes

## How it's connected
Through `az` (see `azure-basics.md`).

## What Claude can do with it
- Read: Databases, tables, stored files (with the right role)
- Create or update: New databases, data
- Never do without asking: Create a database (they cost money even when idle), delete data

## Things to know
- Reading the data inside a database is often a separate permission from managing the server.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
