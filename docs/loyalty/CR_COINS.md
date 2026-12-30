# CR Coins

## Confirmed programme settings
- Programme active.
- Value of a coin earned; earning formula/units are not supplied by the form.
- Value of a coin spent: what one coin pays towards an order. GST and service charge are calculated on full price before coins.
- Order a voucher can cover (%): cap on how much of one order coins may settle. Currently 50%, configurable and not hardcoded.
- Tier qualification window (days): how far back spending counts towards tier.
- Coins for rating an order; coins for referrer and welcome coins for referred friend (see separate rules).

## App behavior
Read current programme config, balance and available redemption data scoped to customer. Present earning/spending rates only when exact interpretation confirmed. Proposed ledger shows actual transactions, date, source and delta; do not fabricate ledger entries, expiry or earned balance. At checkout show maximum eligible redemption, actual coin count, monetary equivalent, applied tax/service charge and final balance using POS quote. Client may estimate only on clearly labeled mock/example or verified formula; POS must authorize and commit. Coins do not reduce GST/service charge base per provided rule; interaction with other discounts is OPEN. Never permit negative balance, duplicate spend or stale offline redemption. Revalidate when quote changes; refresh balance after order/return/rating/referral. No direct local changes to authoritative balance.

OPEN: earning base/units (spend-to-coins or inverse), rounding, cap basis (subtotal/total and ordering with other benefits), whether coins convert to voucher, coin precision, pending/expiry, earned-on vs redeemed amount, adjustments/refunds/cancellations, multiple outlets, tier multiplier calculation, tax/service charge amount contracts.
Acceptance: configurable cap changed from current 50%, exact cap/insufficient balance, tax and charge unchanged by coin redemption, concurrency two devices, duplicate submit/refund, inactive programme, new rate applied per confirmed date rules.
