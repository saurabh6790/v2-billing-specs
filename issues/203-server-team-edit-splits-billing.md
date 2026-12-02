# 203 — Editing a server's team in Desk leaves the old team billed

**Type:** AFK · **Milestone:** LA · **Priority:** P3 · **Size:** S · **Labels:** `type:bug` `priority:p3` `area:subscriptions`
**Area:** central/infrastructure/doctype/virtual_machine/, central/billing/doctype/subscription/, central/billing/platform/readiness.py
**Source:** [billing leak audit](../billing-leak-audit.md), 23 Nov 2026 (code at central `b581679c`). Same class as the press finding "subscription billed to the wrong team".

## Problem

The `team` field on Virtual Machine and on Subscription is not read-only and not set-only-once. A System Manager can change it in Desk.

After a change on the server, the subscription of the old team stays open and keeps billing the old team. `ensure_subscription_enabled` looks up the subscription by `(team, server_id)` (`virtual_machine.py:405`). On the next status change it opens a second subscription for the new team. Then both teams pay for one server.

No readiness check compares a subscription's team with its server's team.

## What we want

- `team` on Virtual Machine and Subscription is set once. A move between teams is an explicit operation that closes the old subscription and opens a new one on the same day.
- A readiness check reports a subscription whose team differs from its server's team.

## Acceptance criteria

- [ ] Desk refuses a direct edit of `team` on both DocTypes.
- [ ] The readiness check reports a mismatch.
- [ ] A test covers the refused edit and the check.
