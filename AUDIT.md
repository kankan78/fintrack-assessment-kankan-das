# Audit

| # | File | Location | Severity | Category | Description | Correct Fix |
|---|------|----------|----------|----------|-------------|-------------|
| 1 | `my-app/src/components/reconciliation/ReconciliationDashboard.tsx` | `useEffect` | Medium | Performance | `setInterval` not cleared; timer leak | `return () => clearInterval(interval)` |
| 2 | `my-app/src/components/reconciliation/ReconciliationDashboard.tsx` | polling fetch | Medium | API | no `res.ok` check; errors swallowed | check `res.ok`; surface error state/log |
| 3 | `my-app/src/app/api/v1/reconcile/route.ts` | `POST`/`GET` SQL | Critical | Security | SQL injection risk via string-interpolated `db.execute` (notes/id); quotes can break queries | use parameterized queries / query builder; never interpolate user input |
| 4 | `my-app/src/app/api/v1/reconcile/route.ts` | `GET` | Medium | Logic | `id` can be `null` → queries `WHERE id = 'null'` (wrong) | if `!id` return 400 with message; validate `id` format |
| 5 | `my-app/src/lib/services/reconciliation/reconciler.ts` | totals & `bankOnly` calculation | Medium | Logic | Period filtering is inconsistent: out-of-period `bankData` rows are skipped during matching but still included in totals and `bankOnly` arrays | Apply the same period filter for all `bankData` uses, so that only in-period rows are included in matching, totals, and `bankOnly` calculations |