# 220 — Grove: a per-team spend limit checked at request time

**Type:** AFK · **Milestone:** AA · **Blocked by:** none · **Repo:** frappe/grove · **Area:** `grove/access.py`, `grove/api/teams.py`, `grove/pathway/snapshot.py`, the gateway's budget check

[ADR 0030](../docs/adr/0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) §6.

## Problem

Grove's team spend limit is a Tier field, and it is checked only when a key cap is set or raised. At request time the gateway checks per-key caps and `suspended`. A plan that stops at $30 cannot stop the team's requests.

## What we want

- A team field `spend_limit` (USD for the month, 0 = none), set by `update_team(..., spend_limit=)` and by the team webhook.
- The team's effective limit is the lower of its own limit and its Tier's limit, wherever `team_limits` reads it today.
- The gateway snapshot carries the team's month spend budget, and the gateway refuses a request when the team's month spend reaches it: HTTP 429, `{"error": {"type": "plan_limit_reached", "message": ..., "resets_at": ...}}`.
- The limit resets with the month.

## Acceptance

- A team at its limit is refused on every key, and a team below it is served.
- Raising the limit lets requests through on the next snapshot.
- Existing key cap behaviour is unchanged.
- PR on the Grove fork, like #116.
