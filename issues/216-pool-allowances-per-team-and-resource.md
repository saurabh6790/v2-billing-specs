# 216 — Pool allowances per team and resource

**Type:** AFK · **Milestone:** AA · **Blocked by:** 214, 236 · **Area:** `central/billing/catalog/` (new `allowances.py`), `central/billing/revenue/bundled_buckets.py`, `report_subjects.py`, `storage_bridge.py`, `service_reports.py`, `usage_recount.py`

[ADR 0030](../docs/adr/0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) §3.

## Problem

Each Usage Month row gets one allowance, from its own plan's first include, or from the daily `included` value that only backup buckets use. A team with a bundle and an add-on plan gets neither allowance on its metered usage. LLM usage has its allowance forced to 0 and is split into one row per model.

## What we want

- `allowances.team_pool(team, resource_type, day)`: the summed include quantity across the team's active segments, in draw-down order (bundles and server plans, then add-on plans), with the effective policy (ADR 0030 §3). Named `allowances.py` because `catalog/entitlements.py` is the trust tier.
- The pool reaches rating as the daily `included` on the team's subjects of that resource, the same value backup buckets carry today. Where a team has more than one subject for a resource, the pool goes to the largest first.
- LLM: the pool applies to the month's cost across all model rows of the subscription, not per row. `_cost_terms` keeps the FX rate.
- The server plan's storage keeps going to its own backup bucket first.
- Only while the flag is on. With it off, `included` is what it is today.

## Acceptance

- A team with a $25 bundle (10 GB, $5 LLM) and AI $25 bills nothing for $30 of LLM cost across three models, and bills the rest above $30 when the policy charges.
- Storage peak 13.2 GB with a 10 GB bundle bills 3.2 GB.
- A plan change in the middle of the month changes the pool from that day.
- Recount twice gives the same rows (idempotent).
- Existing backup bucket tests pass unchanged.
