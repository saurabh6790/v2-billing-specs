# 210 — A customer cannot see or share how a metered charge was worked out

**Type:** AFK · **Milestone:** TD · **Priority:** P2 · **Size:** M · **Labels:** `type:feature` `priority:p2` `area:billing-ui`
**Area:** invoice draft, ERPNext attachment, console billing pages, billing API
**Source:** ADR 0028 point 5.

## What we want
- A usage statement per invoice with metered lines (per subject and day: value, bundle, billed, source, report), CSV and PDF, attached to the invoice and the ERPNext invoice.
- Console and API: the statement for any month or range.
- A read-only expiring share link scoped to one team and period.

## Dependencies
#207.
