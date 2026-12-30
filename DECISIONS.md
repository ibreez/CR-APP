# Decision register

Record changes with date, owner, status, rationale, alternatives and impact. Confirmed decisions come from user-provided requirements; recommendations are not approved implementation decisions.

| ID | Status | Decision / question | Resolution needed |
|---|---|---|---|
| D01 | CONFIRMED | Android + iOS; 3 restaurants, 1 lighting store, 3 garment shops; dynamic growth | Preserve |
| D02 | CONFIRMED | 80/20 food/retail emphasis; clean premium, restrained yellow | Preserve |
| D03 | CONFIRMED | POS controls outlet details and marketing/loyalty configuration | Preserve |
| D04 | PROPOSED / OPEN | React + TypeScript with Capacitor for shared web preview/mobile, or React Native/Flutter | Verify existing repo, native needs, performance, build/release pipeline; approve one |
| D05 | PROPOSED / OPEN | Modular BFF, with typed adapters | Confirm POS public/customer auth and privileged access requirements; hosting/data residency |
| D06 | OPEN | Mobile app maps to Website, distinct Mobile App, or other POS channel | Confirm separately for promotions, order types, reporting; never bypass filters |
| D07 | OPEN | Identity/authentication, guest checkout, customer linking, deletion, session expiry | Customer API docs and policy |
| D08 | OPEN | Retail launch: active sales vs discovery/coming soon; food/retail checkout | Owner approval, supported fulfillment |
| D09 | OPEN | Single vs multi-outlet carts, mixed retail/food baskets, delivery zones/fees, scheduled orders | POS contract/owner |
| D10 | OPEN | Payment instruments, tax/fees, refunds, settlement | Verified provider/POS contracts |
| D11 | OPEN | Banner phone/wide semantics, image handling and deep-link grammar | POS payload sample and design parity tests |
| D12 | OPEN | Voucher issuance, partial spending, stacking, promo code handling, priority cross-module | POS rules / quote endpoint contract |
| D13 | OPEN | Earn/spend formulas, cap basis, rounding, reversals, tier tie-breaks, default member tier; tiers to be revised | POS contract and owner |
| D14 | OPEN | Earning rules/challenges conditions, types and payloads | Obtain full forms/API |
| D15 | OPEN | Campaign weekly timezone/day, notification triggers, voucher free-item identity | POS evidence |
| D16 | OPEN | Final app name, logo, typography, design tokens, accessibility target, dark mode | Owner review |
| D17 | OPEN | Webhooks/events vs polling, cache TTL, offline behavior, POS rate limits | Verified capabilities |
| D18 | OPEN | Push provider, consent, marketing inbox, tracking/analytics | Owner/privacy review |
| D19 | OPEN | Languages, localization, outlet images, coordinates, holiday hours, ordering availability | POS/owner |
| D20 | OPEN | App Store/Play accounts, signing, privacy policy, deletion, retention and support | Release owner |
| D21 | OPEN | Customer-friendly marketing visibility vs internal rules and code discoverability | Confirm public payload/visibility controls |
| D22 | OPEN | Data ownership for orders, inventory, catalogue, profiles, customer support | Document authoritative fields |

## Decision entry template
- ID / date / status:
- Question and context:
- Decision and owner:
- Evidence / alternatives:
- Modules affected / migration / rollback:
- Tests and follow-up:
