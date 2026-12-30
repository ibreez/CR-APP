# Navigation — proposal

Pending owner approval: five bottom destinations, Home, Explore, Club, Orders, Me; contextual cart accessible from browsing/checkout. Offers accessible from Home and Club or Explore; avoid redundant permanent tabs. Club gets prominent access due to retention focus.

| Destination | Content |
|---|---|
| Home | Food-first discovery, restaurant cards, landing banners, offers |
| Explore | All outlets, food/garments/lighting filters, search |
| Club | CR Coins, tiers, vouchers, earning opportunities, challenges |
| Orders | Tracking, order history, reordering where supported |
| Me | Account, preferences, addresses, support, optional inbox |

Routes must use stable POS IDs mapped by verified adapters; not fabricated deep-link syntax. Maintain tab history and back behavior across modal/checkout. Auth-required destinations prompt safe login then return to original intent when authorized. Guest privacy: no personal data before auth. Handle unknown or offline destinations gracefully. Hidden features cannot be reached via deep links; validate availability. See marketing/DEEP_LINKING.md.
