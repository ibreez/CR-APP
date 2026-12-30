# Dynamic outlet management

CONFIRMED: 3 restaurants, 1 lighting store, 3 garment shops initially; outlets are added in POS and app updates automatically. Every outlet shows opening hours, address and contact information; all three are updated via POS. Never hardcode these counts, names, IDs, schedules, addresses or phone numbers. Categorize using verified POS type/category mapping; unknown type gets safe generic info view until supported.

Requirements:
- Discover all customer-visible outlets, group into food and retail; food emphasized. Preserve stable identity when renamed.
- Use current outlet details throughout app, including info panel from menu/store and any contact link. Display valid contact, address, weekly hours; for missing fields show honest unavailable state, not fabricated content.
- Show new eligible outlets and updated detail on documented sync/refresh without release. Suppress deactivated/noncustomer-visible outlets if status contract provides it; do not infer deleted outlet from partial page.
- When an active cart outlet becomes unavailable, preserve user context and require server revalidation before checkout.
- Call/contact and directions actions are proposed; open dialer/maps only with validated data. POS coordinates/images, temporary closure, capabilities and holiday overrides not confirmed.
- A business may be open yet not accepting orders; distinguish operating hours from fulfillment status.
- App does not manage outlets; all edits in POS.
Acceptance: add outlet #8 in staging, rename, edit hours/address/contact, test offline and refresh, deactivate if supported, observe all relevant screens with no new build.
