# Add-on allowances: pooled per team, with a policy per include

Date: 2026-12-07

Status: Accepted. Behind the `enable_addon_allowances` flag in Central Settings.

## Context

A team can get an add-on (LLM usage, object storage, bandwidth, emails) in three ways:

1. **Metered**: no allowance. Each unit is billed.
2. **Bundle**: a plan includes some of several add-ons, for example a $25 bundle with 10 GB object storage and $5 of LLM usage. Extra usage is billed or the service stops.
3. **Add-on plan**: a plan for one add-on, for example "AI $25" with $25 of LLM usage that stops at the limit.

A bundle and an add-on plan must be able to stop the service when their allowance is used up, so the team never pays more than it chose. A team that allows extra usage can cap it, for example "extra up to $10 a month".

What the code does today:

- Each Usage Month row gets one allowance: the first `Plan Includes` row of the subject's own plan (`metering._locked_terms`), or a daily `included` value. Only a server's backup bucket uses the daily value, to carry the server plan's storage (`bundled_buckets`). No code adds allowances from more than one plan.
- [ADR 0008](0008-add-on-as-metered-single-resource-plan.md) makes a service plan single-resource. The extra price of a resource is the Catalog Rate of its one active metered plan.
- [ADR 0015](0015-consumer-service-metering-api-contract.md) §3 makes settlement a property of the family: Postpaid Overage or Prepaid Pack. Prepaid Pack only skips billing. Nothing stops a service.
- LLM usage is billed at Grove's USD cost, one row per model, with the allowance set to 0 (`usage_recount._cost_terms`).
- Grove has a monthly spend limit per Tier, and it checks it only when a key cap is set. At request time the gateway checks key caps and `suspended`. There is no per-team USD limit.
- Cargo sets quota per bucket only.

## Decision

### 1. Each include has its own policy

`Plan Includes` gets these fields:

| Field | Values | Meaning |
|---|---|---|
| `after_allowance` | Stop, Charge per unit, Charge per block, Charge at cost | What happens when the allowance is used up |
| `block_size` | Float, in the row's unit | Required for Charge per block. Each started block is billed. |
| `is_team_adjustable` | Check | The team may choose a stricter limit for this resource |
| `unit` | adds USD | An LLM allowance is a USD amount of usage, because Grove reports cost, not tokens |

The policy is on the include, not on the family, because one family (LLM) can be metered for one team and a stopping plan for another. `settlement_mode` stays only for plans that existed before the flag: a row with no `after_allowance` reads Stop when its family is Prepaid Pack, else Charge per unit.

A storage allowance is measured at the month's peak GB, as Usage Month does today.

### 2. The extra price comes from the resource's metered plan

The price of one unit (or one block) of extra usage is the Catalog Rate, per currency, of the resource type's active metered plan ([ADR 0008](0008-add-on-as-metered-single-resource-plan.md)). There is no second price source. Currency stays out of `Plan Includes`.

A plan cannot become active when one of its charged includes has no metered-plan rate in a currency the plan has a price in. The check runs when `is_active` changes to 1, or when an include of an active plan changes, so unrelated edits still save.

### 3. Allowances add up per team and resource

For each team, resource type and day, Central adds the `quantity` of every matching include across the team's active plans: bundles, add-on plans and server plans. Usage draws from them in this order:

1. bundles and server plans,
2. add-on plans,
3. extra usage, if the policy allows it.

The total reaches rating through the daily `included` value that backup buckets already use, so `billable_above_bundle` and the recount stay as they are. For LLM usage the allowance applies to the month's cost across all models, not to each model row. Where a team has more than one subject for a resource (storage in two regions), the allowance goes to the subjects in order of usage, largest first.

The order decides the policy that applies after the allowance: the policy of the last include in the order. One include that says Stop makes the whole pool stop, because a team that bought a stopping plan expects a stop.

### 4. The team can choose a stricter limit

A new child table on Team, `Team Usage Limit`, holds one row per resource type: `is_strict` (stop at the allowance) or `extra_limit` (a money amount a month, in the team's currency). It applies only to a resource whose includes have `is_team_adjustable`. The team's choice can only make the plan stricter:

| Plan policy | Team choice | Result |
|---|---|---|
| Stop | any | Stop at the allowance |
| Charge | strict | Stop at the allowance |
| Charge | extra up to X | Charge up to X, then stop |
| Charge | none | Charge, limited by the trust tier |

The hard limit for a resource is the allowance plus the extra limit converted to units at the extra price (for a block price, whole blocks only).

### 5. Rating never charges past a stop

Extra usage is billed only up to the hard limit. Usage that arrived after the limit, while the stop took effect, is kept on the Usage Month row and shown on the invoice as "not charged". Rating reads the policy and the team's limit for the month at the recount, so a late report cannot bill past a stop.

### 6. The service enforces, Central sets the limit

Central's usage data arrives hours late, which is too slow to stop LLM requests. So Central computes each team's hard limit and pushes it, and the service enforces it at request time:

- **Grove**: `update_team` takes a new `spend_limit` (USD for the month). The gateway refuses a team's requests when its month spend reaches the lower of this limit and the Tier's limit. The refusal is HTTP 429 with type `plan_limit_reached` and `resets_at`.
- **Object storage**: extra usage only in this phase. Storage includes may not use Stop, and `Team Usage Limit` does not apply to storage yet. A team-wide stop needs a team quota in Cargo, which is a later change.
- **Bandwidth**: charged only. Sites must not go offline.

Central pushes again on a plan change, a change to the team's limit, the start of a month, and after each usage report that changes the remaining amount. A failed push retries and is shown on the Team form.

### 7. The customer is told before and at the stop

Central sends a console notice and an email at 80% of the allowance, at 100%, and when the extra limit is reached, once per resource per month.

### 8. One sentence describes each include

`describe_include(row, currency)` writes the customer text, for example "10 GB object storage, then $0.10 per GB a month" or "$25 of AI usage. Stops at the limit." The plan picker, the usage pages, the invoice and the Desk price sheet use it, so the customer and billing ops read the same words.

### 9. A flag controls all of it

`Central Settings.enable_addon_allowances`, off by default. With the flag off, rating, the activation check, the pushes, the notices and the screens behave as they do today. The new fields can hold values while the flag is off; nothing reads them.

## Consequences

- Billing ops configure four fields per include: resource, quantity, unit and after allowance. All prices stay in Catalog Rate.
- The Plan form shows a price sheet per currency, and a Plan Sheet report lists every include of every plan with its prices and a check for missing rates.
- A team's add-on allowances, its choices and the last push to each service show on the Team form.
- Grove needs a per-team limit checked at request time. Until it ships, an LLM plan that says Stop can only bill nothing past the allowance, and the customer's requests keep working.
- Storage can stop only after Cargo has a team quota.

## Considered and rejected

- **A rate on each include.** Every currency would need its own row per include, and the same price would live on many plans.
- **A Resource Type rate for extra usage.** It would be a second price for metered usage next to the metered plan's rate, and rating would read prices from two places.
- **Central blocks the service from its own usage data.** The data is hours late. A stop must be enforced where the request arrives.
- **Split a storage limit across buckets.** Buckets would stop while others still had room.

## Supersedes / amends

- Amends [ADR 0008](0008-add-on-as-metered-single-resource-plan.md): a plan's includes are no longer limited to one row for allowance purposes. The metered plan stays single-resource and stays the price of extra usage.
- Amends [ADR 0015](0015-consumer-service-metering-api-contract.md) §3: the policy after the allowance is per include. `settlement_mode` is read only for includes with no `after_allowance`.

## Amended by

- [ADR 0031](0031-a-service-plan-with-a-price-bills-like-any-subscription.md): the monthly price of a bundle or an add-on plan reaches the invoice, with or without a server.
