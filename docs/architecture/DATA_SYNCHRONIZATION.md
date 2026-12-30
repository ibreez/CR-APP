# Data synchronization and freshness

CONFIRMED: new outlets and updated details, POS promotions, banners, vouchers and loyalty configuration must appear without shipping a new app version.

PROPOSED: fetch on initial screen entry and foreground/resume; use cache with revalidation, manual refresh, and refresh after relevant actions. If verified POS events/webhooks exist, validate authenticity and process idempotently, invalidate affected cache keys and notify active clients where supported. If not, poll only relevant active views, bounded by confirmed quotas; jitter/backoff; avoid background polling storms. No event names, intervals or webhook formats assumed.

| Data | Proposed behavior |
|---|---|
| Outlet directory/hours | Revalidate on foreground; use server-supplied visibility/status |
| Catalog/images | Paginate, cache public data, refresh on opening/outlet change |
| Banners/promotions | Revalidate on resume and relevant schedule boundary; hide expired/unavailable offers |
| Wallet/loyalty | Private cache keyed by authenticated user; refresh after redemption, completed orders, ratings/referrals |
| Cart/checkout | Requote before final submit; block transaction if validation unavailable |
| Order tracking | Refresh until terminal status via documented mechanism |

Handle additions, edits, deactivation/removal, missing items, duplicates and out-of-order updates; do not treat a partial page as a deletion. Set freshness metadata; public stale reads may display with notice, never promise stale prices/availability or allow offline checkout. Clear private data and cancel queries on logout/account change. Server timestamps/timezone authoritative; local clock not financial authority. Use documented version/ETag/cursor only if supported. Define SLA and TTL per operation once API rates and business needs are known. Test two-client updates, expired schedule, offline/resume, and POS outages.
