# 199 — Suspension for an unpaid invoice stops servers but leaves AI keys and storage buckets working

**Type:** AFK · **Milestone:** LA · **Priority:** P1 · **Size:** S · **Labels:** `type:bug` `priority:p1` `area:dunning`
**Area:** central/billing/catalog/subscriptions.py, central/billing/revenue/dunning.py, central/services/ai.py, central/identity/doctype/team/lifecycle.py
**Source:** [billing leak audit](../billing-leak-audit.md), 23 Nov 2026 (code at central `b581679c`). Same class as the press finding "teams with only servers are never suspended".

## Problem

On the suspension date, dunning calls `suspend_for_nonpayment` (`dunning.py:421-426`). That function sets every subscription to Suspended and stops the team's running servers (`subscriptions.py:1320-1358`). For a service subscription, only the standing changes.

The operator suspend in `TeamLifecycle.suspend` (`lifecycle.py:73-82`) does more. It pauses every AI key at Grove (`set_team_suspended`) and replaces each bucket key, so the team cannot use the service. The dunning path does neither.

An unpaid, suspended team can keep using AI and object storage. That usage adds to an invoice the team already does not pay.

## What we want

- Dunning suspension pauses the team's AI keys and blocks its storage buckets, as the operator suspend does.
- Payment (`restore_after_payment`) resumes the AI keys and gives bucket access back.
- One function owns "close the team's services" and "open them again", and both the operator suspend and dunning call it.

## Acceptance criteria

- [ ] After the suspension date, a team with an unpaid invoice cannot call AI and cannot read or write its buckets.
- [ ] After payment, AI keys work again and the team can get its bucket credentials.
- [ ] A Grove or Cargo failure does not stop the server suspension. It is logged and alerted.
- [ ] Tests cover suspend, restore, and a Grove failure.

## Dependencies

#186 (AI billed from Grove). Decide how bucket access comes back after payment: new keys, or the old keys restored.
