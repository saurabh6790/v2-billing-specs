# 205 — Cargo keeps no usage history and sends Central nothing; a missed hourly read loses the day

**Type:** HITL · **Milestone:** TD · **Priority:** P2 · **Size:** M · **Labels:** `type:feature` `priority:p2` `area:metering`
**Area:** frappe/cargo: cargo/object_storage (new sampler, outbox and reporter), Cargo Settings, docs/central-contract.md. frappe/central: central/billing/revenue/service_reports.py, central/services/doctype/team_service/team_service.py
**Source:** ADR 0026 (17 Nov 2026), [daily-usage-store.md](../central-billing-teardown/13-brainstorming/daily-usage-store.md) "Collect: services push, with an outbox". Code read at cargo `87e8133` (develop) and central `18e7b124`.

> **Decided (24 Nov 2026, user):** Central sends the report secret through `cargo.api.webhooks.configure`; the sample interval is a Cargo Settings value, default 15 minutes; Central keeps a deleted bucket's subject for 2 days (resolved from its own Usage Days, no new table).

> **Decided (ADR 0026, D-28):** Cargo reads Garage locally every few minutes, keeps each bucket's peak for the UTC day, and pushes once an hour to `central.billing.api.metering.report`, signed with the storage `Service` secret. It keeps every day Central has not confirmed for at least 30 days. Central's hourly read stays only until this ships.

## Problem

- **Cargo keeps no usage.** `Bucket.get_usage` makes one Garage `GetBucketInfo` call and returns the current bytes (`cargo/object_storage/doctype/bucket/bucket.py:248-263`, `client.py:124-125`). No table or field keeps a reading.
- **Central reads every bucket hourly.** `storage_bridge.read_storage_usage` calls `get_usage` per bucket, team buckets and servers' backup buckets (#188). When Central or the call fails, that hour is never read. A bucket filled and emptied between reads bills nothing. A day with no read bills an estimate.
- **Cargo calls Central for nothing but webhooks.** `docs/central-contract.md:5-6` says Cargo holds no Central credential and calls no Central endpoint. There is no report secret on Cargo.
- **Central would refuse some lines Cargo sends.** `accept_report` takes only subjects that are a Team Service with a subscription (`service_reports.py:32`, `team_service.py:244-255`):
  - A server's backup bucket (#188) has no Team Service, so its lines are "unknown subject". The day's bundle (`Usage Day.included`) is set only by the bridge (`storage_bridge.py:172`).
  - A deleted bucket loses its Team Service with the bucket (`team_service.py:80-90`), so the last day's peak sent after the delete is refused.
  - Buckets Atlas creates are never billed. They come back "unknown subject" with `retry` true (decision c3), so the outbox resends them until its 30-day window drops them.

## What we want

**In Cargo**

- **Sample.** A job every 5 minutes reads each bucket's bytes from Garage, grouped by the bucket's cluster (a region can have more than one), with no row lock on the Bucket. One bucket that fails is logged and skipped.
- **Keep the day's peak.** A new table, one row per bucket and UTC day: peak bytes, taken at, sent at, confirmed at. The day is the UTC date of `datetime.now(UTC)`, never the site date. The row is not a Link to Bucket, so it outlives a deleted bucket.
- **Read before delete.** `Bucket.on_trash` samples the bucket once more before Garage deletes it, so the day keeps its peak.
- **Report hourly.** Every unconfirmed day goes to Central in signed batches of at most 1,000 lines: `subject` = bucket name, `meter` = `bytes_stored`, `day`, `value` = peak bytes, report `as_of` = the time of the newest sample in the batch. Sign the raw body with HMAC-SHA256, base64, headers `X-Central-Service: storage` and `X-Central-Signature`.
- **Confirm from the reply.** An accepted line is confirmed. A rejected line with `retry` true is sent again; with `retry` false it is marked refused and not sent again (#204 adds both).
- **Keep 30 days.** Rows confirmed or refused and older than 30 days are deleted. An unconfirmed row is never deleted before 30 days.
- **Settings.** `central_report_secret` (Password) on Cargo Settings. The URL comes from `central_url`. A pause flag stops the reporter.
- **Metrics.** Outbox depth and oldest unconfirmed day go to Datum with the existing object-storage telemetry.
- **Docs.** `docs/central-contract.md` describes the push.

**In Central**

- `accept_report` takes a server's backup bucket as a subject when the server billed on the line's day, and sets that day's bundle on the line, as the bridge does (`bundled_buckets.billed_subjects_of(service, day)`, `storage_bridge._bundled_reading`). A report can carry several days, so subjects are resolved per day.
- A line for a bucket deleted that day or the day before is still taken, on the subscription the bucket billed. Proposal: keep the deleted bucket's subject (name, team, subscription) for 2 days.
- A line for a bucket Central does not bill is refused as "unknown subject" with `retry` true (decision c3, #204); the outbox drops it after 30 days.
- After Cargo has pushed for a week in a region with no alert from #204, turn `Service.central_reads` off for storage.

## Decisions needed

- **How the secret reaches Cargo.** Proposal: Central sends it through the existing `cargo.api.webhooks.configure` call, as it sends the webhook secret (`cargo/api/webhooks.py:11-31`). One secret per service, set on Central's `storage` Service.
- **Sample interval.** Proposal: 5 minutes. A bucket emptied within 5 minutes of filling can be missed; R2 samples at a similar interval.
- **How long a deleted bucket's subject is kept** in Central. Proposal: 2 days.

## Acceptance criteria

- [ ] A bucket's day row keeps the highest of its samples; a sample after 00:00 UTC starts a new day.
- [ ] Central down for six hours: the next report carries every unconfirmed day in full, and Central bills the same peaks as with no outage.
- [ ] A report sent twice changes nothing in Central.
- [ ] A deleted bucket's last day reaches Central and bills.
- [ ] A server's backup bucket is accepted and its Usage Day carries the day's included storage.
- [ ] An Atlas bucket's line is refused as "unknown subject" and drops out of the outbox after 30 days.
- [ ] Tests in Cargo mock Garage and Central; tests in Central cover the new subjects.

## Dependencies

- #204 (the reply names each line and carries `retry`; the daily check and silence alert).
- #188 (server backup buckets).
