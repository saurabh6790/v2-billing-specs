# 219 — Console: Add-ons card and usage limits panel

**Type:** AFK · **Milestone:** AA · **Blocked by:** 217, 218 · **Area:** `dashboard/src/components/billing/`, `dashboard/src/pages/billing/BillingOverviewPage.vue`, `central/billing/api/dashboard/services.py`

[ADR 0030](../docs/adr/0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) §4, §8. Design: screens 1 and 5.

## Problem

The Metered services card shows one allowance per plan and says "Prepaid" or "Exhausted". It does not show pooled allowances, what happens at the limit, or the team's choice.

## What we want

- With `features.addonAllowances`, an **Add-ons** card replaces Metered services on Billing › Overview: one row per resource with the `describe_include` sentence, an allowance meter (segments per source), extra used against the extra limit, and a badge (x% used, Using extra, Within plan, Pay as you go, Stopped).
- **Usage limits** side panel from the card: per resource, "Set by plan" or the choices "Stop at the plan's allowance / Allow extra up to [amount] a month / Allow extra, no limit", with the stop point computed as the amount is typed. Object storage shows "Set by plan" in this phase.
- `get_metered_services` returns the pool, the policy, the team's choice and the hard limit per resource.
- Members who cannot manage billing see the panel read only.

## Acceptance

- `vue-tsc` and biome clean. The card and panel follow BillingCard, Badge, SidePanel and Radio from frappe-ui.
- With the flag off, the old card shows.
- PR description: design screens 1 and 5 and real screenshots of both.
