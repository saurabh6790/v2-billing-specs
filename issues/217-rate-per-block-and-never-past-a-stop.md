# 217 — Rate extra per block, and never charge past a stop

**Type:** AFK · **Milestone:** AA · **Blocked by:** 216 · **Area:** `central/billing/revenue/metering.py` (`_metered_lines`), `usage_recount.py`, `metered_lines.py`, invoice line descriptions

[ADR 0030](../docs/adr/0030-add-on-allowances-pooled-per-team-with-a-policy-per-include.md) §1, §5.

## Problem

Extra usage is billed only per unit. There is no block price, and no policy stops billing at the allowance, so a stopping plan could still bill the usage that arrived before the service stopped.

## What we want

- **Charge per block:** billed quantity = started blocks × the block rate. The block size comes from the include.
- **Stop:** nothing above the allowance is billed.
- **Hard limit:** with a team extra limit (#218), extra is billed up to the limit only.
- Usage above what is billed stays on the Usage Month row and shows as one invoice line per resource, amount 0, described as "not charged".
- Invoice line text uses `describe_include` for the allowance part.
- Only while the flag is on.

## Acceptance

- 1 TB bandwidth included, 1.05 TB used, block 100 GB at $5: $5.
- AI $25 with Stop, $30.42 used against $30 pooled: $0 billed, $0.42 not charged.
- Storage with an extra limit of $10 at $0.10/GB and 200 GB extra: $10 billed, 100 GB not charged.
- `billed_quantity` stamped on the row matches the line.
- PR description: design screen 7 and a real invoice screenshot.
