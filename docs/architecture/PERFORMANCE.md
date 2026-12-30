# Performance and scalability

Proposed baseline; measure on actual low/mid-range Android and iOS devices on slow/mobile networks. Prioritize fast restaurant discovery and ordering.

- Avoid requesting every endpoint at launch. Load shell then outlet discovery/banners and relevant catalog; defer retail details, loyalty ledger and history until needed. Aggregate only via approved BFF with bounded fan-out. Paginate lists, virtualize long menus/campaign histories, debounce search and cancel stale requests.
- Query deduplication by user/outlet/filter/locale, bounded concurrency; cache public safe data and invalidate precisely. No private data in shared caches. Retry safe transient reads with capped exponential backoff/jitter and respect documented rate limits/Retry-After. No blind mutation replay.
- Responsive image sizes, thumbnails, decode off main thread where framework supports it, stable aspect ratio, lazy load below fold, prefetch next banner conservatively; use fallback for invalid image and prevent memory blowups. Respect reduced motion.
- Avoid bulky screen bundles; lazy-load feature modules where supported. Test startup, scroll, memory, request volume, render time, time to usable menu, and checkout latency; baseline before setting numerical SLOs.
- Collect sanitized latency/error metrics, cache hits and failure rates per module. Never track full customer details or secrets.
- Suggested initial targets for owner review: usable cached home under 2 s, smooth scroll without persistent dropped frames, no duplicate same-key requests during a view, usable skeleton/error when network slow. Not acceptance metrics until benchmark and approval.
