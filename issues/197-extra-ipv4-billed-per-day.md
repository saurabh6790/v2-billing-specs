# 197 — A server's plan cannot include an IPv4 address; every address is billed on its own

**Status:** Done. Checked against central develop 8e38cc1d on 2026-12-07: b6579c0b, 582fdd48, 26d7e6eb; IPv4 billed per day as usage segments (no plan bundle, per the 26 Nov decision).

**Type:** AFK · **Milestone:** TD · **Priority:** P2 · **Size:** M · **Labels:** `type:feature` `priority:p2` `area:metering`
**Area:** central/billing/catalog/public_ips.py, central/billing/revenue/bundles.py, the Usage Day ledger
**Source:** user request, 23 Nov 2026, during #188.

> **Decided (26 Nov 2026, user), supersedes the bundle part below:** IPv4 is not bundled (a server holds at most one address today); IPv6 stays free. Each UTC day a billed server held an address at any moment writes one Level Usage Day on the server's subscription (included 0), billed at the current IP Catalog Rate per address-month ÷ days in the month, like storage (no price lock). A trial server's address is free until the trial converts. A day with no IP price is still written; the draft holds the invoice and readiness alerts (folds in #200). The per-address subscriptions close at 00:00 UTC on the day the cutover patch runs.

> **Decided (23 Nov 2026, user):** use the bundle mechanism from #188. A server plan includes IP (for example 1). Addresses are counted per server per day; each day bills the addresses above the bundle. Billing moves from per hour to per day.

## Problem

Each public IPv4 address is its own subscription at $2 (₹170) a month, opened when Atlas reports it and billed by the hour. A plan cannot include an address, so "one IP comes with the server, an extra one is charged" cannot be sold.

## What we want

- A server plan's `Plan Includes` row for IP is the bundle.
- A daily reading writes one Level Usage Day per server: the addresses it held that day as `quantity`, the plan's IP as `included`, on the server's subscription.
- The month bills each day's addresses above the bundle at the IP rate per address-month. The line shows used, included and billed.
- The per-address subscriptions stop for servers moved to the daily count, with no day billed twice and none missed.

## Acceptance criteria

- [ ] A server whose plan includes 1 IP and that holds 1 address all month bills nothing for IPs.
- [ ] A second address held for 10 days of a 30-day month bills 10/30 of an address-month.
- [ ] A resize to a plan with a different IP bundle applies from that day.
- [ ] The switch from per-address subscriptions bills every day once.

## Dependencies

#188 (bundle mechanism). Price: $2 / ₹170 per address-month (unchanged).
