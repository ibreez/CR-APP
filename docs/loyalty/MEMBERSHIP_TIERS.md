# Membership tiers

Confirmed current POS values (subject to revision; no hardcoding):
| Tier | Reach at (MVR) | Earns | Perks |
|---|---:|---:|---|
| Silver | 4,500.00 | 1.5× | Priority dispatch |
| Gold | 50,000.00 | 2× | Priority dispatch |
| Platinum | 200,000.00 | 2.5× | Priority dispatch |

Tier qualification window in days defines lookback. Display assigned tier, earning multiplier, actual configured perks, qualifying spend and next milestone (if available), including current/highest tier and no membership. Avoid guessing tier assignment from lifetime spend; authoritative POS controls tier calculations and manual overrides. Support unknown tiers, changed thresholds/labels/perks, additional/removed tiers and programme inactive state without release. Card design fallback for unknown tier. Do not promise actual dispatch behavior beyond configured perk.

Confirmed admin operation: `POST /api/v1/engagement/vip/recalculate` re-evaluates every customer's tier. Raw API UI development only, runs as the logged-in operator with permissions. This action is forbidden to customer clients/BFF customer routes; no request/response schema supplied, do not invoke. POS raw loyalty UI lists 14 operations/actions: Recalculate tiers, Config, Save config, Tiers, Save tier, Earning rules, New rule, Edit rule, Start rule, Pause rule, Challenges, New challenge, Start challenge, Pause challenge. These are UI labels, not verified endpoint paths or methods. Manual customer tier assignment is also admin-only.

OPEN: default tier below threshold, ranking/sort, downgrades, manual override precedence, eligibility time boundary, order spend inclusion, refunds, currency, notification/announcement. Test config changes, added tier, qualification boundary, highest tier, no-tier, rolling window and private ownership; never call administrative endpoint in app testing.
