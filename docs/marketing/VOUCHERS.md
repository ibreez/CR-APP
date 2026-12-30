# Vouchers — confirmed POS batch form

| Field | Confirmed behavior |
|---|---|
| Name | Batch title |
| Worth per voucher | Monetary face value |
| Valid for | Days from issue (not creation) |
| Priority | Higher wins when cart could use vouchers from multiple batches |
| Live as soon as created | Batch activation at creation |

Creating a live batch does not establish that every customer receives one. Issuance policy, individual identifiers, expiry exact boundary/zone, eligibility, redemption/partial use, currency rounding, cancellation/restore and interactions with promotions/coins are OPEN. Campaign rewards can be monetary or free item; do not infer all batch vouchers can represent free products without contract.

Proposed wallet under Club/profile: issued to current authenticated customer, title, amount or reward, validity and appropriate state (available, redeemed, expired only if supported). Show relevant eligible vouchers at checkout; let POS decide priority/selection and actual redemption. Never show all batches to customers as owned rewards. Do not reveal voucher identifiers/codes across accounts; refresh private wallet after redemption. Never assume split/partial use or stackability. Quote and final transaction on POS/backend; show result. Test live batch without issuance, days-from-issue calculation, expired, wrong-user, overlapping priority, retries and concurrent redemption; null/unknown values do not create free currency.
