# Production Governance Checklist

1. Credential isolation enabled (no raw keys in workflow JSON).
2. RBAC scope applied (agent accounts execute-only where possible).
3. Audit logging enabled in Postgres.
4. Retry + idempotency strategy applied to external writes.
5. Execution limits configured (timeouts, loop caps, memory window).
