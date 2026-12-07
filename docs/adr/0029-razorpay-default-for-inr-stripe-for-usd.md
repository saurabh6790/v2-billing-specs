# Razorpay is the default gateway for INR, and Stripe is the default for USD

Date: 2026-12-03

[ADR 0023](0023-stripe-first-by-capability-two-payment-surfaces.md) sends every INR instrument that Stripe India can carry to Stripe: Visa, Mastercard and Amex cards, and card mandates on Visa and Mastercard. Razorpay gets only what Stripe cannot carry: RuPay, UPI and netbanking. So a team in India pays on two gateways, and the picker asks the customer for the card network before they enter the card.

This costs us in four places:

- Two reconciliations and two sets of decline codes for one currency.
- A picker that asks a question about card networks that most customers cannot answer.
- The Stripe INR row was the currency default, so paying an invoice by hand made a Stripe order while the console opened Razorpay Checkout (issue 166). No Manual Checkout team in India could pay an invoice on the invoice page.
- On production, 10 active Stripe INR cards against 3 active Razorpay INR methods: the split adds work and does not bring volume.

Razorpay can carry every INR instrument alone: Visa, Mastercard, RuPay, Amex and Diners cards for one-time payments; card mandates on Visa, Mastercard and RuPay; UPI and UPI Autopay; netbanking. Recurring payments are enabled on our live Razorpay account (confirmed 2 Dec 2026). The adapter already registers card mandates and charges them off-session.

## Decision

**1. The default gateway of a currency is its card gateway. INR: Razorpay. USD: Stripe.** A team billed in India is billed in INR, and a team billed elsewhere is billed in USD, so the currency is enough to route. A change of the default is configuration on the `Payment Gateway Currency` row, not code.

**2. Razorpay is a gateway for INR only** ([212](../../issues/212-non-indian-teams-stripe-only.md)). It keeps a USD row only to settle PayPal in the "Via Razorpay" mode, which teams that move from Frappe Cloud v1 use. A Razorpay row cannot be the default for any currency other than INR.

**3. The INR surfaces have one card tile, on Razorpay.**

| Surface | Instruments, all on Razorpay |
|---|---|
| Wallet recharge | Card (any network), UPI, netbanking |
| Auto-pay mandate | Card (Visa, Mastercard, RuPay), UPI Autopay |

The separate "RuPay card" tile goes. Amex and Diners can pay but cannot auto-pay, as before, and the auto-pay surface keeps saying so.

**4. Existing Stripe INR methods are kept until the team replaces them.** A new mandate needs the customer to authenticate again, so nothing is moved for the customer. The console asks the team to add a card or UPI on Razorpay. When the new Razorpay method becomes Active, Central revokes the Stripe India e-mandate first, then sets the Stripe method to `Cancelled` and makes the Razorpay method primary. If Stripe refuses the revoke, the Stripe method stays active and the error is on the record. The Payment Method controller does this, so every path that activates a method does it.

**5. Stripe keeps a non-default INR row** while any Stripe INR method or refundable Stripe INR payment exists. Refunds and disputes go to the gateway of the payment.

## What stays from ADR 0022 and ADR 0023

- The gateway is a property of the payment method (ADR 0022 decision 4).
- Fallback offers another rail only after a terminal decline (ADR 0022 decision 5). With one INR card gateway, INR has no second card rail to offer.
- The silent-debit ceiling is on the currency row, and ₹15,000 for INR (ADR 0022 decision 6, ADR 0005).
- `auto_charge` (ADR 0022 decision 7) and routing as configuration (ADR 0022 decision 8).
- Recharge and mandate are separate surfaces (ADR 0023 decision 3), with the instrument lists above.
- The pre-debit notice belongs to whoever runs the rail (ADR 0023 decision 6). INR card debits move from Stripe's notice and 26-hour hold to our own notice 24 hours before the debit.

## What this rules out

**Moving existing cards for the customer.** Neither gateway can move a mandate. A silent switch would make the next debit fail.

**Keeping Stripe as the INR card gateway for Visa and Mastercard only.** It keeps the network question in the picker and the two reconciliations, which are the costs this ADR removes.

## Consequences

- ADR 0023 decisions 1 and 2, and the INR rows of decision 3, are replaced by decisions 1 and 3 above.
- A data patch makes the Razorpay INR row the default. This alone fixes issue 166. New INR cards stay on Stripe until the card tile follows the currency default.
- The payment success report by gateway, network and currency (ADR 0022 decision 8) shows Razorpay INR cards from the first day.
- eNACH for INR bills above ₹15,000 (issue 190) is now a Razorpay-only question.
