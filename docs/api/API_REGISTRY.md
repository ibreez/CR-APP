# POS API registry

Only one exact method/path supplied; not exercised. The other rows are **operation needs**, not endpoints or guaranteed capabilities. Do not fabricate routes, request fields, response types, auth schemes or event names. Mark VERIFIED only after actual documentation/samples/staging evidence and owner approval. Keep any real OpenAPI specification in this directory when supplied, never synthesize one as if authentic.

| ID | Operation need | Access classification (intended) | Method/path | Status |
|---|---|---|---|---|
| ADM-01 | Re-evaluate every customer's VIP tier | ADMIN ONLY | POST /api/v1/engagement/vip/recalculate | SUPPLIED path/method; not tested; excluded from app |
| OUT-01 | List visible outlets/types/capabilities | Public/customer safe | TBD | Missing contract |
| OUT-02 | Outlet detail, hours, address, contact | Public/customer safe | TBD | Missing contract |
| CAT-01 | Catalogue/category tree, search | Public/customer safe | TBD | Missing contract |
| CAT-02 | Product/options/variants/price/availability | Public/customer safe | TBD | Missing contract |
| MKT-01 | Customer-visible promotions/terms/eligibility | Public or authenticated, TBD | TBD | Missing contract |
| MKT-02 | Active banners by platform/placement | Public/customer safe | TBD | Missing contract |
| MKT-03 | Issued customer vouchers/status | Customer | TBD | Missing contract |
| MKT-04 | Issued campaign rewards | Customer | TBD | Missing contract |
| LOY-01 | Programme public safe config/tiers | Public/customer safe | TBD | Missing contract |
| LOY-02 | Customer tier/spend/progress/perks/balance | Customer | TBD | Missing contract |
| LOY-03 | Ledger/earn/spend info | Customer | TBD | Missing contract |
| LOY-04 | Earning rules/challenges/progress | Public/customer scope TBD | TBD | Missing contract |
| LOY-05 | Referral info/attribution, rating submission | Customer | TBD | Missing contract |
| AUTH-01 | Customer sign-in/register/refresh/logout | Auth per contract | TBD | Missing contract |
| AUTH-02 | Profile/addresses/preferences/deletion | Customer | TBD | Missing contract |
| ORD-01 | Fulfillment options/zones/fees | Public/customer scope TBD | TBD | Missing contract |
| ORD-02 | Quote subtotal/promo/code/voucher/coins/tax/fees and validate | Customer/guest per contract | TBD | Missing contract |
| ORD-03 | Create/confirm order; reconcile ambiguous attempt | Customer/guest per contract | TBD | Missing contract |
| ORD-04 | List/detail/tracking, cancellation if supported | Customer | TBD | Missing contract |
| PAY-01 | Initiate/verify/reconcile payments/refunds | Customer/server per contract | TBD | Missing contract |
| EVT-01 | Sync event/webhook if available | Trusted server | TBD | Missing contract |
| EVT-02 | Notification token and inbox if available | Customer | TBD | Missing contract |

Operation needs may map to one or many real endpoints; no inferred CRUD completeness. ADM-01 re-evaluates all customers; raw UI runs as operator, admin permission details/body/response unknown. Raw admin operation labels documented in MEMBERSHIP_TIERS.md; none are customer requirements. Do not make it available through forwarding/proxy.

For each actual operation record source/version, access, method/path, base URL/environment, parameters/body/response schema, error mapping, pagination, quotas, idempotency, cache/invalidations, examples sanitized, evidence date, owner and tests. Use API_CONTRACT_TEMPLATE.md.
