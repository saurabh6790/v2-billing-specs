# 218 — Team usage limit and the hard limit per resource

**Type:** AFK · **Milestone:** AA · **Blocked by:** 216 · **Area:** `central/billing/doctype/team_usage_limit/` (child of Team), `central/billing/catalog/allowances.py`, `central/billing/api/dashboard/`

[ADR 0030](../docs/adr/0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) §4.

## Problem

A team cannot choose to stop at its allowance, or to cap its extra usage, for a resource its plan charges for.

## What we want

- `Team Usage Limit` child table on Team: `resource_type`, `is_strict`, `extra_limit` (Currency, the team's currency).
- `allowances.hard_limit(team, resource_type, month)`: the pool plus the extra limit converted to units at the extra price (whole blocks for a block price), or the pool for Stop or strict, or None for no limit.
- Whitelisted `get_usage_limits(team)` (`billing:view`) and `set_usage_limit(team, resource_type, is_strict, extra_limit)` (`billing:manage`). A row is refused when the resource's includes are not `is_team_adjustable`, and for object storage in this phase.
- A change enqueues the limit push (#221) after commit.
- Only while the flag is on.

## Acceptance

- The four policy and choice cases in ADR 0030 §4, as a subTest table.
- A member without `billing:manage` is refused, and a member of another team is refused.
- Setting a limit on a resource whose plan says Stop is refused with a clear message.
