# 195 — A paid top-up does not record the GST state it was paid in

**Type:** AFK · **Milestone:** TD · **Priority:** P3 · **Size:** S · **Labels:** `type:bug` `priority:p3` `area:tax`
**Area:** central/billing/revenue/tax.py (`TaxNames.paid_label`), the top-up booking in central/billing/credits, central/billing/ingester/gst.py
**Source:** review of #193 part B, PR #711 (14 Nov 2026), decision 1a.

## Problem

Wallet history names the GST paid on a top-up from its own stored `tax_amount`, so the amount and the rate never change. The IGST or CGST + SGST split, though, comes from the team's billing state today. When a team moves state, or adds a state for the first time, every older top-up changes from "IGST 18%" to "CGST 9% + SGST 9%" (or back). The top-up advance was filed with the state at payment time, so the label can disagree with the filing. #709 fixed the same problem for invoices with `Invoice.gst_state` and `gst_state_recorded`.

## What we want

A top-up records the team's GST state when it is paid, the same way an invoice records it at issue. Wallet history names the split from that recorded state. Top-ups paid before this change keep today's behaviour, or a backfill takes the state from the filed advance.

## Acceptance criteria

- [ ] A paid INR top-up with GST records the team's state (blank state recorded as such) at the time it is booked.
- [ ] `credit_ledger` names a top-up's split from its recorded state; a later change to the team's state does not change it.
- [ ] The top-up advance's place of supply and the recorded state always agree.
- [ ] Docs: `docs/content/billing/invoices.md` and ARCHITECTURE.md "How tax is named" say the split is kept (PR #711 reworded them to say it follows the state today).
- [ ] No amount that is charged, collected or filed changes.
