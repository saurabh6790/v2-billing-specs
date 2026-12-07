# 233 — Send a team's customer, address and contact to ERPNext without waiting for a subscription or invoice

**Status:** Done in frappe/central#1055 (merged 2026-12-07).

**Type:** AFK · **Milestone:** TD · **Priority:** P1 · **Size:** S · **Labels:** `type:feature` `priority:p1` `area:accounting-sync`
**Area:** `central/billing/ingester/customer.py` (`is_sync_allowed`, `has_billable_activity`), `central/billing/ingester/push.py` (`_require_sync_allowed`), `central/billing/doctype/billing_profile/billing_profile.js`, `central/public/js/accounting_sync.js`

## Problem

A team's customer, address and contact reach ERPNext only after the team has billable activity: an enabled subscription, a live invoice or a paid top-up (`customer.has_billable_activity`). Until then:

- the automatic sync skips the team, and
- the Billing Profile action Accounting › Send Now refuses it with "it has nothing billable yet".

Finance cannot prepare the customer in ERPNext before the first invoice, and an operator cannot send a complete profile by hand.

## What we want

| # | Decision |
|---|---|
| 1 | The customer sync no longer needs billable activity. A complete profile of a real team syncs its Customer, Address and Contact. |
| 2 | The sync still skips internal teams, staging trials and incomplete profiles. |
| 3 | The automatic sync starts when a profile becomes complete, and on each change to a synced field, as today. |
| 4 | Billing Profile shows a **Sync Customer** button for an operator while the sync is not Off. It sends the Customer, Address and Contact now, and shows each record's ERPNext id or the error. It does not wait for a subscription or an invoice. |
| 5 | The invoice and top-up syncs are unchanged: they still send only paid invoices and paid top-ups. |

## Acceptance criteria

- [ ] A team with a complete profile and no subscription, invoice or top-up gets its Customer, Address and Contact in ERPNext, from the automatic sync and from the button.
- [ ] An internal team, a staging trial and an incomplete profile are still refused, with the reason on screen.
- [ ] A failed step leaves a Billing Event and an Error Log on the profile, and the button shows the error.
- [ ] Tests stub the ERPNext connection.

## Notes

- The daily `sync_pending_profiles` sweep reads `billable_activity_of` to find pending teams. It changes with decision 1.
- Today the send actions sit in an Accounting group that shows only when the sync is not Off. The new button sits beside it, with a clear label.
