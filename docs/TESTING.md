# Testing and acceptance matrix

No tests of live software have been run. Use isolated deterministic fixture tests initially (document as mock-only), verified schema/contract tests, staging integration, device E2E and release smoke. Use sanitized data, controllable clock in Indian/Maldives, documented money precision; avoid real money/orders/admin changes.

| Test ID | Scope and cases | Expected |
|---|---|---|
| T01 | Add outlet #8; edit hours, address, contact; change name/type; disable if supported | Correct directory/detail updates without app release |
| T02 | Hours overnight/split/closed/missing/clock boundary/resume | Accurate schedule/status, no order acceptance inference |
| T03 | 80/20 emphasis; changing counts; long labels; large text | Food primary, dynamic grid, no clipping, accessible navigation |
| T04 | Promo percentages/fixed/free item/cap; subtotal before promo; quantity; product/category descendant, item-only | Authoritative quote matches configured policy |
| T05 | Promo day/time overnight; starts/ends; empty vs selected channels/types/outlets; all future outlets | No wrong-scope promotion |
| T06 | Promo code signed-in website pickup/delivery vs guest/table; mobile mapping | Correct code rules, no unauthorized auto-applying |
| T07 | Promo usage, budget limit, cancellation restoration, stacking and priority ties | POS correct, no over-redemption under concurrency |
| T08 | Voucher live batch not issued; issue-based expiry, priority, wrong user, double redeem | Only owned valid vouchers, no duplicate use |
| T09 | All five banner types, long text, coords extremes, phone/wide, broken art, wash/alignment, no picture strip | Correct safe dynamic render, no duplicate baked text |
| T10 | Banner placement/client, order ascending, schedules, unknown type, no banners, invalid links | Filtered correct layout, no inert CTA |
| T11 | Campaign inactivity episode, cooldown, tier weekly, budget hard stop; repeat refresh | POS issuance only, no duplicate, correct customer |
| T12 | Programme active toggle, tiers added/revised, rolling window, no tier/highest tier | Dynamic correct card, progress only verified |
| T13 | Coin cap currently 50% then changed; low balance; GST/service pre-coins; concurrent spend/refund | Quote authoritative, no overspend |
| T14 | Rate any stars, already rated, incomplete, zero rate and changed rate | Once per completed order, configured timing |
| T15 | Referral first completed order/manual payout, zero sides, changed rate | One eligible reward, no duplicate |
| T16 | Earning rules/challenges empty, unsupported, pause (once contract exists) | No invented content/awards |
| T17 | Auth/session expiration, logout/account switch, wrong-user IDs, admin endpoint denial | No cross-account data; admin inaccessible |
| T18 | Catalog/quote stale, modifier/variant invalid, closing outlet, duplicate order, timeout | Revalidate, reconcile, no false success |
| T19 | Payment failure/pending/duplicate callback, refund, amount mismatch | No duplicate charge; server-confirmed receipt |
| T20 | Order tracking statuses, stale/offline, unknown, terminal and own/other order | Accurate scoped display and safe fallback |
| T21 | Deep link cold/warm, bad URL, auth, deleted target, coming soon | Safe validated navigation |
| T22 | Slow network, POS outage, rate limit, invalid payload, duplicate requests | Bounded retry, skeleton/fallback, no silent fake data |
| T23 | iOS/Android safe area, keyboard, accessibility text scale, reduced motion, low-memory | Responsive usable screens |
| T24 | Privacy/logs/cache, secrets scan, external image/URL validation | No secrets or sensitive cross-user data |

Record actual execution command, environment/fixture source, expected/actual, evidence, defect and reviewer. Add exact boundaries after contract verification. Do not mark passed without execution. Proposed acceptance gates: all critical checkout/security tests pass in staging; platform builds and smoke passed; no severe open issues; owner approves UX and launch scope.
