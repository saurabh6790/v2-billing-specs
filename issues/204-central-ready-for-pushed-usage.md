# 204 — Central cannot tell a service which usage line it refused, and nothing notices when a service stops reporting

**Status:** Done. Checked against central develop 8e38cc1d on 2026-12-07: `service_reports.py` _refused; 099e13b6 usage checks and silent services alert.

**Type:** HITL · **Milestone:** TD · **Priority:** P2 · **Size:** M · **Labels:** `type:feature` `priority:p2` `area:metering`
**Area:** central/billing/revenue/service_reports.py, central/services/doctype/service, central/billing/platform/alerts.py, central/billing/revenue/storage_bridge.py, central/billing/revenue/grove_bridge.py
**Source:** ADR 0026 (17 Nov 2026), [daily-usage-store.md](../central-billing-teardown/13-brainstorming/daily-usage-store.md) "Checks". Code read at central `18e7b124`.

> **Decided (24 Nov 2026, user):** tolerance 1 % for storage and 0.01 USD per team, model and day for AI; a difference only alerts, the check writes no usage; Central keeps its storage samples in a small table for 7 days.

> ADR 0026 decided that each service pushes the day's value so far, and that "Central pulls once a day as a reconciliation check" and "a service silent for twice its cadence raises an operator alert". #187 built the ledger and the signed `report` endpoint, but not the checks. This issue is the Central part that #205 (Cargo) and #206 (Grove) need before they push.

## Problem

1. **The reply does not name the refused line.** `accept_report` returns `rejected: [{subject, reason}]` (`service_reports.py:34-47`). A service keeps an outbox per subject, meter, day and dimension. With only the subject, it cannot tell which line to confirm and which to send again. A write conflict ("the day changed at the same time; send it again", `:43-46`) and a line that can never be stored ("unknown subject", "unknown meter") look the same, so a service either retries a dead line for 30 days or drops one it should resend.
2. **Nobody notices silence.** `Service.expected_cadence` says "Silence for twice this long is an alert", but no code reads it. Central does not record when a service last reported.
3. **No reconciliation check.** When a service pushes, `Service.central_reads` is turned off and the hourly bridges stop (`storage_bridge.py:20`, `grove_bridge.py:30`). Nothing then compares what the service pushed with what it holds. A reporter that drops a subject, or reports the wrong unit, bills wrong with no signal.

## What we want

- **The reply names each line.** Each rejected entry carries `subject`, `meter`, `day`, `dimension` and a `retry` flag: true for a conflict, false for a line that cannot be stored. Accepted lines need no echo. Existing callers keep working.
- **Central records each accepted report** on the Service: when it came and its `as_of`.
- **Silence alert.** A service with `central_reads` off and no accepted report for twice `expected_cadence` raises an operator alert (one alert per service, not one per hour, as the alert digest already does).
- **Daily check.** For each service with `central_reads` off, a daily job reads the service the old way and compares with the stored Usage Days. A difference above a tolerance is an operator alert. The check writes no Usage Day.
  - **Storage.** Cargo keeps no history, so the check samples each billed bucket once during day D (UTC) and keeps the sample. After D closes, D's stored peak must be at least the sample. A missing day is already flagged by readiness M1.
  - **AI.** Grove keeps its records, so the check reads yesterday's landing window per team and model (`grove.api.usage.usage` with `pulled_after`/`pulled_until`) and compares with the stored day.

## Decisions needed

- **Tolerance** for the daily check. Proposal: storage, the stored peak below Central's sample by more than 1 % (a peak can only be at or above any one reading that day); AI, more than 0.01 USD per team, model and day. Grove's pull commits after a whole gateway answer, so a record can land just after midnight (#206); the AI check runs no earlier than 02:00 UTC.
- **Where the storage sample is kept.** Proposal: a small table (bucket, day, bytes, taken at), kept 7 days.
- **A check difference only alerts.** Proposal: yes, the check never writes a Usage Day. An operator turns `central_reads` back on to let the bridge fill the days.

## Acceptance criteria

- [ ] A report with one conflicting line and one unknown subject returns both, each with its day, meter, dimension and `retry` flag.
- [ ] A service silent for twice its cadence raises one alert; it clears when a report is accepted.
- [ ] With `central_reads` off, the daily check alerts when a stored storage day is below Central's own sample of that day or an AI day differs from Grove's, and stays quiet when they match.
- [ ] With `central_reads` on, neither the silence alert nor the check runs.
- [ ] Tests cover each case. `test_usage_ledger` and the report tests still pass.

## Dependencies

- Builds on #187 (ledger, `report`) and #188 (server backup buckets).
- #205 and #206 depend on the reply change.
