# 202 — Deactivating a trial plan changes how converted trials on it are billed

**Type:** AFK · **Milestone:** LA · **Priority:** P3 · **Size:** S · **Labels:** `type:bug` `priority:p3` `area:trials`
**Area:** central/billing/catalog/trials.py, central/signups/trial.py
**Source:** [billing leak audit](../billing-leak-audit.md), 23 Nov 2026 (code at central `b581679c`). Same class as the press finding "disabling a plan stops billing for its current subscribers".

## Problem

`trial_plan_names()` returns only plans with `available_on_trial = 1` and `is_active = 1` (`trials.py:25`). `is_trial_plan` uses that set. So "is this a trial plan" changes when an operator deactivates a plan to stop offering it.

Take a converted trial whose move to its paid plan failed, so its server still runs the trial plan. After the trial plan is deactivated:

- `is_billing_deferred` (`trial.py:663-664`) returns False, and the server opens billing at the trial plan's rate, not the paid plan's rate.
- `get_unmoved_conversions` (`trial.py:581`) no longer selects the server, so the move to the paid plan is never retried.
- Idle sleep (`integrations/servers.py:214`) and the storage choice (`integrations/pilot.py:92`) also change for the server.

If no plan is flagged at all, `trial_plan_names()` returns None and every check above is False.

## What we want

- "Is a trial plan" depends on `available_on_trial` only, not on `is_active`. `is_active` controls only what new customers can choose.
- A readiness check reports a converted trial whose server still runs a trial plan after N days.

## Acceptance criteria

- [ ] Deactivating a trial plan does not change billing, sleep or the plan move for servers already on it.
- [ ] A test covers a converted server on a deactivated trial plan.
