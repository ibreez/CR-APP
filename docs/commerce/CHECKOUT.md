# Checkout — proposed transactional flow

Authentication/guest availability, order types, delivery zones/fees, scheduled pickup and cross-outlet orders OPEN. Confirm actual contracts before enabling.
1. Validate outlet/capability, item IDs/options/availability, fulfillment and customer contact/address as required by POS.
2. Obtain authoritative quote (operation path unknown) for subtotal, discount/voucher/coin amounts, taxes, service, delivery and payable amount. Show changes for user acknowledgement; no fabricated calculations. GST/service calculated before coins per confirmed loyalty rule.
3. User confirms latest quote and approved payment method. Server revalidates and creates order/payment via documented transaction workflow; do not expose admin operations.
4. Disable repeated submit while pending; use supported idempotency and reconcile unknown outcomes by verified lookup. Do not re-create blindly after timeout.
5. Display confirmed order ID/status from POS; refresh private balances and order history after authoritative result. On error retain recoverable cart, explain action and never display false success.

OPEN: guest rules, fulfillment eligibility, taxes and rounding for promo/voucher stacking, quote expiry/revision, inventory reservation, duplicate order/payment treatment, cancellation/refund and required legal/customer fields. Tests: stale quotes, price/stock change, code budget/usage races, voucher/coins race, offline/timeout, double submit, server rejection, no false order success.
