# Google AI Studio prompt — 03 API integration

---

Read AGENTS.md, PROJECT_CONTEXT.md, DECISIONS.md, docs/api/API_REGISTRY.md, API_INTEGRATION_RULES.md, API_CONTRACT_TEMPLATE.md and relevant module docs. Task: integrate [registry ID / operation]. I will supply actual API documentation and sanitized examples. If any input missing, list missing fields and stop live integration; do not create imaginary endpoints or infer JSON from POS form text.

Validate access, exact method/path, auth, schema, currency/timezone, errors, pagination, limits, retry/idempotency and cache/invalidation. Use centralized transport, runtime validation, typed adapter and feature service; keep secrets server-side, public/customer scope segregation. Do not invoke admin VIP recalculation or proxy arbitrary POS requests. Preserve existing working integration; no silent mock fallback. Tests for wrong scope, invalid payload, failure/timeout, concurrency for writes and happy path. Use sandbox only unless authorized. Update API registry with actual evidence, run tests and update implementation status honestly. Report any pending contracts, security concerns or untested areas.
