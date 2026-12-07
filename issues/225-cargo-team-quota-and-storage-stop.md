# 225 — Cargo team quota, then a storage stop and limit

**Type:** HITL · **Milestone:** AA (post) · **Blocked by:** 218 · **Repo:** cargo, central

[ADR 0030](../docs/adr/0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) §6.

## Problem

Cargo sets quota per bucket only, so Central cannot stop a team's storage at its pooled allowance. Splitting the allowance across buckets would stop some buckets while others have room.

## What we want

- A team (per region) quota in Cargo that refuses writes when reached and keeps reads working.
- Then: Stop allowed on storage includes, the team's extra limit for storage, the quota push, and the stopped state on the Object Storage page.

## Open

- Whether Garage can enforce a quota across buckets, or Cargo must refuse writes itself.
