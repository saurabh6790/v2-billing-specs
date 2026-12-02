# 201 — A Commitment has no validation: no start date gives a discount with no end

**Type:** AFK · **Milestone:** LA · **Priority:** P2 · **Size:** S · **Labels:** `type:bug` `priority:p2` `area:commitment`
**Area:** central/billing/doctype/commitment/, central/billing/catalog/commitments.py
**Source:** [billing leak audit](../billing-leak-audit.md), 23 Nov 2026 (code at central `b581679c`). Same class as the press finding "partner discount stays after the partner becomes inactive".

## Problem

The `Commitment` controller is empty (`commitment.py`). The DocType does not make `started_at`, `term_months`, `floor` or `discount_pct` mandatory.

- With no `started_at`, `active_commitment` skips the term check (`commitments.py:35-40`). The discount applies to every invoice with no end date.
- `discount_pct` has no upper limit. A value above 100 makes the taxable base negative (`generate.py`, `_rate`).
- Two Active commitments for one team are allowed. `active_commitment` uses whichever row `get_value` returns first.
- An Active commitment whose term ended stays Active. The date check hides it, but reports that count Active rows are wrong.

Only a System Manager can create a Commitment, so each case needs an operator mistake.

## What we want

- `started_at`, `term_months`, `floor` and `discount_pct` are mandatory. `discount_pct` is above 0 and below 100. `term_months` is at least 1.
- One Active commitment per team.
- A daily job moves a commitment whose term ended to a closed status.

## Acceptance criteria

- [ ] Each invalid value is refused on save, with a clear message.
- [ ] A second Active commitment for a team is refused.
- [ ] A commitment past its term is closed by the daily job and gives no discount.
- [ ] A data patch reports or fixes existing rows that break these rules.
