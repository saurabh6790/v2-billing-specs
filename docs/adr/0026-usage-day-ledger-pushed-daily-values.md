# Metered usage is kept per day, pushed by the service as the day's value so far

Date: 2026-11-17

ADR 0025 made each service report its totals and levels to Central, signed with its own secret. It
kept one running row per subject and month (`Usage Rollup`) and integrated a storage level into
byte-hours on that row. That design keeps no days, so a month cannot be shown per day, audited,
checked against a bundle during the month, or rebuilt after a fault (teardown CB-48, issue #187).
It also has to hold at go-live scale: thousands of buckets now, and more services (AI, email, PDF,
transfer) on the same path.

Design: [daily-usage-store.md](../../central-billing-teardown/13-brainstorming/daily-usage-store.md).

## Decision

**Central keeps one `Usage Day` row per service, subject, meter and UTC day. Each service pushes the
day's value so far in signed batches, and keeps every day it has not had confirmed for 30 days. The
monthly `Usage Rollup` is computed from the days, and each invoice bills, and is stamped on, the
days not yet invoiced.**

- **Days, not a running total.** A `Usage Day` row holds one subject's value for one meter on one
  UTC day. A Level meter (storage) holds the day's peak. A Sum meter (AI spend, emails) holds the
  day's total. The monthly figure is derived: the sum of the daily peaks divided by the days in
  the month for a Level meter, as Cloudflare R2 bills storage; the sum of the days for a Sum meter.
  This replaces ADR 0025's byte-hour integration on the rollup.
- **The service pushes; Central does not pull.** Each service reports on a schedule (hourly by
  default) to `central.billing.api.metering.report`, signed with the HMAC secret on its `Service`
  record, at most 1,000 lines a call. A line names the subject, the meter, the UTC `day` and the
  day's value so far, with `as_of`. Central pulls only as a daily reconciliation check.
- **The service keeps an outbox.** A service keeps each day's value until Central confirms the
  line, for at least 30 days. When Central is unreachable the service keeps measuring, and the
  next accepted report carries every unconfirmed day in full. Cargo adds a small table for this;
  Grove's Usage Records (kept 90 days) already serve.
- **Re-sending is harmless.** Every line is the day's value so far, never a change since the last
  report. Central keeps the higher value for a Level meter and the value with the newer `as_of` for
  a Sum meter. A repeated, late or reordered line cannot count twice or lose a day.
- **Days are UTC.** Every service counts days in UTC, as Grove, S3 and R2 do. A day belongs to the
  calendar month of its UTC date. A request at 1 Nov 02:00 IST (31 Oct 20:30 UTC) is October's.
- **Drafted after the UTC month closes; late days carry over.** The monthly draft run moves from
  00:00 to 08:00 IST on the 1st, after the UTC month has closed (05:30 IST). The draft recounts
  each usage month from the days not yet invoiced up to its period end, and the invoice is stamped
  on each day and on each monthly rollup it bills. A stamped month is never recounted.
  A day that arrives later, for example from an outbox catching up after an outage, is billed on
  the next month's invoice. A stamped day is never changed, so no day is billed twice or lost.
  Reissuing an invoice clears the cancelled invoice's stamps, so the replacement bills the same
  days. A cancel without a reissue keeps them stamped: a refunded customer is not billed for the
  same usage again. A month whose draft ran without an invoice (below the minimum, or nothing else
  to bill) is closed, and its days go on the next invoice. An invoice stamps exactly the days and
  rollups it billed.
- **A missing day is estimated late, and replaced if the real value comes.** 48 hours after a UTC
  day ends, a subject that was active with no line for it gets the last reading, marked estimated
  (D-27). A real line that arrives later replaces the estimate while the day is not invoiced.
- **Recount only what changed.** A report marks its subscription-month as changed. A paged
  background job recomputes only changed months, with one grouped query per page. The rollup's
  locked rate and allowance, and the invoice lines built from it, stay as they are.
- **Bounded retention.** Days are kept 13 months, then folded into monthly totals. The issued
  invoice in ERPNext stays the legal record.

## Consequences

- New DocType `Usage Day`, unique on (service, subject, meter, day), written in bulk (one statement
  per report batch), with no create, write or delete for any role.
- `Usage Rollup` keeps one row per subject, meter and month. ADR 0025's `last_level` and the
  byte-hour integration are not built.
- Cargo adds an hourly reporter and an outbox table, and signs with the storage `Service` secret.
  Until it ships, a Central job reads buckets in pages and feeds the same ledger.
- Grove reports per team, model and UTC day from its Usage Records (#186).
- Silence from a service for twice its cadence raises an operator alert.
- At about 10,000 subjects across 4 services the ledger holds about 15 million rows a year; with
  13-month retention it stays near 16 million rows.

## Considered and rejected

- **Central pulls each service.** Needs a client per service. A Central outage loses Cargo's
  readings for those hours, because Cargo keeps no history.
- **Integrate levels into byte-hours on the monthly row (ADR 0025).** Exact to the hour, but keeps
  no days, so nothing can be shown, audited or rebuilt per day.
- **Bill by IST month.** A UTC day would need splitting across two IST months. A storage peak is
  per day and cannot be split honestly, and totals would differ from the customer's own S3 tools.
- **Hold invoices until late lines have had 48 hours (the 3rd).** Moves credits, notices and the
  charge for payment days 1 and 2 by two days or more, for a gap that carry-over closes anyway.
- **One row per hourly reading.** 24 rows per subject per day for no billing gain over the daily
  peak.

## Supersedes / amends

- Amends [ADR 0025](0025-metered-services-report-levels-and-totals-not-events.md): days replace the
  byte-hour integration, report lines carry a UTC `day`, and services keep an outbox.
- Keeps ADR 0025's `Service` registry, signed report, subject lookup through `Team Service`, and
  service limits.
- Builds on [ADR 0015](0015-consumer-service-metering-api-contract.md) and
  [ADR 0010](0010-price-lock-folded-into-subscription-change.md) (locked rate on the rollup).
