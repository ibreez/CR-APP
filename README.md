# CR Residence App — project documentation kit

Baseline: 30 December 2026. Documentation only; no application, API client or deployment has been implemented.

## Start here
1. Read [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) and [AGENTS.md](AGENTS.md).
2. Review [DECISIONS.md](DECISIONS.md) and [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md).
3. Extract this archive and copy its contents to the root of your GitHub repository (preserve directories). Do not overwrite existing code or instructions without reviewing the diff.
4. In Google AI Studio, open/import your project using the capabilities available in your account. Make the repository files available to the coding agent. If it cannot read the repository, upload the master files and the relevant Markdown documents, then ask it to read them explicitly. Do not assume a Markdown file is automatically persistent system context.
5. Start with [initial setup](prompts/01_INITIAL_SETUP.md). Approve architecture and design decisions before implementation. Use one scoped prompt per feature.
6. Keep GitHub as the versioned source of truth: commit docs with code, review diffs, tag releases, and preserve decision history.

## Documentation map
- [Architecture](docs/architecture/SYSTEM_ARCHITECTURE.md), [folder structure](docs/architecture/FOLDER_STRUCTURE.md), [sync](docs/architecture/DATA_SYNCHRONIZATION.md), [security](docs/architecture/SECURITY.md), [performance](docs/architecture/PERFORMANCE.md)
- [Design system](docs/design/DESIGN_SYSTEM.md), [UI/UX](docs/design/UI_UX_GUIDELINES.md), [navigation](docs/design/NAVIGATION.md), [screen registry](docs/design/SCREEN_REGISTRY.md)
- [Outlets](docs/outlets/OUTLET_MANAGEMENT.md), [hours](docs/outlets/OPENING_HOURS.md), [food](docs/outlets/FOOD_STOREFRONT.md), [retail](docs/outlets/RETAIL_STOREFRONT.md)
- [Marketing overview](docs/marketing/MARKETING_OVERVIEW.md), [promotions](docs/marketing/PROMOTIONS.md), [vouchers](docs/marketing/VOUCHERS.md), [banners](docs/marketing/BANNERS.md), [campaigns](docs/marketing/CAMPAIGNS.md), [deep links](docs/marketing/DEEP_LINKING.md)
- [Club](docs/loyalty/CR_RESIDENCE_CLUB.md), [coins](docs/loyalty/CR_COINS.md), [tiers](docs/loyalty/MEMBERSHIP_TIERS.md), [earning rules](docs/loyalty/EARNING_RULES.md), [challenges](docs/loyalty/CHALLENGES.md), [referrals](docs/loyalty/REFERRALS.md), [ratings](docs/loyalty/ORDER_RATINGS.md)
- [Commerce](docs/commerce/CATALOGUE.md), [cart](docs/commerce/CART.md), [checkout](docs/commerce/CHECKOUT.md), [payments](docs/commerce/PAYMENTS.md), [order tracking](docs/commerce/ORDER_TRACKING.md)
- [API registry](docs/api/API_REGISTRY.md), [integration rules](docs/api/API_INTEGRATION_RULES.md), [contract template](docs/api/API_CONTRACT_TEMPLATE.md)
- [Engagement](docs/engagement/NOTIFICATIONS.md), [feature register](docs/FEATURES.md), [acceptance tests](docs/TESTING.md), [release checklist](docs/RELEASE.md)
- [Prompts](prompts/01_INITIAL_SETUP.md): setup, UI development, API integration, feature development, testing/release.

## Status convention
**CONFIRMED**: explicitly supplied by the owner, including observed POS form behavior. Form evidence does not establish a mobile API contract.
**PROPOSED**: recommendation to review, not a commitment.
**OPEN**: missing information or decision; implementation must not assume an answer.
**VERIFIED**: actual contract/test evidence logged in the implementation tracker. None of the live integrations are verified yet.

No credentials, live customer details, fabricated OpenAPI specification or fabricated API paths are included.
