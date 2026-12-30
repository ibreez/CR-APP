# Promotions — confirmed POS form and app mapping

## Configuration (CONFIRMED from POS form)
| Field / option | Rule / customer behavior |
|---|---|
| Name | Customer-readable offer name (e.g. Welcome 10%); bill label “Promo discount” |
| Starts / Ends | Scheduled validity; exact boundary semantics via contract |
| Kind | Percentage off cart; fixed amount off cart; one product free |
| Percentage | 10 means ten percent; fixed amount/free-item fields need actual payload |
| Most it will take off | Optional maximum discount ceiling |
| Cart is at least | Optional minimum subtotal, before any discount |
| Items in cart, at least | Optional quantity; count chosen items only when item-only discount selected |
| Only with selected products/categories | Optional; empty = anything; category includes descendants |
| Take it off these items only | Applies discount to eligible items instead of whole order |
| Mon–Sun | Empty selection = every day |
| Daily from / until | Optional Maldives time; until earlier than from crosses midnight and belongs to start day |
| Sales channel | Till, Website, Table; empty = all; Table means QR/table staff orders |
| Order type | Dine-in, Pickup, Delivery; empty = all |
| Outlets | Every outlet including future ones, or selected outlets |
| Customers need a code | Never automatic; code typed at till or signed-in website pickup/delivery; not at table |
| Uses per customer | Empty = unlimited; limited offer doesn't apply to guest |
| Budget | Empty = no ceiling; cancelled order returns its share |
| Priority | Higher first |
| Can be combined with other offers | Off means exclusive; higher priority wins, equal priority chooses greater savings |

Example POS description (illustrative of supplied form, not active offer): “5% off when the cart is MVR 100.00 or more. Monday, Tuesday, Wednesday, Friday and Saturday. Till, website and table orders. Dine-in, pickup and delivery only.”

## Integration & UI
Use a customer-safe offer DTO mapped from verified contract: name, benefit, terms, scope/eligibility presentation and schedule if authorized. Do not publish full admin configuration or secret codes. Fetch current relevant offers and show outlet/category/product badges only when actually applicable. The long category dropdown is a current POS catalog, not an app enum: use stable category IDs and descendant relations, handle duplicates/renames, no hardcoded category lists. Display eligible/locked conditions and proposed progress to qualifying subtotal/quantity using actual quote data when available. Enter code only where supported; no auto-applying code-required offers. Display promo discount line returned by server.

## OPEN
Mobile channel mapping (Website vs dedicated app), free item identity/quantity and selection (auto/add), exact sale/tax rounding and quote/commit arbitration, interaction with vouchers/coins, schedule endpoints inclusive/exclusive, customer visibility of offers requiring private codes, disabled/deleted state, stacking matrix, budget semantics under concurrent orders/cancellations. POS/server determines final discount and eligible scope; client estimates clearly labeled at most.

## Acceptance
Test percentage/fixed/free-item, ceiling, subtotal before discounts, quantity scoped vs full cart, descendant categories, empty restrictions, selected outlets vs newly opened all-outlet promotion, allowed/disallowed channels and fulfillment, code guest/table rejection, weekday overnight (e.g. Monday 22:00 to Tuesday 02:00 belongs to Monday), usage limits, budget restoration on cancellation, equal priority higher saving, exclusive vs combinable, stale quote and simultaneous redemption. Test on staging using verified rules; never approximate final promotions in UI.
