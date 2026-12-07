# 235 — Bill a team to date, in the middle of a month

**Type:** AFK · **Milestone:** TD · **Priority:** P1 · **Size:** L · **Labels:** `type:feature` `priority:p1` `area:invoicing`
**Area:** `central/billing/revenue/invoicing/` (`generate.py`, `lines.py`, `run.py`), `central/billing/revenue/usage_recount.py`, `usage_month.py`, `metered_lines.py`, `central/billing/catalog/commitments.py`, `central/billing/doctype/invoice/`
**Blocked by:** #234. Needs a short ADR before the build.

## Problem

A team that leaves in the middle of a month, or a test that needs an invoice now, cannot get an invoice up to today. Billing makes one invoice per team per month, on the 1st. An invoice for a part of a month would bill wrong today:

1. Fixed lines divide by the period's days, not the month's (`lines.py` `_period_bounds`), so a part of a month bills a whole month.
2. The month-end run and the retry always start on the 1st, and `_live_invoice` and `period_key` match exact dates only. Days already billed would be billed again, and `metered_lines.month_rows` has no invoice filter.
3. A billed month counts as closed (`usage_recount._is_billed`, `_closed_months`), so the rest of the month's usage goes to the next month, with that month's allowance and USD rate.
4. A partial period can miss a commitment floor (a permanent breach and clawback) or fall below the minimum invoice (fixed charges written off).
5. The hourly collection reads only last month's invoices, so a mid-month invoice waits until next month.

## What we want

| # | Decision |
|---|---|
| 1 | Invoice form and Team: **Bill to Date** for an operator. It drafts an invoice from the day after the team's last invoice in this month (else the 1st) to today, opens it, and offers Settle Now (#234). |
| 2 | Fixed lines divide by the days in the month of `period_start`. A period that crosses a month boundary is refused. Full-month invoices do not change. |
| 3 | One helper, `next_period_start(team, month)`, sets the start for the month-end run, the retry and Bill to Date. The month-end run bills only the rest of the month. |
| 4 | A month closes for usage only when its last day is billed. A draft counts open days up to its `period_end`, and an invoice bills only the days it counted. |
| 5 | A monthly allowance applies once per month. The first part of a month gets the full allowance, and the rest of the month uses what is left. Daily bundles already split by day. |
| 6 | A partial period skips the commitment check and the minimum-invoice write-off. |
| 7 | `_generate_team_invoice` refuses an invoice whose dates overlap a live invoice of the same team. |
| 8 | Reports, the forecast and lookups that pick one invoice by `period_start` read every invoice of the month. |
| 9 | Account deletion's final bill check (`_has_current_charges`) uses Bill to Date. |

## Acceptance criteria

- [ ] Bill to Date on 7 Dec, then the run on 1 Jan: fixed charges total one month, and each usage day is billed once, on the December invoices.
- [ ] The monthly allowance is used once across both December invoices.
- [ ] A second Bill to Date on the same day is refused, and an overlapping period is refused.
- [ ] A commitment is not breached by a partial period, and a small partial invoice is not written off.
- [ ] The full monthly run gives the same invoices as today for a team with no mid-month invoice (golden test).
