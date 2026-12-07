# 198 — A free-trial server whose site never reports runs free with no end date

**Type:** AFK · **Milestone:** LA · **Priority:** P1 · **Size:** S · **Labels:** `type:bug` `priority:p1` `area:trials`
**Area:** central/signups/trial.py, central/signups/eligibility.py, central/billing/platform/readiness.py
**Source:** [billing leak audit](../billing-leak-audit.md), 23 Nov 2026 (code at central `b581679c`). Same class as the press finding "expired product trials are never suspended".

## Problem

A free-trial server gets its trial clock only when its Site is recorded. Until then, `get_server_trial_state` returns "Pending" (`trial.py:646-656`), and `is_billing_deferred` treats "Pending" as not billable (`trial.py:665`).

If the server runs but never reports its site (for example, the bench install fails), the state stays "Pending" forever:

- No subscription opens, so nothing is billed.
- `run_trials` selects Site rows only (`trial.py:552`), so the server has no trial end, no stop and no termination.
- Readiness check S2 skips every server that `is_billing_deferred` accepts (`readiness.py:296`), so no operator alert fires.

`get_unrecorded_trial_creation` (`eligibility.py:88`) finds these servers, but only to block the owner from a second trial.

## What we want

- A trial creation that has no recorded Site a set time after its server runs is treated as a failed trial: the server is terminated, or an operator is alerted to act.
- Readiness check S2, or a new check, reports a Running server that has been "Pending" longer than that time.

## Acceptance criteria

- [ ] A free-trial server that runs with no Site for longer than the limit is stopped and then terminated, or appears in the operator alerts.
- [ ] A trial whose Site is recorded late, but within the limit, starts its clock as before.
- [ ] A test covers the Pending server with no Site.

## Open question

- The limit (hours) and the action (terminate, or alert only). Do not invent the number. Ask the trials owner.
