# Tool: Bookings

## What it is
Microsoft's scheduling page, like Calendly. Customers or coworkers pick a time with you.

## What I use it for
- See who booked what
- Check open slots

## How it's connected
Microsoft Graph through an app registration in Entra (see `../admin/entra.md`). Ask IT to approve the permission named below.

Graph permissions: Bookings.Read.All (reading), Bookings.ReadWrite.All (changes).

## What Claude can do with it
- Read: Booking pages, services, appointments
- Create or update: Appointments
- Never do without asking: Cancel or move anyone's appointment

## Things to know
-

## Last checked
Not connected yet. Main facts checked against Microsoft Learn on 2026-12-02. Claude rechecks everything the first time it connects.
