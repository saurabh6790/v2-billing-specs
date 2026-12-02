# 212 — A team billed in USD can land on Razorpay when it adds a payment method

**Type:** AFK · **Milestone:** SP · **Priority:** P2 · **Size:** S · **Labels:** `type:fix` `priority:p2` `area:payments`
**Area:** central/billing/api/dashboard/_shared.py (`_add_method_gateway`), api/billing_api.py (`_resolve_add_gateway`), Payment Gateway Currency data
**Source:** Decision of 2 Dec 2026: Stripe is the primary gateway for every team outside India. Follows [ADR 0023](../docs/adr/0023-stripe-first-by-capability-two-payment-surfaces.md).

## Problem
A team outside India is billed in USD (`currency_for_country`, `BillingProfile.validate_currency_matches_country`). Most USD paths already use Stripe: Stripe is the USD default gateway, and the instrument catalogue offers only the Stripe card to USD teams.

One path does not. `_add_method_gateway(currency)` prefers Razorpay for any currency that an enabled Razorpay gateway handles, also when Razorpay is not the default. The restore of production (`prod-central-bck`) has a Razorpay row for USD (`is_default` 0). So a USD team that adds a method without a gateway choice (`api/billing_api.py:_resolve_add_gateway`, `api/dashboard/methods.py:201`) gets a Razorpay order.

State on the restore, 2 Dec 2026: 512 USD profiles, all outside India. 8 active USD methods, all Stripe cards. No USD method is on Razorpay yet.

## What we want
- Razorpay is used only for INR. The Razorpay preference in `_add_method_gateway` applies only to INR.
- A data patch removes the USD row from the Razorpay gateway.
- `Payment Gateway Currency` refuses a non-INR row on Razorpay, so the configuration cannot drift back.
- PayPal stays as it is: disabled, and a choice the customer makes, never a default.

## Acceptance criteria
- [ ] A USD team that adds a payment method or tops up without a gateway choice always gets Stripe.
- [ ] Saving a USD row on the Razorpay gateway fails with a clear message.
- [ ] One table-driven test covers the add-method gateway for USD and INR, with Razorpay enabled for both.
- [ ] `docs/` in central names the rule: outside India, Stripe.

## Dependencies
None. Independent of #213.
