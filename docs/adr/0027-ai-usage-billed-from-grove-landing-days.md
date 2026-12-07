# 0027. AI usage is billed from Grove's landing days

**Status:** Accepted (18 Nov 2026) · **Issue:** #186 · **Builds on:** ADR 0026, D-20, D-21, D-26

## Context

Customers use AI and no invoice includes it (CB-46). Grove holds no money and expects Central to
bill. Central skips AI because it believes Grove is prepaid.

ADR 0026 gave Central a Usage Day ledger. A Usage Day is unique per service, subject, meter and
UTC day, and a billed day never changes. Three facts about Grove decide how AI fits it:

1. A Usage Record is never changed. A correction is a new record that holds only its delta, on
   the day it was resolved (`grove/billing/doctype/usage_record/usage_record.py`, `money_rows`).
2. A record can land at Grove after the day it was served on. Grove reads by served day or by a
   landing window (`pulled_after`..`pulled_until`, on the record's creation time).
3. Grove deletes Usage Records after 90 days. Records from 8 Oct 2026 go from about 6 Jan 2027.

If Central counted by served day, a record that landed after its month was billed would raise the
total of a billed day. The ledger refuses that change, so the usage would never be billed.

## Decision

1. **The day is the landing day.** An AI Usage Day is the cost Grove recorded for one team and one
   model during one UTC day of landing. A landing day's total only grows while the day runs, and is
   final once it ends. A correction lands on its own day, so it arrives as a negative amount on
   that day and is billed on the next invoice. The dashboard Overview counts by served day, so at a
   month boundary it can differ from the invoice by the records that landed late.
2. **The model is a column.** Usage Day gets an optional `dimension` field, part of its unique key.
   AI stores the model there. Storage leaves it empty. A new Grove model needs no setup.
3. **One meter, `cost`, in USD.** A Sum meter, unit USD, value in nano-USD (divisor 10⁹), which is
   Grove's own precision. The meter may be negative (a new `allow_negative` check on Service Meter).
4. **Central pulls until Grove pushes.** An hourly bridge reads each AI team's landing windows from
   `grove.api.usage.usage`, in pages like the storage bridge, and writes one day per team and
   model. Each AI Team Service keeps the landing day it was last read up to. A run reads every day
   from that date through today (UTC), at most seven days at a time, and moves the date only when
   the team's read succeeded. So an outage or a late subscription is caught up on the next run. A
   team with no date starts at `bill_from` or its AI start, whichever is later. When Grove pushes
   signed reports (ADR 0026), the bridge is switched off with `Service.central_reads`.
5. **One rate per month.** A new record, Monthly Exchange Rate (month, from and to currency, rate,
   rate date, source), keeps the USD→INR rate. Central reads it itself from the rate API ERPNext
   uses, Frankfurter v2 (`/rate/USD/INR?date=<1st>`, no key; the base URL is a Billing Settings
   field), and does not depend on ERPNext's Currency Exchange. The month's rate is the API's rate
   for the 1st. It is kept from the 2nd (UTC), or by the month's draft (08:00 IST on the 1st of the
   next month), whichever comes first. Before then, the hourly recount uses it without keeping or
   locking it, and reads it at most once an hour. It is fixed for that month. The Overview, the AI
   price list and that month's invoice use it (D-26). If the API gives no rate and the month's
   rate was never kept, Central uses the latest kept rate of an earlier month and the invoice line
   prints that rate's date. Only when no rate was ever kept does an INR team with AI usage fail
   its draft, and the readiness check reports that before the 1st.
6. **Rating.** Each AI subscription-month-model gets its own Usage Rollup (the rollup gets the same
   `dimension` field). The quantity is the USD cost. The rate is 1 for a USD team, or the month's
   rate for an INR team, locked on the rollup with the rate's date once the rate is stored. No
   allowance. The invoice has one line per model: "AI · <model>", quantity in USD, rate, amount,
   and for INR the rate and its date. No line is ever negative: a model that nets below zero for
   the month bills nothing and carries its credit into that model's next month, as below-minimum
   usage carries. ERPNext refuses negative line rates by default.
7. **Every AI team has a subscription.** An AI plan in the AI Tokens category. A patch subscribes
   the active AI Team Services. The "AI is prepaid at Grove" skip in Team Service is removed.
8. **Usage before billing starts is kept, not billed.** `Service.bill_from` is the first landing day
   that bills; the patch sets it to the deploy day for AI. A day before it is stored with a new
   `written_off` check, which the recount skips and the retention job treats as billed. Before
   deploy, Grove's Revenue report per team since 8 Oct is exported and kept. After deploy, a
   one-off backfill stores every landing day from the first AI service to the day before
   `bill_from`, written off, so the record survives Grove's 90-day purge.

## Consequences

- AI is billed in arrears on the monthly invoice, wallet first, like other metered usage.
- The invoice and the Overview can differ at a month boundary by the records that landed late.
- Central reads Grove once per AI team per hour, usually for two days of windows. At thousands of
  teams this is the load ADR 0026 moves to Grove's push.
- A credit for a model the team stops using stays unused until the team uses that model again.
- An INR team's AI cost depends on one stored rate per month, taken from a public rate API. When
  the API is down at the draft, the rate can be an earlier month's; the line shows the rate's date.
- AI usage before the deploy day is never charged.

## Rejected

- **Served day.** It matches the Overview, but a late record for a billed day is never billed.
- **One meter per model.** No schema change, but every new model would need a registry row before
  it can bill, and a line for an unknown model is rejected.
- **Wait for Grove's push.** AI stays unbilled until Grove ships it, and October's records are
  purged meanwhile.
