# Order ratings

CONFIRMED: coins for rating a completed order, awarded once regardless of stars; 0 pays nothing. Changes apply to ratings made after change. Rating submission/coin award must use verified POS/customer API, not client calculation. Never condition reward on positive rating.

PROPOSED: rating action in completed order detail/history; show actual reward and submission status, including no reward or already rated. Prevent double clicks, handle timeout/reconciliation and refresh balance after confirmed award. Editing/deleting rating must not issue extra coins unless explicitly supported.
OPEN: rating schema, stars/remarks, edit permissions, completed status mapping, moderation, reward timestamp source, cancellations, authorization.
Acceptance: incomplete order not eligible; each star rating earns same eligible reward; first rating credited once even when retried across devices; zero config; updated rate; wrong customer's order rejected.
