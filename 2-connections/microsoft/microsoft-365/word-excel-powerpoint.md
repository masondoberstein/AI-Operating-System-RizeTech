# Tool: Word, Excel, and PowerPoint

## What it is
The documents, spreadsheets, and slide decks everyone uses.

## What I use it for
- Build a deck, a document, or a spreadsheet from your notes
- Read and summarize files people send you
- Update numbers in an existing spreadsheet

## How it's connected
Claude makes the actual file (.docx, .xlsx, .pptx) on your computer, then uploads it to SharePoint (Claude's Microsoft 365 connector has an upload tool) or to OneDrive through Graph. For Excel files already in OneDrive, Graph can also read and write cells directly (permission: Files.ReadWrite).

## What Claude can do with it
- Read: Any Word, Excel, or PowerPoint file it can reach
- Create or update: New files, and edits saved as a new version
- Never do without asking: Overwrite a file someone else is editing, delete files

## Things to know
- You open the finished file in Word, Excel, or PowerPoint like any other file.
- Company templates: drop one in `1-context/inbox/` and Claude builds from it.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
