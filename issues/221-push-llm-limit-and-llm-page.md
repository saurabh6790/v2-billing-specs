# 221 — Push the LLM limit to Grove, and show the plan on the LLM page

**Type:** AFK · **Milestone:** AA · **Blocked by:** 218, 220 · **Area:** `central/services/ai.py` (`get_team_limits`), `central/integrations/grove.py`, `central/services/api/ai.py`, `dashboard/src/components/services/llm/`, `dashboard/src/pages/services/AIInference.vue`

[ADR 0030](../docs/adr/0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) §6. Design: screens 2, 4 and 6.

## Problem

Central sends Grove only the tier name and `suspended`. The LLM page shows the tier's monthly limit, not the plan's allowance, and there is no way to change the LLM plan.

## What we want

- `get_team_limits` adds `spend_limit` = the team's LLM hard limit in USD for the month (None means no team limit).
- Push on a plan change, a limit change, the start of a month, and after a usage read that changes what is left. A failed push retries and is recorded for the Team form (#223).
- `get_ai` returns the plan, the pool by source, the hard limit, the weekly guide (allowance / 4, display only) and whether the team is stopped.
- LLM page: the plan block (plan, included, meter by source, stops at, weekly guide) in place of Monthly limit, a stopped alert, and a **Change LLM plan** dialog with prorated upgrade and a refused downgrade while this month's usage is above the new allowance.
- Only while the flag is on.

## Acceptance

- A team on AI $25 with a $5 bundle gets `spend_limit` 30 on Grove.
- Upgrading to AI $50 pushes the new limit in the same request flow (after commit).
- PR description: design screens 2, 4 and 6 and real screenshots.
