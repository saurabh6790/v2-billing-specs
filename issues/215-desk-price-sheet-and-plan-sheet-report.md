# 215 — Desk price sheet on the Plan form, and a Plan Sheet report

**Type:** AFK · **Milestone:** AA · **Blocked by:** 214 · **Area:** `central/billing/doctype/plan/plan.js`, `central/billing/report/plan_sheet/`, `central/billing/workspace/`

[ADR 0030](../docs/adr/0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) §2, §8. Design: screens 8, 9 and 10 of the add-on allowances canvas.

## Problem

Billing ops cannot see a plan whole. The plan price is in Catalog Rate, the extra price is on another plan, and nothing checks that every currency the plan is sold in has an extra price.

## What we want

- **Plan form:** a read-only Price sheet section that lists, per currency, the plan price and for each include the `describe_include` sentence and the extra rate. A missing rate shows as "Missing rate".
- **Metered plan form:** its Prices section is the extra rate other plans use. It lists the plans that use it ("Used by plans").
- **Plan Sheet** query report in the Billing workspace: one row per include, grouped by plan, with category, plan price per currency, allowance, after allowance, extra rate per currency, team can set limit, and a Check column (OK, Can't activate, Active with a missing rate). Filters: category, status, currency, only problems.
- All of it shows only while the flag is on.

## Acceptance

- The report and the price sheet read the same helper, so they cannot disagree.
- An active plan created before the flag that has a missing rate shows as "Active, fix rate", not as an error.
- Report test with a plan per check result.
- PR description: the design artboards and real screenshots of the Plan form, the metered plan's Prices, and the report.
