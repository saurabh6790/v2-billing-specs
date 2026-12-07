# 214 — Policy per include, behind the add-on allowances flag

**Type:** AFK · **Milestone:** AA · **Blocked by:** none · **Area:** `central/central/doctype/central_settings/`, `central/billing/doctype/plan_includes/`, `central/billing/doctype/plan/plan.py`, `central/billing/catalog/`

[ADR 0030](../docs/adr/0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) §1, §2, §8, §9.

## Problem

A Plan Includes row has only `resource_type`, `quantity` and `unit`. The family's `settlement_mode` decides what happens when the allowance is used up, so one family cannot be metered for one team and a stopping plan for another. Nothing tells billing ops or the customer, in words, what an include gives.

## What we want

- `Central Settings.enable_addon_allowances` (Check, off by default), returned by `feature_flags()` as `addon_allowances` and in the console as `features.addonAllowances`.
- `Plan Includes` gets `after_allowance` (Select: Stop, Charge per unit, Charge per block, Charge at cost), `block_size` (Float, shown and required only for Charge per block), `is_team_adjustable` (Check). `unit` gets the option USD.
- `effective_after_allowance(row)`: the row's value, or for an empty value Stop when the family is Prepaid Pack, else Charge per unit.
- The activation check from ADR 0030 §2, only while the flag is on.
- `describe_include(row, currency)` in `catalog/`, returning the customer sentence.
- No patch that writes `after_allowance` on existing rows. An empty value reads as before.

## Acceptance

- With the flag off, every existing test passes and no read path changes.
- With the flag on, a plan with a charged include and no metered-plan rate in one of its currencies cannot be saved active. The error names the resource and the currency.
- A save of an active plan that changes neither `is_active` nor its includes is not checked.
- `describe_include` returns the four sentence shapes in the ADR, in USD and INR, with a subTest table.
- Charge per block with no block size is refused.
