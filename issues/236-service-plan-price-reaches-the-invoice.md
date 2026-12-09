# 236 — A service plan's monthly price reaches the invoice

**Type:** AFK · **Milestone:** AA · **Priority:** P1 · **Size:** M · **Labels:** `type:feature` `priority:p1` `area:invoicing`
**Area:** `central/billing/revenue/invoicing/lines.py` (`team_line_items`, `compute_line_items`, `_subscription_clusters`), `central/billing/catalog/subscriptions.py` (`team_run_rate`, `locked_team_run_rate`), `central/billing/doctype/plan_category/`, `central/billing/api/dashboard/` (forecast)
**Blocked by:** — · **Blocks:** #216, frappe/central#1090

[ADR 0031](../docs/adr/0031-a-service-plan-with-a-price-bills-like-any-subscription.md).

## Problem

A team that subscribes to a service plan with a monthly price, such as "AI $20", is not charged that price. `team_line_items` skips every subscription with no server, snapshot or public IP cluster (`lines.py`, `if not cluster: continue`), and ADR 0013 bills a service only by usage. frappe/central#1090 works around this for AI alone, with `ai_plan_line_items` and checks on AI plan names in the spending limit. Every later service plan, bundle and add-on plan (ADR 0030) would need the same code.

No money is lost yet: on the production backup of 9 Dec 2026, every subscription with no server is on a Metered category.

## What we want

| # | Decision |
|---|---|
| 1 | `team_line_items` makes a fixed line for each subscription whose category is `billing_type = Fixed`, with or without a cluster. A line with no cluster has `cluster` empty. A Metered category never gets a fixed line. |
| 2 | For a Fixed category, `billing_interval = Monthly` bills the full price of the plan held when the UTC month ends, at its locked rate, on the invoice that ends on the month's last day. Blank, Hourly and Daily bill by time, as today. |
| 3 | `Plan Category.is_outside_spending_limit` (Check). The tier-cap checks leave out those subscriptions. `team_run_rate` and `locked_team_run_rate` keep the full amount, because the wallet funding check reads them. |
| 4 | `Plan Category` validation refuses Monthly together with `provision_target = Server`. |
| 5 | The forecast includes the lines with no cluster. It reads `team_line_items`, so it needs no change. |
| 6 | `ARCHITECTURE.md` describes the three kinds of plan and how each reaches the invoice. |

## Acceptance

- A team on a Fixed, Monthly plan at $20 with no server gets one $20 line on the month-end invoice, with no days or hours on it.
- It moves to a $40 plan on the 10th: the month-end invoice bills $40. It cancels on the 10th, effective on the 1st of next month: the month-end invoice bills the plan it held.
- A plan whose cancellation took effect before the month ends bills nothing for that month.
- An invoice for part of a month (#235) has no Monthly line. The month-end invoice has it once.
- A server plan bills exactly as before (the existing `lines.py` tests pass unchanged).
- A Metered subscription with no cluster and a `locked_rate`, such as `object-storage`, gets no fixed line.
- A Monthly category marked `is_outside_spending_limit` does not change the tier-cap run rate. `team_run_rate` and the wallet funding check still count it.
- The forecast shows the plan's price.

## Notes

- frappe/central#1090 then sets its `AI Subscription` category to Fixed, Monthly, outside the spending limit, and drops `ai_plan_line_items` and its AI plan-name checks.
- #216 (pooled allowances) needs this first: a bundle or an add-on plan must charge its price before its allowance means anything.
