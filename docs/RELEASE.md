# Production release checklist

Pending; no release code or credentials supplied.
- [ ] Approve framework, app name, identifiers, approved imagery/logo, navigation and launch scope.
- [ ] Confirm POS public/customer APIs, sandbox, environments, auth, rate limits, data ownership, mobile channel mapping and permissions; all used registry entries verified.
- [ ] Verify dynamic updates and financial/eligibility rules, fallback and concurrency tests; zero embedded privileged credentials/admin calls and no mock transport in release.
- [ ] Run lint/typecheck/unit/integration/E2E/build, secret/dependency scans and performance/accessibility tests on representative devices.
- [ ] Document incident/rollback/support process, monitoring, redacted logs, backend deploy/version compatibility and feature flags; validate rollback without corrupting orders.
- [ ] Approve privacy policy, consent/notifications, data deletion/retention, payment provider requirements, applicable store declarations.
- [ ] Android release: approved package ID, signing and secure keys, configured permissions/deep links/push, target SDK and store requirements verified at release time; internal test and signed app bundle.
- [ ] iOS release: approved bundle identifier, signing/provisioning, entitlements, permissions/deep links/push, store requirements verified at release time; device TestFlight and signed archive.
- [ ] Store screenshots/metadata, support contact, review account if required, owner sign-off.
- [ ] Rollout gradual as supported; monitor ordering/payment errors, crashes, latency and POS load. Reconcile orders and balances; pause feature/rollback if needed.
AI Studio preview is not proof of signed production apps. Use actual Android/iOS tooling and consult current official release requirements at implementation time.
