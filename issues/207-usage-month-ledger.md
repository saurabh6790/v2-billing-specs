# 207 — Usage is kept per day, one row each, and a day is overwritten without a trace

**Type:** AFK · **Milestone:** TD · **Priority:** P1 · **Size:** L · **Labels:** `type:refactor` `priority:p1` `area:metering`
**Area:** central/billing/revenue (usage_ledger, usage_recount, service_reports, metering), Usage Day, Usage Rollup
**Source:** [ADR 0028](../docs/adr/0028-usage-kept-monthly-with-evidence-for-disputes.md) points 1, 2, 4, 6.

## Problem
`Usage Day` holds one row per service, subject, meter and UTC day (ADR 0026): about 36 million rows a year at 10,000 subjects and 10 meters. A newer report overwrites a day, and nothing records the old value or the report that set it.

## What we want
- `Usage Month`: one row per (service, subject, meter, month) with `d01`–`d31` and per-day metadata (source, report, written off, invoice). Replaces `Usage Day` and folds `Usage Rollup` in.
- `Usage Report`: one row per accepted signed report (service, received, as_of, counts, SHA-256 of the raw body, compressed private body file). Central's own reads and estimates write one too.
- Every writer (pushed reports, Central's storage/AI reads, estimates) writes day slots that name their report.
- Invoice stamps per slot; a stamped slot is never rewritten; a later value for a stamped day is a correction billed on the next invoice as an adjustment line naming the original day and reports.
- Migration folds existing Usage Days and Rollups into month rows; retention 13 months.

## Acceptance criteria
- [ ] Same invoices as today for storage and AI, from month rows.
- [ ] Every billed slot names a report whose body hash verifies.
- [ ] A value arriving for an invoiced day bills as an adjustment next month; the invoiced figure is unchanged.
- [ ] Row count: one per subject, meter and month.

## Dependencies
None. Blocks #208–#212.
