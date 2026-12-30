# Screen registry — proposed UI inventory

Each screen needs data dependency, loading/empty/error/offline states, accessibility, auth guard and deep-link eligibility where relevant. Exact layout/navigation to approve.

| Screen | Data dependency | Special states |
|---|---|---|
| Home | Outlet list, landing banners, visible offers | No campaign; no available restaurants |
| Explore/outlet details | Type, hours, address, contact | Closed/unknown, invalid phone/address, disabled outlet |
| Menu/catalog/category/search | Outlet catalog, availability, prices | Empty category, unavailable item, pagination |
| Product details | Product and modifiers/variants/specs | Missing options, stock changes |
| Offer list/detail | Public promotion presentation | Upcoming/expired only if POS permits; code visibility |
| Cart | Selected items/quote | Changed price, unavailable product, min spend |
| Checkout | Auth, fulfillment, quote, payments | Quote expired, ambiguous write, pending payment |
| Orders/tracking | Customer order state, tracking banners | Pending/terminal/unknown status |
| Club card/dashboard | Programme, member tier, balance, progress | Inactive programme, guest, no tier, unknown tier |
| Voucher wallet/detail | Issued rewards | Available/redeemed/expired as supported |
| Coin history | Ledger | No transactions; pending/reversal if supported |
| Referrals / ratings | Rules, customer actions | No reward, already credited |
| Challenges | Active eligible challenge/progress | No challenges, unsupported types |
| Me / sign-in | Profile/identity | Anonymous, expired session, account deletion |
| Notifications | Permission/private inbox if available | Disabled/empty/unavailable |
| Retail store/product | Type-specific catalog | Coming soon or disabled purchasing |

Actual paths, endpoint contracts and UI approval remain open.
