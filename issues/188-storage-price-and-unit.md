# 188 — Object storage is metered but priced at zero, and its GiB figure is labelled GB

**Status:** Done. Checked against central develop 8e38cc1d on 2026-12-07: 67724ded, 91bc1d1f; object storage rates and GB unit.

**Type:** HITL · **Milestone:** TD · **Priority:** P2 · **Size:** S · **Labels:** `type:bug` `priority:p2` `area:metering`
**Area:** central/billing/revenue/storage_usage.py, Catalog Rate (Storage), Object Storage Plan
**Source:** [CB-47](../central-billing-teardown/12-problem-discovery/problem-register.md) in the central billing teardown (code at central `a95b491e`; production counts from the backup of 3 Nov 2026).

> **Decided (9 Nov 2026):** D-23, GB (10⁹). D-22, any included amount comes from the plan's base offering.
>
> **Decided (19–23 Nov 2026, user):** Storage is $25 a TB-month ($0.025 a GB-month) and ₹2.5 a GB-month. A server's backup bucket is billed for what it holds above its own plan's Storage, per server and per day. #188 covers both kinds of bucket. Snapshot pricing is kept aside. The design is open: whatever a server's plan includes is its bundle, and usage of the same resource above it bills. IPv4 ([#197](197-extra-ipv4-billed-per-day.md)) and transfer ([#189](189-bundled-transfer-unmetered.md)) follow on the same mechanism.

## Problem

Storage usage is recorded every day and billed at ₹0, and the quantity is in GiB while the line says GB.

## Current behaviour

- Production: the Object Storage Plan includes Storage 0 GB; no Catalog Rate exists for Storage; the 4 usage rollups carry locked rate 0.
- BYTES_PER_GIB = 1024**3 with the comment “Cargo counts and caps buckets in GiB; billing names the unit GB” (storage_usage.py:13-14): 7.4 % fewer units than GB.
- All 6 storage services in production are internal teams, so no customer has been affected.

## What we want

Storage has a price per GB-month per currency (and the included amount of the plan's base offering, D-22), and the unit on the invoice is what was measured.

**Who it affects:** Storage customers; finance.

**Why it matters:** Revenue of zero for a service with real cost; a unit mismatch that a customer comparing with their own S3 tooling will notice.

## Options

- A. Price per GB (10⁹) and convert bytes with 10⁹.
- B. Price per GiB and label it GiB.

Compared in [solution-alternatives.md](../central-billing-teardown/13-brainstorming/solution-alternatives.md).

## Recommended approach

A (D-23 decided).

## Acceptance criteria

- [ ] A Storage Catalog Rate exists for INR and USD before any external team stores data.
- [ ] Bytes convert to the billed unit with one constant, and the label matches it.
- [ ] Existing rollups (internal, rate 0) are left as they are.

## Found on 19 Nov 2026

- The GB unit already shipped with #187: bytes convert at 10⁹ (`BYTES_PER_GB`) and the line says GB.
- A paid VM plan that includes Storage gets a backup bucket that Pilot creates directly in Cargo with no cap (`integrations/pilot.py:create_bundled_bucket`). It is not a Team Service, so the hourly read never reads it and it is never billed. Production: 4 live VMs on such plans; the `vm-*` plans include 20 to 640 GB.
- Remote Storage is Live-priced, and a Live rollup carried no allowance, so a server's included storage could not apply.

## Design (agreed 23 Nov 2026)

- **The bundle is the plan.** A server plan's `Plan Includes` row for a resource type is what the server gets.
- **Usage Day keeps the measured quantity and the bundle.** A new `included` field holds what the plan included that day, read from the server's open billing segment.
- **The month:** a Level meter (held: GB, addresses) bills each day above that day's bundle; a Sum meter (used up: transfer) bills the month above the bundle, scaled to the days the plan ran. The rollup keeps the measured quantity and, as its allowance, what the bundle covered; the line shows "used · billed over included".
- A Live family keeps its live rate and now applies a counted allowance.
- A server's backup bucket is listed from its servers (bucket name from tenant, region and server) and billed on the server's subscription. A paused or ended server has no open segment, so its bucket is not read.

## Dependencies

#187. Price from finance.
