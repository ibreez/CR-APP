# Marketing overview

CONFIRMED modules: promotions, voucher batches, banners, retention campaigns. POS config controls app displays; loyalty is separate but integrated. No separate customer-facing campaign administration. Read linked module rules before implementing.

- Public content: customer-visible banners and offers scoped by outlet, channel/client, time, fulfillment and public visibility supported by POS. Never expose private coupon codes, budgets, admin priority or internal targeting.
- Private content: issued customer vouchers and campaign rewards, loyalty balances/progress. Signed-in ownership enforced.
- Transactions: promotion, voucher and coins may interact; POS/backend validates eligibility, stacking, limits, budgets and total in authoritative quote/commit. Cross-module precedence OPEN.
- Proposed placements: Home featured offers, relevant outlet/menu/product/category, offer detail, cart/checkout, Club wallet and tracking banners. Do not create static fake offers when none.
- Display concise conditions generated from verified public fields or POS human-readable description; use fallback neutral design when no creative. Optional campaign artwork/featured ordering for promotions is proposed only; banners already support visual fields.
- Scheduling/refresh from sync policy; show only valid or explicitly customer-visible scheduled content. Private reward events must not be broadcast to everyone.
- Tests: marketing updates without release; no wrong-client or cross-account leak; budget/usage concurrency; expiry & time boundaries; no duplicated redemption.
