# 209 — A metered line carries only its value, so a dispute cannot be answered once the raw samples are gone

**Type:** AFK · **Milestone:** TD · **Priority:** P1 · **Size:** M · **Labels:** `type:feature` `priority:p1` `area:metering`
**Area:** central report contract (api.metering.report), frappe/cargo usage_report, frappe/grove usage_report
**Source:** ADR 0028 point 3.

## What we want
Each report line carries an `evidence` object; Central stores it with the report body and shows it in the dispute pack.
- Cargo storage: peak, peak_at, readings, first and last reading.
- Grove AI: requests and tokens per model, price version, Usage Record IDs.
- Older senders without evidence still accepted; slot marked "no derivation"; readiness lists such services.

## Dependencies
#207. Cargo and Grove PRs after Central accepts the field.
