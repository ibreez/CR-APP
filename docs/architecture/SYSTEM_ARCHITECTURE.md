# System architecture

## Confirmed boundaries
POS manages outlets, operational data and marketing/loyalty business rules. App consumes data and submits permitted customer actions. Administrative APIs are out of scope.

## Proposed target
```mermaid
flowchart TD
  M[Android and iOS client] --> B[Customer API / optional BFF]
  B --> A[Typed POS adapters]
  A --> P[Existing POS / supported services]
  P -. if documented events .-> B
  B -. approved notification delivery .-> M
```
A BFF is recommended when server secrets, cross-endpoint aggregation or normalization are required; do not insert a redundant backend if the POS already supplies secure customer-facing equivalents. Modular monolith first, split only for demonstrated scale. Client: app shell/navigation, feature UI/state, domain models, typed services, transport. Server: access policy, validation, adapters, aggregation, caching, error translation, observability. Do not duplicate POS discount/loyalty engines. If POS owns a transaction, require it to validate and commit; if another provider owns part, document reconciliation.

## Platform options (decision pending)
- React/TypeScript + Capacitor: reuse web prototype; prove native navigation/safe areas, push/deep links, offline, performance and signed builds on both platforms.
- React Native or Flutter: native-oriented cross-platform UI; web preview/prototype may not translate directly.
- Do not claim Google AI Studio creates native iOS binaries. Verify current tool capabilities when selecting workflow. Use platform SDK toolchains for actual release builds.
- Existing codebase/stack unknown; inspect before choosing. Proposed Node/TypeScript BFF, query cache (e.g. TanStack Query if compatible), optional server storage/Redis only for proven needs. Provider-specific choices require approval.

## Data ownership
| Data | Authority |
|---|---|
| Outlets/hours/address/contact | POS |
| Promotion/voucher/campaign/banner settings, Club rates/tiers | POS |
| Customer entitlement/balance/eligibility and reward issuance | POS, confirm customer contract |
| Catalog/price/stock/order/tax/payment status | Confirm precise owner per field; POS integration intended |
| Local navigation/preferences | Client where appropriate |
| Auth identity and fulfillment/payment provider | OPEN |

Use stable identifiers and type-specific capability flags only when actual contract provides them. App models may normalize data but cannot invent POS fields. Cache non-authoritative read views; revalidate money, stock, entitlements before writes.
