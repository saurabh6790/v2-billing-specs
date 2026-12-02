# 196 — A customer cannot email or forward an invoice

**Type:** HITL · **Milestone:** — · **Priority:** P3 · **Size:** M · **Labels:** `type:feature` `priority:p3` `area:invoices`
**Area:** `dashboard/src/pages/billing/BillingInvoicesPage.vue` (invoice panel actions), `central/billing/api/dashboard/`, notification suite
**Source:** [MC-06](../central-billing-teardown/12-problem-discovery/missing-capabilities.md) in the central billing teardown. Split out of #170, which removed the disabled "Email invoice" button.

## Problem

A customer's accounts team often needs the invoice in its own mailbox. Today the only way is to download the PDF and send it by hand. Billing mail goes to one address only.

## What we want

From the invoice panel, a billing manager can send the issued invoice PDF to an address they enter. A team can also name extra addresses that get every invoice.

**Who it affects:** Customers whose finance team is not the account owner.

**Why it matters:** Fewer "send me the invoice" tickets, and invoices that reach the people who pay them.

## Open questions

- Who may send: billing managers only, or anyone who can view billing?
- Extra recipients: per team, with a limit on how many?
- Rate limit per invoice, so the action cannot be used to send mail in bulk.
- Only issued invoices have a PDF (from ERPNext); the action is hidden until then.

## Acceptance criteria

- [ ] An issued invoice can be emailed to an entered address from its panel.
- [ ] The mail carries the PDF the Download button gives.
- [ ] Sending is limited per invoice and recorded on the invoice.

## Dependencies

None.
