# Banners — dynamic POS-controlled renderer

## Confirmed types
| POS type | Renderer behavior |
|---|---|
| Photo hero | Full-bleed photograph, draggable/positioned text and contrast wash |
| Artwork only | Finished design, text baked into image; no duplicate text overlay |
| Split photo & panel | Solid copy panel next to uncropped dish image |
| Floating card | Full-bleed photograph and movable high-contrast card |
| Promo strip | Compact notice/offer bar, picture optional |

## Confirmed POS fields
- Wide / Phone preview; drag text, arrow-key nudge, grid snap; X and Y percentages (example X 0%, Y 100%). Text alignment Left, Center, Right.
- Contrast: Dark (light text), Light (dark text). Backdrop wash: Follow text, Even wash, No wash.
- Picture upload JPEG, PNG, WebP up to 5 MB; online picture alternative; wide 2:1 (1600×800) recommended, not mandatory.
- Badge, Title, Subtitle, optional Deep link, Button requires deep link.
- Placement: Landing screen, Top of the menu, Order tracking.
- Client: Every client, iOS app, Android app, Web storefront.
- Position: lower first in carousel. Starts / Ends.

## App requirements
One reusable dispatcher selecting a variant from verified type. Render actual configured text/asset and style with safe contrast, accessible content, stable layout and responsive phone viewport. Do not expose admin editing controls. Filter by placement, client and valid schedule; Web-only banners must not appear in native client unless explicitly mapped by POS. Order ascending; tie-break OPEN. If no banners, collapse region. Gracefully handle image load failure, optional missing fields, invalid config and unsupported type; artwork-only without valid art should not impersonate other type. Validate deep link/button; no inert CTA, no unapproved external URL. Preserve tracking's primary status area; banner never obscures it. Provide carousel manual navigation/accessible labels and reduced-motion behavior; auto-advance optional, do not steal focus. Cache/resize assets consistent with authorized sources and image aspect ratios.

## OPEN
Actual representation of Wide/Phone settings (separate coordinates or preview only), anchor/clamping math, safe text wrapping, wash strength and color, asset URLs/auth/CORS, schedule boundaries/timezone, platform identifiers, tie ordering, fallback for missing image, deep link grammar, and any outlet targeting. Obtain payloads/screenshots and compare iOS/Android render against POS preview. Never invent JSON keys or force 2:1 on compact strips.
Acceptance: each type with/without optional content; phone positions at all edges; long text/accessibility; every placement/client; sorting; starts/ends; bad image/URL; no link/button mismatch; unknown type; change in POS reflected without release.
