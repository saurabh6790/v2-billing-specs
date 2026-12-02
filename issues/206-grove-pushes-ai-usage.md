# 206 — Grove sends Central no AI usage; Central pulls it, and a missed pull waits for the next one

**Type:** HITL · **Milestone:** TD · **Priority:** P2 · **Size:** M · **Labels:** `type:feature` `priority:p2` `area:metering`
**Area:** frappe/grove: grove/billing (new reporter and outbox), Grove Settings, grove/billing/README.md. frappe/central: Service `ai` settings only
**Source:** ADR 0026 (17 Nov 2026), ADR 0027 (18 Nov 2026) point 4 "Central pulls until Grove pushes". Code read at grove `e1dcd85` (main; there is no develop branch locally) and central `18e7b124`.

> **Decided (24 Nov 2026, user):** Central sends the report secret to Grove through a new control endpoint; the days re-sent each run are a Grove Settings value, default 3; a correction with no model is sent as `""`.

> **Decided (ADR 0026, ADR 0027):** Grove pushes per team, model and UTC landing day, the day's cost so far, signed with the `ai` Service secret. AI is billed by landing day: the UTC date a Usage Record was created in Grove, not the day it was served. When Grove pushes, Central turns `Service.central_reads` off for `ai` and its hourly bridge stops.

## Problem

- **Central pulls AI usage hourly.** `grove_bridge` calls `grove.api.usage.usage` for each AI team and landing day and writes one Usage Day per model (`central/billing/revenue/grove_bridge.py:80-105`). Each team costs one Grove call per day read. ADR 0026 moves this load to Grove's push.
- **The pull loses precision.** `usage()` returns cost as a float (`grove/api/usage.py:57`), and the bridge multiplies it by 10⁹ (`grove_bridge.py:98`). Grove holds the cost as a decimal to the nano-USD (`grove/pathway/reconcile.py:123-136`).
- **Grove has nothing to push with.** Grove calls Central only to mint a Datum token (`grove/datum.py:16-42`). It has no `ai` report secret, no outbox and no reporter.

## What we want

**In Grove**

- **Build each line from Usage Records.** For each team, model and landing day, sum `grove_cost` from the `usage` JSON of the records created that UTC day (`money_rows`, `grove/billing/doctype/usage_record/usage_record.py:80-119`), as a decimal, sent as an integer in nano-USD. Line: `subject` = Usage Record `team` (the Central team name), `meter` = `cost`, `day` = landing day, `value`, `dimension` = model key, `amount` = the USD cost, `currency` = `USD`.
- **Landing day in UTC.** `creation` is site time (`reconcile.py:78-81`). Convert the day's bounds to site time, as `grove/utils.py:site_datetime` does. Never group on `date(creation)`.
- **Outbox.** A new table, one row per team, model and landing day: value sent, `as_of`, sent at, confirmed at, refused. The reporter recomputes a day's value from the records each time; the row only tracks confirmation.
- **Report hourly.** Send every day that is unconfirmed, or whose value changed since it was confirmed, in signed batches of at most 1,000 lines. Take `as_of` before reading the records. Sign the raw body with HMAC-SHA256, base64, headers `X-Central-Service: ai` and `X-Central-Signature`.
- **Re-send recent days.** Grove's pull commits once per gateway answer (`grove/pathway/usage.py:257`), so a record stamped 23:59:50 UTC can appear after midnight. Each run re-sends the last 2 landing days even when confirmed. Central keeps the line with the newer `as_of`, so this is safe.
- **Confirm from the reply.** An accepted line is confirmed. A rejected line with `retry` true is sent again; with `retry` false (no AI subscription in Central, for example a Press or trial team) it is marked refused and sent again only if its value changes (#204 adds the fields).
- **Never re-send old days.** The 90-day purge deletes records without asking the outbox (`usage_record.py:12, 40-55`). A day older than 30 days is never sent, so a partly purged day cannot replace a correct value in Central.
- **Settings.** `central_report_secret` (Password) on Grove Settings, beside `central_url`. A pause flag stops the reporter. `credential_problems` reports a missing secret.
- **Docs.** `grove/billing/README.md` describes the push and the 30-day window.

**In Central**

- After Grove has pushed for a week with no alert from #204, turn `Service.central_reads` off for `ai`.

## Decisions needed

- **How the secret reaches Grove.** Proposal: set it by hand on both sides at setup (one Grove per environment), like `central_token`.
- **A correction with no model.** A Cost Discrepancy correction can have model `""` (`grove/billing/doctype/cost_discrepancy/cost_discrepancy.py:101-107`). Proposal: send `""`, as the bridge writes today, so switching from pull to push changes no Usage Day.
- **How many past days each run re-sends.** Proposal: 2.

## Acceptance criteria

- [ ] For a team with October records, the pushed Usage Days equal the bridge's, per team, model and landing day, to the nano-USD.
- [ ] A record created at 23:59:50 UTC and committed after midnight bills on its landing day.
- [ ] A negative correction reduces that landing day's line.
- [ ] Central down for a day: the next report carries every unconfirmed day; nothing is billed twice.
- [ ] A team without an AI subscription is refused once and not sent again until its value changes.
- [ ] A day older than 30 days is never sent.
- [ ] Tests in Grove mock Central; Central's report tests cover an `ai` report.

## Dependencies

- #204 (the reply names each line and carries `retry`; the daily check and silence alert).
- #186 (AI billed from Grove).
