# Retention campaigns — confirmed POS configuration

| Field | Confirmed |
|---|---|
| Name | Campaign title |
| Kind | We Miss You — inactive customers for stated days; Tier Weekly — one VIP tier on weekly drop |
| Not ordered for (days) | Required for We Miss You; one voucher per each time customer stays away |
| Cooldown (days) | Minimum time before same customer can be targeted again |
| Voucher kind | Gift, Birthday, Promo |
| What they get | Money off or a free item |
| Worth (MVR) | Value |
| Budget cap (MVR) | Hard stop: when spent, issues nothing further |

Reward issuance and targeting run in POS/backend, not on mobile launch or local clock. Tier selection and weekly cadence must use authoritative membership. A Birthday voucher kind is not evidence of a separate birthday campaign.

Proposed customer UX: show only actually issued voucher/reward in wallet and optionally authorized notification/inbox with valid deep link. No disclosure of internal targeting, budget, cooldown or other customer info; do not display campaign as universally claimable. If push is unavailable, wallet remains functional. Idempotent processing of repeat notifications and no repeat issuance/credit on app refresh. Respect marketing consent.

OPEN: exact inactive-order definition, what resets inactivity episode, cooldown interaction, time zone/weekly day, tier snapshot, free-item identity, expiry of reward vouchers, budget allocation/concurrency, issuance event and notification contracts, cancellation treatment. Acceptance: repeated fetch never issues new reward; only correct account sees it; one voucher per inactivity episode; cooldown, correct tier, hard budget stop in concurrent runs, safe fallback if notifications denied.
