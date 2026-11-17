# Daily usage store for metered services (D8)

How Cargo and Grove keep usage today, what Central does with it, and a design for
storing usage per day in Central so a month's usage can be compared with what a
bundle includes. Evidence: Cargo `d0f6f0c` (6 Nov 2026), Grove `e028f25`
(9 Nov 2026), central `a95b491e`, production backup of 3 Nov 2026.

## What each service keeps

| | Cargo (object storage) | Grove (AI inference) |
|---|---|---|
| What it counts | Bytes and object count per bucket, kept by Garage as it writes | Requests and token counters per API key, counted by the `pathway` gateway |
| Kept per day? | **No.** `get_usage` returns the current reading only (`cargo/object_storage/doctype/bucket/bucket.py:226-240`); nothing is stored per day or per month | **Yes.** One `Usage Record` per API key per UTC day per drain, with requests, `total_tokens`, per-model JSON detail, and `cost` in USD (Grove's sell price) |
| Kind of meter | Level (a reading at a moment) | Sum (a count over a day) |
| Who prices it | Nobody: Central must | Grove, in USD, at the `Model Pricing` the gateway tagged the request with |
| How Central reads it | `POST cargo.object_storage.api.bucket.get_usage` with a Central-minted token (`docs/central-contract.md`) | `grove.api.usage.usage(teams, pulled_after, pulled_until)`: totals per team and model, plus `daily_summary` per UTC day, for records that **landed** in the window (`grove/api/usage.py:19-71`) |
| Retention at the source | None (no history) | Usage Records older than 90 days are purged (`usage_record.py:13`) |
| Day boundary | Whenever Central reads | UTC day of the gateway's clock |

Grove's README states the contract: "AI is billed in arrears by Central … Central
bills what landed since its last invoice from `api.usage.usage(pulled_after=,
pulled_until=)`, its Credit Wallet used first. Grove holds no money."

## What Central does today

- **Storage.** A daily job reads every bucket's current bytes and adds
  `GiB × new days / days in month` to one monthly Usage Rollup per subscription, with
  the day number as its sequence (`central/billing/revenue/storage_usage.py:18-63`).
  The Remote Storage category is Incremental, so the increments add up correctly.
  The individual days are not kept. A missed day is billed at the next day's size.
  The unit is GiB (`BYTES_PER_GIB = 1024**3`) labelled GB.
  Production: 4 rollups, all internal teams, 2.05 GB-months in October, rate ₹0
  (no Storage price in the catalog), allowance 0.
- **AI.** Not billed. `Team Service` says "AI is prepaid at Grove, so it has no
  subscription here" (`central/services/doctype/team_service/team_service.py:123`),
  which contradicts Grove. `GroveClient.get_usage` accepts `pulled_after` and
  `pulled_until` (`central/integrations/grove.py:150-170`), but no billing code calls
  it. The AI Tokens category exists (Authoritative, Postpaid Overage) with no plan.
  Production: 8 active AI services (1 external since 30 Oct, 7 internal since 8
  Oct), 0 subscriptions, 0 usage rows, 51 trial keys.
- **Bundles.** Service plans include no allowance (Storage plan: 0 GB). VM plans
  promise 1 TB of transfer a month ("Every server includes 1 TB of transfer a
  month", `PlanGroup.vue:222-226`); nothing meters transfer.
- **Monthly spine that already works.** `Usage Rollup` stamps the locked rate and
  allowance at first receipt, and `metered_line_items` bills
  `max(0, quantity − allowance) × rate` (`central/billing/revenue/metering.py`). It is
  the right place for the monthly figure; it lacks the days under it.

## Design: Usage Day ledger, pushed daily values (ADR 0026)

Built to hold at go-live scale: thousands of buckets now, and more services (AI, email, PDF,
transfer) on the same path. ADR 0026 amends ADR 0025 ([metered-services.md](../../metered-services.md)).

### Scale

About 10,000 subjects across 4 services, one row per subject, meter and day: about 15 million rows
a year, 4 to 5 GB with indexes. MariaDB holds that with batched writes and indexes that match the
queries. The risks at this size are how rows arrive and how the month is computed, not storage.

### Store

A new DocType **Usage Day**, one row per service, subject, meter and UTC day:

| Field | Meaning |
|---|---|
| `service`, `meter` | The `Service` record and its `Service Meter` key (ADR 0025 registry) |
| `team`, `subscription` | Who is billed, and under which subscription (from `Team Service`) |
| `resource_type` | The catalog resource it is rated as (Storage, AI Usage) |
| `subject` | The bucket, or the Grove team and model |
| `day` | The UTC day the usage happened |
| `aggregation` | Level (the day's peak) or Sum (the day's total), from the meter |
| `quantity`, `unit` | GB for storage (bytes ÷ 10⁹, D-23); tokens or requests for AI |
| `source_amount`, `source_currency` | Grove's USD cost for the day (D-20) |
| `as_of` | When the service took the reading (UTC), the order guard for Sum meters |
| `estimated` | Set when Central filled a missing day (D-27) |
| `landed_at` | When Central last wrote the row |
| `invoice` | Set when the invoice that used the day is issued; never changed after |

- Unique on (service, subject, meter, day). A repeated line updates the same row or nothing.
- Written in bulk: one statement per report batch, not one document per line. A Level row keeps
  the higher of its value and the new one; a Sum row takes the value with the newer `as_of`.
- A row with an `invoice` is never changed. No role may create, write or delete rows in Desk.
- Indexes: (subscription, day) for the recount, (invoice) for audit, (team, day) for the daily chart.
- Kept 13 months, then folded into monthly totals. The issued invoice in ERPNext is the legal record.

### How other object stores bill storage (for D-24)

| Provider | Measure | Empty bucket | Minimum duration |
|---|---|---|---|
| Amazon S3 | Byte-hours over the month, as GB-month | Bills nothing | None on Standard; 30 days on Standard-IA, 90 to 180 on Glacier classes |
| Cloudflare R2 | Average of each day's peak storage over the month | Bills nothing | None |
| Backblaze B2 | Byte-hours | Bills nothing | None |
| Wasabi | GB-month | 1 TB monthly minimum | 90 days (pay as you go) |

Garage gives only the current size, so storage follows R2: Cargo samples each bucket every few
minutes, keeps the day's peak, and reports it; the Usage Day holds that peak, and GB-month = sum
of daily peaks ÷ days in the month. A day on which the bucket held 0 bytes bills 0. No minimum
duration.


### Collect: services push, with an outbox

- **Report.** Each service sends signed batches to `central.billing.api.metering.report` (ADR 0025
  signature and subject lookup), at most 1,000 lines a call, hourly by default. A line is
  `{subject, meter, day, value, as_of}`; `value` is the day's value so far (the peak for a Level
  meter, the total for a Sum meter), never a change since the last report.
- **Cargo** reads Garage's counters locally every few minutes, keeps each bucket's day peak, and
  pushes once an hour per region. **Grove** pushes per team, model and UTC day from its Usage
  Records (#186).
- **Outbox.** A service keeps every day not yet confirmed by Central for at least 30 days, and each
  report carries all unconfirmed days. If Central is down, the service keeps measuring; the next
  accepted report fills every day in full. Cargo adds a small outbox table; Grove's Usage Records
  (90 days) already serve.
- **Bridge.** Until Cargo pushes, a Central job reads buckets in pages (fanned out, each bucket
  isolated) and writes the same rows.
- **Checks.** Central pulls once a day as a reconciliation check (Grove's landing-window usage,
  Cargo's bucket usage). A service silent for twice its cadence raises an operator alert.

### Days are UTC

Every service counts days in UTC, as Grove, S3 and R2 do. A day belongs to the month of its UTC
date, so a request at 1 Nov 02:00 IST (31 Oct 20:30 UTC) is billed in October. Whole days are the
unit, so no usage is split or counted twice across a month boundary.

### Missing days

48 hours after a UTC day ends, one set-based job gives every subject that was active that day with
no row the last reading, marked `estimated` (D-27). A real line that arrives later replaces the
estimate while the day is not invoiced.

### Bill

1. **Recount what changed.** A report marks its subscription-month as changed. A paged background
   job recomputes only changed months, one grouped query per page, and writes the monthly
   `Usage Rollup` (Authoritative): Level = sum of daily peaks ÷ days in the month (GB-month, as R2);
   Sum = sum of the days. The Overview reads the rollup, at most one job-run behind.
2. **Draft after the UTC month closes.** The monthly draft run is at 08:00 IST on the 1st, after
   the UTC month has closed (05:30 IST). The draft recounts each usage month from the days not yet
   invoiced up to its period end, and stamps the invoice on each day and monthly rollup it bills.
   A stamped month is never recounted.
3. **Late days carry over.** A day that arrives after its month was billed goes into the next open
   month's rollup (a storage day as its peak ÷ the days in its own month), so nothing is lost or
   billed twice. A reissue clears the cancelled invoice's stamps so the replacement bills the same
   days; a cancel without a reissue keeps them (a refund is not billed again). A month whose draft
   ran without an invoice (below the minimum) is closed, and its days carry to the next invoice.
4. **Rate as today.** The rollup's locked rate and allowance, and
   `max(0, quantity − allowance) × rate`, stay as built (`central/billing/revenue/metering.py`). The
   allowance comes from the plan's base offering, per subscription, never pooled (D-22). One storage
   line per team lists each bucket in its details.

### Show

The customer sees a daily chart per service and "used X of Y included this month"
from the Usage Days, the same rows the invoice used. Today the console's AI usage
comes straight from Grove and storage shows nothing per day.

### Showing AI in INR

Grove prices in USD and the invoice converts at the billing day's rate (D-21). An
Overview that converts at each day's rate would change the INR price of the same
usage from day to day, and would not match the invoice. Decided (D-26): one
rate per month.

- On the billing day (the 1st), Central reads the USD to INR rate (ERPNext Currency
  Exchange for that date, so ERPNext's Sales Invoice uses the same rate) and fixes it
  for the month that starts.
- Each AI Usage Day for an INR team stores the USD amount and the INR amount at the
  month's rate.
- The Overview, the AI price list and the daily chart show INR at that rate, with
  "Rate for November: ₹84.10 per US$1" next to them.
- The month's invoice uses the same rate and prints it on the AI line.

Frappe carries one month of rate change on AI revenue: if the rate is 94 on the 1st
and 96 on the 30th, the month is billed at 94 and Frappe absorbs about 2.1 %; the
96 becomes next month's rate. No margin is added for now.

## Decisions

| ID | Question | Status |
|---|---|---|
| D-20 | Who rates AI? | **Decided:** Grove's USD price |
| D-21 | AI for INR teams? | **Decided:** convert at the billing day's rate |
| D-22 | What is bundled? | **Decided:** the plan's base offering, per subscription |
| D-23 | Storage unit? | **Decided:** GB (10⁹) |
| D-24 | A day with nothing stored? | **Decided:** bill only what is stored, as S3 does; an empty bucket bills nothing |
| D-27 | A day the reading job did not run? | **Decided:** the last reading, marked estimated |
| D-26 | How the Overview shows AI in INR | **Decided:** one rate per month, above |
| D-28 | How usage reaches Central | **Decided (17 Nov):** services push the day's value so far, signed; 30-day outbox; Central pulls only as a check |
| D-29 | Which clock a day uses | **Decided (17 Nov):** UTC days; the monthly draft runs at 08:00 IST on the 1st, after the UTC month closes; a day that arrives later goes on the next invoice |
| D-30 | How long days are kept | **Decided (17 Nov):** 13 months, then folded into monthly totals |

## Order

1. Central core (#187): `Service` registry and signed `report` (ported from the unpushed central
   branch `feat/metered-services-platform`, 26 Oct), `Usage Day`, bulk writes, recount job,
   missing-day fill, issue after the UTC close with carry-over, retention, and the paged storage bridge.
2. Cargo pushes with an outbox; the bridge is removed.
3. Grove reports AI into the ledger, then AI subscriptions and billing (#186).
4. Storage price (#188; needs a price from finance).
5. Bundled transfer (#189).
