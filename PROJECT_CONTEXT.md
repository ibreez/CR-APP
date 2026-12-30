# Project context — CR Residence App

Read this first. Stable product intent and constraints; module documents contain detailed rules. Updated from the earlier project context and the owner's subsequent POS form descriptions. CR Residence App is a working project name, not a final public app name.

## CONFIRMED product requirements
- Customer-facing Android and iOS application for initially **3 restaurants, 1 lighting store and 3 garment shops (7 outlets)**, scaling dynamically beyond these.
- Food is approximately **80%** of product and UX emphasis; retail approximately **20%**. This is a design priority, not a literal layout quota.
- Clean, distinctive, premium UI/UX with restrained yellow accents, not a bright yellow interface.
- Existing POS is the operational source of truth. New outlets and changes to opening hours, address and contact details appear automatically in the app. No hardcoded outlet list or required app releases for ordinary POS updates.
- Display POS-controlled promotions, vouchers, banners and retention rewards; use POS configuration for CR Residence Club and CR Coins.
- The app will be large with many API operations. Plan for typed, modular, maintainable integration; never fabricate a contract.
- Country context: Maldives; POS promotion times are Maldives time (IANA `Indian/Maldives`, UTC+05:00). Use MVR for confirmed local monetary examples; confirm actual currency fields, amount units and tax contracts.

## Confirmed POS modules
| Module | Detail |
|---|---|
| Outlets | Dynamic directory, hours, addresses and contact details |
| [Promotions](docs/marketing/PROMOTIONS.md) | Percentage, fixed value, free product; scoped eligibility, codes, budgets, priority, stacking |
| [Vouchers](docs/marketing/VOUCHERS.md) | Named batches, monetary worth, validity from issue, priority, immediate live state |
| [Banners](docs/marketing/BANNERS.md) | Five render types, responsive positioning, images, text, deep links, placement, client, order and schedule |
| [Campaigns](docs/marketing/CAMPAIGNS.md) | We Miss You, Tier Weekly; rewards, cooldown, budget |
| [CR Residence Club](docs/loyalty/CR_RESIDENCE_CLUB.md) | Configurable programme, rates, tier rules, ratings, referral rewards, earning rules and challenges |

## Non-negotiable integration rules
- POS remains authoritative for the business data and rules it owns. Backend authorizes and validates transactions/discounts/vouchers/coins; UI may show estimates clearly marked and must reconcile final results.
- Do not build a parallel promo, campaign or loyalty administration system in the customer app.
- Obtain actual endpoint documentation and sanitized samples; use [API registry](docs/api/API_REGISTRY.md). Only one exact path has been supplied, an administrative tier recalculation operation, which must never be callable by customers.
- Do not expose privileged credentials or sensitive data; separate public, customer and admin access.
- Isolate mocks and prevent them making production requests. Unknown capability means unavailable or pending integration, not guessed.
- Preserve approved screens, existing working features and data contracts on edits.

## PROPOSED scope and architecture
Food discovery, outlet menus, categories, search, modifiers, cart, delivery/pickup, checkout and tracking; retail catalog with size/color variants and lighting specifications as supported. Shared account, loyalty card (name, tier, balance), wallet, offers, notifications, history and saved addresses. Retail launch timing, checkout capabilities and navigation need approval. Prefer centralized typed POS integration and a modular backend-for-frontend when privileged access/aggregation are needed; mobile framework is undecided. See [architecture](docs/architecture/SYSTEM_ARCHITECTURE.md).

## Workflow
Review [AGENTS.md](AGENTS.md), relevant module files and current status before work. Use the scoped [prompts](prompts/01_INITIAL_SETUP.md). First approve platform/API/security approach and design direction; then prototype isolated fixtures, integrate verified endpoints incrementally, test in staging, release by platform. Never silently replace functioning integrations. Keep decisions, tests and implementation status current.

## OPEN
See [DECISIONS.md](DECISIONS.md) for mobile stack, branding, retail rollout, mobile channel mapping, POS contracts, authentication, ordering/payment, loyalty details, notifications and release decisions. A web preview is not a signed Android/iOS release.
