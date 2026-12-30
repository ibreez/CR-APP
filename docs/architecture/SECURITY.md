# Security and privacy requirements

- Classify operations public, authenticated customer, or administrative. Enforce object-level ownership and scope at server for orders, vouchers, balances, addresses, ratings, referrals. Reject cross-account IDs even if a user edits the request.
- Never include privileged POS credentials or administrative operations in customer JS/native bundles, logs, screenshots, fixtures or AI prompts. Use server secret storage, environment isolation, rotation and least privilege; secure token storage (Keychain/Keystore via approved library), short-lived sessions and documented refresh/revocation. Authentication contract OPEN.
- TLS, input/schema validation, timeout/rate limits, abuse controls for login/referrals/voucher codes, redacted structured logs. Do not expose raw POS errors, debug consoles, campaign budgets or other sensitive internal policy to customers.
- Validate redirect/deep-link destinations and external image URLs; allow only approved schemes/hosts. If server fetches URLs, prevent SSRF/private network access and resource exhaustion; no untrusted HTML execution.
- POS/backend adjudicates transaction totals, tax, stock, promo/voucher/coin eligibility and budget atomically or via documented reservation/commit process; race and replay protection; idempotency only as supported; reconcile ambiguous payment/order writes.
- Avoid storing payment data; use approved provider integration, never log card details. Verify payment status server-side; callback/redirect alone is not proof.
- Minimize collection; user consent for marketing, notifications, attribution/analytics as required; allow preference changes. Document data inventory, retention, account deletion, data export/support and store privacy disclosures before launch. Applicable compliance must be reviewed, not assumed.
- Separate dev/staging/prod; sanitized fixtures, no customer data in Git, no production writes without authorization. Scan dependencies/secrets and review permissions in release builds.
- The supplied VIP recalculation endpoint is admin only; customer/BFF public routes must have no path to invoke it.
