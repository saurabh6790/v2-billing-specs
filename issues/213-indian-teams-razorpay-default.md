# 213 — Razorpay becomes the default gateway for teams in India

**Type:** AFK · **Milestone:** SP · **Priority:** P1 · **Size:** L · **Labels:** `type:feature` `priority:p1` `area:payments`
**Area:** central/billing/payments/instruments.py, api/dashboard/methods.py, api/dashboard/invoices.py (recharge), api/billing_api.py, Payment Gateway Currency data, dashboard `AddMethodDialog.vue`, `TopupDialog.vue`, `useAddPaymentMethod.ts`, `useTopup.ts`, `useAddStripeCard.ts`
**Source:** Decision of 2 Dec 2026: Razorpay is the default gateway for every team in India. This reverses the INR part of [ADR 0022](../docs/adr/0022-stripe-primary-razorpay-carries-the-rest.md) and [ADR 0023](../docs/adr/0023-stripe-first-by-capability-two-payment-surfaces.md), which send Indian Visa, Mastercard and Amex cards to Stripe India.

## Problem
Today an Indian team pays on two gateways. Cards go to Stripe India. RuPay, UPI and netbanking go to Razorpay. The customer must pick "Card" or "RuPay card" before they enter the card, because Stripe India cannot carry RuPay. Two gateways for one currency means two reconciliations, two sets of decline codes, and a picker that asks a question about card networks.

Razorpay can carry every INR instrument by itself: Visa, Mastercard, RuPay, Amex and Diners cards for one-time payments; card mandates on Visa, Mastercard and RuPay; UPI and UPI Autopay; netbanking. The adapter already makes card mandates (`RazorpayAdapter.setup_payment_method`, `method="card"`) and charges them off-session.

## Feasibility (checked 2 Dec 2026)

| Area | Today | Change needed |
|---|---|---|
| Who is Indian | Country India, always INR. Validation enforces it both ways. | None. Route on currency INR. |
| INR default gateway | Stripe (`is_default` 1 on the Stripe INR row) | Data patch: Razorpay INR row becomes the default. Used by `resolve_gateway_for_currency` for invoice checkout, `collection_mode` and `charges._default_gateway`. |
| Instrument catalogue | Card tiles hard-coded to `"adapter": "Stripe"` | The card tile takes the currency default gateway, so INR cards go to Razorpay and USD cards to Stripe. One INR card tile for all networks. The separate "RuPay card" tile goes. |
| Add-method endpoint | Returns the Stripe publishable key and `adapter_key: "Stripe"` for cards | Return the card gateway's own adapter. For INR, the console opens Razorpay Checkout in card mandate mode. |
| Recharge endpoint | Card uses Stripe (`_enabled_gateway_for_currency(currency, "Stripe")`) | Card uses the currency default gateway. |
| Hosted card setup | Stripe only, and refused for INR | No change for INR. Remove the INR branch if nothing else reaches it. |
| Pre-debit notice | Stripe INR: Stripe notifies and holds 26 hours. Razorpay INR: we send our own notice 24 hours before the debit. | No code change. INR card debits move to our notice window. Check the notice copy names a card as well as UPI. |
| ₹15,000 ceiling | Set on both INR rows | No change. It is an RBI rule. |
| Amex and Diners | Can pay, cannot auto-pay | No change. Neither gateway registers a mandate on them. Keep the gap note. |
| Gateway fallback | `enable_gateway_fallback` offers the other rail after a Stripe decline | With one INR gateway, there is no other INR rail for cards. Check that the fallback offers nothing for INR, or remove the INR case. |
| Decline handling | Stripe and Razorpay codes both mapped in `payments/decline.py` | No change. Razorpay codes already map. |
| Existing Stripe INR cards | 10 active on the restore, against 3 active Razorpay INR methods | Keep them, ask the team to add a Razorpay method, and retire the Stripe card when the new one is active. See "Moving existing Stripe cards". |
| Refunds and disputes | Go to the gateway of the payment | No change. A Stripe INR payment refunds on Stripe. |
| Stripe INR row | Enabled | Stays enabled while any Stripe INR method or refundable payment exists. |

Conclusion: feasible. The backend already has every Razorpay flow. Most of the work is in the instrument catalogue, the two picker endpoints and the console dialogs, which assume a Stripe card for every currency.

## What we want
- ADR 0029 records the decision and supersedes the INR rows of ADR 0023 decision 3. Decisions 4 to 7 of ADR 0022 stay (gateway is a property of the method; fallback on terminal declines only; ceiling on the currency row; `auto_charge`).
- The default gateway for each currency decides the card rail. INR: Razorpay. USD: Stripe. A change of the default is configuration, not code.
- INR auto-pay surface: Card (Visa, Mastercard, RuPay) and UPI, both on Razorpay. Amex and Diners note stays.
- INR recharge surface: Card (any network), UPI and netbanking, all on Razorpay.
- Existing Stripe INR methods keep charging on Stripe until the team adds a Razorpay method. See "Moving existing Stripe cards".
- The payment success report by gateway, network and currency (ADR 0022 decision 8) shows Razorpay INR cards from the first day.

## Moving existing Stripe cards (decided 2 Dec 2026)
- An INR team with an active Stripe method keeps being charged on it. Nothing is moved for the customer, because a new mandate needs the customer to authenticate again.
- The console shows that team a notice on the billing overview and on the payment methods list: add your card or UPI again so it is charged through Razorpay. The notice has one action, which opens the add-method dialog on the Razorpay rail.
- When the team's new Razorpay method becomes Active, Central retires every active Stripe INR method of that team, and the new method becomes the primary method:
  - It revokes the India e-mandate at Stripe (detach the Stripe payment method) first. If Stripe refuses, the old method stays active and the failure is logged on the record, so we never show a method as removed while the bank still holds a mandate.
  - It sets the old method to `Cancelled`. It does not delete the row, because Payment Attempts and refunds link to it.
- Put the retirement in the Payment Method controller (status changes to Active), not in the add-method route, so every activation path (webhook, validation job) does it.
- Today `delete_payment_method` hard-deletes the row and revokes only `UPI Autopay` mandates. It does not revoke a Stripe card mandate. Do not reuse it for the retirement.
- The notice goes away when the team has no active Stripe INR method.

## Razorpay account (confirmed 2 Dec 2026)
Razorpay recurring payments are enabled on the live account. Amex and Diners cannot auto-pay on any rail, so they stay one-time only, as today.

## Acceptance criteria
- [ ] A new INR team sees one Card tile and one UPI tile on auto-pay, and Card, UPI and Netbanking on recharge, all on Razorpay.
- [ ] A Visa, a Mastercard and a RuPay card each save as a Razorpay card mandate on test keys and are charged off-session after the pre-debit notice.
- [ ] An INR invoice paid on-session opens Razorpay Checkout.
- [ ] A team that already has an active Stripe INR card is still charged on Stripe, and sees the notice to add a Razorpay method.
- [ ] When that team's Razorpay method becomes Active, the Stripe mandate is revoked at Stripe, the Stripe method is `Cancelled`, the Razorpay method is primary, and the notice goes away.
- [ ] If Stripe refuses the revoke, the Stripe method stays active and the error is on the record.
- [ ] A refund of an earlier Stripe INR payment still goes to Stripe after the Stripe method is retired.
- [ ] USD teams see no change (#212).
- [ ] Billing docs and the console copy describe the new routing. ADR 0029 is in `docs/adr/`.

## Dependencies
#212 (Razorpay limited to INR) should land first, so "default gateway for the currency" is a clean rule.
