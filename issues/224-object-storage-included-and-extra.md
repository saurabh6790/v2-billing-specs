# 224 — Object Storage page: included and extra

**Type:** AFK · **Milestone:** AA · **Blocked by:** 216 · **Area:** `dashboard/src/components/addons/storage/StorageSummary.vue`, `central/services/api/storage.py`

[ADR 0030](../docs/adr/0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) §3, §6. Design: screen 3, without the extra limit (storage is extra only in this phase).

## Problem

The storage summary shows one included amount and the monthly cost. It does not show the pooled allowance by plan or the extra above it.

## What we want

- The summary bar split into included and extra, with the pool's plans and the `describe_include` sentence.
- The extra this month in money.
- Only while the flag is on.

## Acceptance

- PR description: design screen 3 and a real screenshot.
