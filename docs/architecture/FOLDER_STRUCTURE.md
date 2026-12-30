# Proposed code organization

Adapt names and tooling to the approved framework; this is not an existing code tree.

```text
apps/mobile/
  src/
    app/                 # shell, navigation, app providers
    features/
      outlets/ food/ retail/ catalogue/
      marketing/ banners/ promotions/ vouchers/
      loyalty/ campaigns/ referrals/ ratings/
      cart/ checkout/ orders/ account/ notifications/
    shared/
      ui/ design-tokens/ accessibility/
      api/               # transport, auth, errors, schema validation
      domain/ utils/ config/
    fixtures/            # isolated explicit mock-mode data
    tests/
apps/bff/                # only if approved
  src/
    access/ adapters/ modules/ cache/ observability/
packages/contracts/      # verified OpenAPI-derived types or reviewed schemas
docs/
prompts/
```

Within each feature keep screens/components, queries/services, domain types/adapters and tests together. UI imports feature services, never generic raw HTTP calls. Shared UI must not depend on business features. Prefer feature-owned query/cache keys; shared API/identity lifecycle clears private cache on sign-out. BFF only exposes authorized customer-safe payloads. No admin endpoint imported into mobile. Store approved API specifications in docs/api/ once supplied; do not create a spec with fake paths. Keep lockfiles and environment templates (no secrets), CI configuration and platform build files in Git.
