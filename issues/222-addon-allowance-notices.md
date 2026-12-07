# 222 — Notices at 80%, at 100%, and at the extra limit

**Type:** AFK · **Milestone:** AA · **Blocked by:** 218 · **Area:** `central/billing/platform/notifications.py`, `fixtures/notification_event_type.json`, `central/billing/catalog/allowances.py`

[ADR 0030](../docs/adr/0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) §7. Design: screen 6.

## Problem

A team is not told when its allowance is nearly used up, used up, or when its extra limit is reached.

## What we want

- Event types `addon_allowance_near` (80%), `addon_allowance_used` (100%), `addon_extra_limit_reached`.
- Checked after each usage write for the team's resources. Sent once per team, resource and month (`reference_name` = `team:resource:month:event`).
- The text uses `describe_include` and says what happens next (stops, or extra is billed).
- Only while the flag is on.

## Acceptance

- Each notice is sent once, even after several usage writes.
- A team with no allowance on a resource gets none of them.
