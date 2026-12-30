# Verified contract intake template

Copy per real operation only after POS documentation received. All placeholders are questions, not API fields.
- Registry ID, module, operation purpose:
- Documentation source/version/date, contact/owner:
- Environment/base URL:
- Method and exact path:
- Auth scheme and scope/roles, object ownership:
- Request parameters/body, required vs optional, types/units:
- Response schema, null/unknown enum behavior:
- Sanitized request/response example (never real tokens/PII):
- Error/status semantics; retryability:
- Pagination/filter/sort; stable IDs:
- Timezone, schedule boundary, currency/minor units, tax/rounding:
- Rate limit, timeout, concurrency:
- Cache key, TTL, invalidation/event or refresh:
- Mutation idempotency key support, transaction boundary, reconciliation:
- App model mapping, privacy and safe customer-facing fields:
- Contract tests, staging evidence, observed limitations:
- Status and approval:

Do not publish administrator secrets or routes to customer code. Unknown fields stay TBD. Do not manufacture OpenAPI YAML; add real source file only when authorized.
