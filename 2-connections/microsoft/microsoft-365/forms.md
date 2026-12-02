# Tool: Forms

## What it is
Surveys, quizzes, and sign up forms.

## What I use it for
- Get new form answers into a spreadsheet or your AI OS

## How it's connected
There is no API to create a form. To read the answers, Claude builds a Power Automate flow that runs each time someone submits (see `../power-platform/power-automate.md`), or you export answers to Excel.

## What Claude can do with it
- Read: Form answers, through a Power Automate flow or an Excel export
- Create or update: Nothing in Forms itself
- Never do without asking: Turn on a flow that emails or messages people when a form is submitted

## Things to know
- You make the form yourself in Forms. Claude can write the questions for you to paste in.

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
