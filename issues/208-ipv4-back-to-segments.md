# 208 — Public IPv4 writes one row per server per day for a state that rarely changes

**Type:** AFK · **Milestone:** TD · **Priority:** P2 · **Size:** M · **Labels:** `type:refactor` `priority:p2` `area:metering`
**Area:** central/billing/revenue/public_ipv4_usage.py, VirtualMachine.sync_public_ipv4_billing, invoicing
**Source:** ADR 0028 point 1. Undoes the per-day rows of #197 (PR #867).

## What we want
Public IPv4 is a state meter: one segment row when an address is attached or released, billed by time held; a day held at any moment bills whole (computed from segments at invoice time). Keep the `public-ipv4` plan price, readiness M3 (allocated and unpriced), trial-free and paused-day rules. A migration turns the IPv4 Usage Days written since the cutover into segments.

## Acceptance criteria
- [ ] No per-day IPv4 rows; same invoice amounts as #867 for the same history.
- [ ] Attach/detach/pause/terminate each write at most one row.

## Dependencies
#207.
