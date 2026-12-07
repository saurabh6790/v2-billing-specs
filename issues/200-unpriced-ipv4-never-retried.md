# 200 — A public IPv4 that has no price when Atlas reports it is never billed

**Status:** Done. Checked against central develop 8e38cc1d on 2026-12-07: `revenue/public_ipv4.py` find_unbilled_addresses holds the draft; readiness check M3.

**Type:** AFK · **Milestone:** LA · **Priority:** P2 · **Size:** S · **Labels:** `type:bug` `priority:p2` `area:metering`
**Area:** central/billing/catalog/public_ips.py, central/infrastructure/doctype/virtual_machine/virtual_machine.py, central/billing/platform/readiness.py
**Source:** [billing leak audit](../billing-leak-audit.md), 23 Nov 2026 (code at central `b581679c`). Same class as the press finding "plans priced in one currency only are not billed".

> **Decided (26 Nov 2026, user):** folded into #197. A day with an address and no IP price is written, holds the team's draft invoice, and shows in readiness; after the price is added a re-run bills every day of the open month.

## Problem

`open_public_ipv4_subscription` logs an error and returns when the region has no IP rate in the team's currency (`public_ips.py:35-44`). The address is not billed.

The function runs only from `sync_billing`, when the server's `status` or `public_ipv4` changes (`virtual_machine.py:225-231`). When an operator adds the rate later, nothing opens the subscription. The address stays free until the server changes state.

No readiness check reports "a server has a public IPv4 and no open IP subscription".

The create path checks the price first (`resource_actions.py:132-135`), so this needs a rate that was removed, or an address that came from another path.

## What we want

- A readiness check reports every server that has a public IPv4 and no open IP billing.
- A daily job opens the missing IP subscriptions once the rate exists, from the day the address was reported.

## Acceptance criteria

- [ ] A server with an address and no IP rate appears in the operator alerts.
- [ ] After the rate is added, the next daily run opens the IP subscription.
- [ ] A test covers the missing-rate case.

## Dependencies

#197 moves IPv4 billing to a daily count on the server's subscription. If #197 ships first, apply the same rule to the daily count: a day with an address and no rate is reported, not dropped.
