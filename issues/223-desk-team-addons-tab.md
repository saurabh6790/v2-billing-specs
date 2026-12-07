# 223 — Desk: Team › Add-ons tab

**Type:** AFK · **Milestone:** AA · **Blocked by:** 221 · **Area:** `central/billing/doctype/team/` form (or the Team form in `central/central/`), `central/billing/catalog/allowances.py`

[ADR 0030](../docs/adr/0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) §3, §4, §6. Design: screen 11.

## Problem

Support cannot see a team's add-on allowances, its choices, or whether Grove has the right limit.

## What we want

- An Add-ons tab on the Team form, read only: per resource, the plans and what each gives, the pool, used, the team's choice, the hard limit, where it is enforced, and the last push (Synced, Failed with the error and next retry, Not pushed).
- A **Push limits again** button (System Manager).
- An events list: pushes, limit changes, notices, plan changes, month resets.
- Only while the flag is on.

## Acceptance

- The tab reads the same helpers as the console, so the figures match.
- PR description: design screen 11 and a real screenshot.
