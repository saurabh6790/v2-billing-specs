# A service plan with a monthly price bills like any subscription

Date: 2026-12-09

Status: Accepted.

## Context

A service such as AI, object storage or email can have its own plans. A team subscribes to one, and Central makes a Subscription for it. [ADR 0030](0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) names three ways to get an add-on: metered, a bundle, and an add-on plan such as "AI $25". A bundle or an add-on plan has a monthly price, and it may belong to no server.

The invoice does not bill that price today:

- `lines.team_line_items` reads every Subscription of the team, but it makes a fixed line only for a subscription that has a cluster. The cluster comes from the subscription's server, snapshot or public IP (`_subscription_clusters`). A subscription with none is skipped (`if not cluster: continue`).
- [ADR 0013](0013-team-level-metered-services-synthesized-subject.md) made a team-level service metered only. A service subscription reaches the invoice only through usage lines (`metering.py`).
- Every fixed line is split by time: by day, and by the hour on the day of a mid-day change.

No money is lost yet. On the production backup of 9 Dec 2026, every subscription with no server is on a Metered category (`object-storage` 14, `ai-usage` 52). Its `locked_rate` is a unit rate that metering uses, not a monthly price.

The first service plan with a price, the AI plan in frappe/central#1090, works around the gap. It adds `ai_plan_line_items` for its invoice line, and it checks AI plan names in `team_run_rate`, `locked_team_run_rate` and the spending limit. Each later service plan would need the same code.

## Decision

### 1. A Fixed plan bills its price, with or without a server

`team_line_items` makes a fixed line for every subscription whose plan's category has `billing_type = Fixed`, whether or not it has a cluster. A line with no cluster has `cluster` empty. A cluster is needed only to resolve a regional rate, and the rate is already locked on the segment ([ADR 0010](0010-price-lock-folded-into-subscription-change.md)).

A subscription on a Metered category never gets a fixed line, with or without a cluster. Its `locked_rate` is the unit rate that metering reads.

### 2. The category says how the price is charged

`Plan Category.billing_interval` exists and no billing code reads it. Fixed categories leave it blank today. For a Fixed category it now means:

| `billing_interval` | Charge |
|---|---|
| blank, Hourly or Daily | By time, as today: by day, and by the hour on the day of a change. Servers stay here. |
| Monthly | The full price of the plan held when the month ends, at its locked rate. Not split by days. A plan cancelled before the month ends bills nothing for that month. |

A Monthly plan's month is the UTC month, because the services count allowances by the UTC month (Grove does).

Only the invoice that ends on the month's last day carries a Monthly line. An invoice for part of a month ([issue 235](../../issues/235-bill-a-team-to-date.md)) leaves it to the month-end invoice, so it is never charged twice.

### 3. The category says whether the price uses the spending limit

`Plan Category` gets `is_outside_spending_limit` (Check, default off). The tier-cap checks (the headroom check before a create or resize, the available amount on the catalog, and the readiness check of the tier cap) leave out a subscription whose category has it on. Nothing checks plan names.

`team_run_rate` and `locked_team_run_rate` keep the full amount the team pays. The check that a team's credits fund what it runs (`settlement.credit_funded_headroom`) reads them, so a team with credits and no payment method cannot run an out-of-limit plan that its wallet does not pay for.

### 4. A service plan is catalog data

A new service plan needs a Plan under a Fixed category with the right `billing_interval`, its Catalog Rates and its includes. It needs no code in invoicing or in the spending limit. The allowance in its includes and what happens after the allowance follow [ADR 0030](0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md).

## Consequences

- One invoice path bills every kind of plan: server plans, bundles, add-on plans and metered plans.
- frappe/central#1090 drops `ai_plan_line_items` and its AI plan-name checks. Its `AI Subscription` category becomes Fixed, Monthly, outside the spending limit.
- The forecast and re-rating read `team_line_items`, so they show the plan's price with no change of their own.
- `Plan Category` validation refuses a Fixed category with Monthly that also has `provision_target = Server`, because a server bills by time.

## Considered and rejected

- **One line function per service.** It is what #1090 does. Each service would copy the month logic and its spending-limit exception, and a missed copy loses the price without an error.
- **A synthesized cluster for a service plan.** A fake cluster on a team-level subscription would put a regional meaning on a price that has none.
- **A new field instead of `billing_interval`.** The field exists, its values fit, and nothing reads it.

## Supersedes / amends

- Amends [ADR 0013](0013-team-level-metered-services-synthesized-subject.md): a team-level service can have a Fixed plan with a monthly price, as well as metered plans.
- Amends [ADR 0030](0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md): the monthly price of a bundle or an add-on plan reaches the invoice by §1 and §2 of this ADR.
