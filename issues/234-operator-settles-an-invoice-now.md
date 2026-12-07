# 234 — An operator settles one invoice now, with a payment method the team has

**Status:** Done in frappe/central#1056 (merged 2026-12-07).

**Type:** AFK · **Milestone:** TD · **Priority:** P1 · **Size:** M · **Labels:** `type:operations` `priority:p1` `area:operator-desk`
**Area:** `central/billing/doctype/invoice/invoice.js`, `central/billing/api/admin/`, `central/billing/payments/charges.py` (`pay_invoice`), `central/billing/payments/collection.py`

Takes over the "charge again" part of #167.

## Problem

An operator cannot settle a single invoice when it is needed. Collection charges an invoice only on its payment date and through the team's method order, and Desk has no action to charge it now.

- A team that wants to discontinue a subscription has invoices still due. Support cannot close them before the subscription ends.
- To test the money path (charge, webhook, ERPNext sync, refund), someone must wait for the payment date or call code in a console.

## What we want

| # | Decision |
|---|---|
| 1 | The Invoice form shows **Settle Now** for an operator when the invoice is Outstanding or Overdue and no charge is in flight. |
| 2 | The dialog lists the team's active payment methods and the wallet balance. The operator picks one method, or the wallet when it covers the amount, and gives a reason. |
| 3 | The action calls the existing charge path (`charges.pay_invoice(invoice, payment_method=...)`) and does not wait for the payment date. It writes a Payment Attempt, and the invoice becomes Paid only from the gateway's webhook, as for any charge. |
| 4 | A method that cannot be charged without the customer (above the silent-debit limit, or a mandate that needs a pre-debit notice) is shown with the reason and cannot be picked. The operator can send a payment link instead (#167). |
| 5 | Each use writes a Billing Event with the operator, the method and the reason. |
| 6 | After it is Paid, the ERPNext sync, Refund Part and Cancel and Refund work as for any paid invoice. |
| 7 | On a test site with gateway test keys, the same action lets a person check the charge, the sync and the refund end to end. |

## Acceptance criteria

- [ ] Settle Now on an Overdue invoice with a saved card creates one Payment Attempt and charges that card. The invoice is Paid after the webhook.
- [ ] A second click while the first charge is in flight is refused.
- [ ] Settling from the wallet books a Credit Ledger Entry and pays the invoice.
- [ ] A method that needs the customer cannot be picked, and the reason is shown.
- [ ] Only an operator sees and can call the action. A call for an invoice of another team through the console API is refused.
- [ ] Tests stub `get_adapter`.

## Not in scope

An invoice for the current month up to today, for a team that leaves in the middle of a month, is #235. It uses this action to collect.
