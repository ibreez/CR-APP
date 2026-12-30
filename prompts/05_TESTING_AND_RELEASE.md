# Google AI Studio prompt — 05 Testing and release

---

Read AGENTS.md, PROJECT_CONTEXT.md, DECISIONS.md, IMPLEMENTATION_STATUS.md, docs/TESTING.md, docs/RELEASE.md, docs/api/API_REGISTRY.md. Review existing code and current diff. Prepare a test/release report for [target milestone/platform]. Check all relevant acceptance IDs, POS data freshness, outlet details, marketing/loyalty eligibility, customer ownership, banner layouts, cross-platform accessibility, payments/orders if implemented, secret leakage, mock mode and admin endpoint restrictions. Use staging/sanitized fixtures; do not create live orders or payments or run admin actions. Run actual repository tests and platform build tools available; report exact commands, pass/fail/skipped, evidence and blockers. Do not claim a native package or store approval based on web preview. Fix safe scoped defects, rerun relevant tests, update status, list decisions required and launch blockers. Release only after owner approval.
