# AI engineering instructions

Apply these instructions to all work in this repository unless an owner explicitly approves a change. In any coding tool, ask it to read this file rather than assuming automatic discovery.

## At the start of every task
1. Read PROJECT_CONTEXT.md, DECISIONS.md, IMPLEMENTATION_STATUS.md and affected module documents in docs/. Inspect current code/tests and git diff; do not overwrite uncommitted work.
2. State the bounded task, dependencies, evidence and acceptance criteria. Ask before major architecture, design, business-rule or data-contract changes.
3. Label requirements CONFIRMED, PROPOSED, OPEN or VERIFIED. A POS UI field is not an endpoint contract. Do not invent methods, paths, fields, response codes, auth schemes, event names, sample secrets or rules.
4. For API tasks, consult docs/api/API_REGISTRY.md and the actual approved contract. If absent, use explicit isolated fixtures or stop the live integration portion.

## While editing
- Use feature modules and shared design tokens, typed domain models, adapters and a central transport. Keep privileged operations server-side. No business rules scattered in screens.
- Maintain food-first UX; retail stays easy to discover but secondary. Keep configured data dynamic; no literal production outlets, tiers, values, promo labels or scheduled content.
- Preserve working code and approved layouts. Make small reviewable changes; no unrelated refactor, new dependency or migration without justification. Never silently replace live data with mocks.
- Validate input and authorization server-side; avoid secrets in client bundles, logs, fixtures, AI prompts or commits. No live order/payment/admin tests without permission.
- Implement loading, empty, error, stale/offline, disabled and success states. Respect accessibility, safe areas, keyboard and platform navigation.
- Use decimal/minor-unit monetary handling consistent with the verified contract; never trust client-calculated totals. Prevent duplicate writes by supported idempotency/reconciliation.
- Unknown/unsupported banner, type, tier or outlet data must render safely or be hidden with diagnostics, not crash.

## Definition of done
- Tests for happy path, boundaries, authorization, failures, races where relevant, and regression of existing behavior.
- Run the repository's actual lint/typecheck/test/build commands; do not claim commands that were not run.
- Add verified endpoint evidence or leave status open. Update IMPLEMENTATION_STATUS.md and relevant docs; add decision record if changed.
- Report files changed, tests/results, limits, assumptions, and next step. Mark mock-only work clearly. Never mark a module production-ready without live-contract/staging evidence and relevant release gates.
