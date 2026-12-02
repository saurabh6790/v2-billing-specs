# 189 — Every server promises 1 TB of transfer a month, and nothing measures transfer

**Type:** HITL · **Milestone:** TD · **Priority:** P3 · **Size:** S · **Labels:** `type:feature` `priority:p3` `area:metering`
**Area:** dashboard/src/components/servers/PlanGroup.vue, Central Settings included_transfer_gb, Atlas
**Source:** [CB-49](../central-billing-teardown/12-problem-discovery/problem-register.md) in the central billing teardown (code at central `a95b491e`; production counts from the backup of 3 Nov 2026).

> **Decided (9 Nov 2026):** D-22, the bundle is the plan's base offering, per subscription. The 1 TB is part of each server's base offering.
>
> **HITL:** choose B now or wait for A.

> **Update (23 Nov 2026, user):** the bundle mechanism from #188 applies. A plan includes Transfer (for example 10 TB), a meter writes each server's daily egress as a Sum Usage Day with the plan's Transfer as `included`, and the month above the bundle bills at $1 a TB. Still needs a per-VM egress reading and a Transfer price.

> **Decided (26 Nov 2026, user):** show now, charge later. Atlas's per-VM `sent_bytes` counts every unicast frame the guest sends (private, mesh, WireGuard and backups to Cargo included); there is no internet-only counter. Central measures outbound bytes per server per UTC day as a Sum Usage Day on a new `transfer` service and shows "used of included" now, with no charge. Charging ($1 / ₹100 per TB above the bundle, outbound only, inbound free, 1 TB = 1024 GB) starts after Atlas adds an internet-only sent counter (separate Atlas PR) and a month of real data. The bundle is per plan (each preset at least 1 TB); composed shapes fall back to Central Settings `included_transfer_gb` (1 TB).

## Problem

An included amount with no meter can be neither enforced nor shown.

## Current behaviour

- “Every server includes 1 TB of transfer a month.” (PlanGroup.vue:222-226), from Central Settings included_transfer_gb = 1024.
- No transfer reading reaches Central: no Usage Rollup, no Usage Day source, no overage rate.

## What we want

Either transfer is measured per server per day into Usage Days and shown against the 1 TB, or the copy says it is fair use with no meter.

**Who it affects:** Customers; finance; infrastructure.

**Why it matters:** Low today; grows with egress-heavy customers.

## Options

- A. Read per-VM egress from Atlas daily into Usage Days; show usage; no overage charge until priced.
- B. Reword as fair use.

Compared in [solution-alternatives.md](../central-billing-teardown/13-brainstorming/solution-alternatives.md).

## Recommended approach

B now, A when Atlas exposes per-VM egress. Under D-22 the 1 TB is per server, not pooled.

## Acceptance criteria

- [ ] The plan menu copy matches whichever is chosen.
- [ ] If A: a daily Usage Day per server and a “used of included” figure on the server page.

## Dependencies

Built on the month ledger of #207 (ADR 0028), with evidence per #209.

#187 for A.
