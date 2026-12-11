# Deployment, Operations, and Cost Ownership

## Account ownership

Production services should be owned by an organization-controlled account or a formally designated long-term maintainer, not solely by a student's personal account that may expire or become inaccessible.

Record:
- Account/organization owner and recovery contacts.
- Billing owner and budget limit.
- Technical administrators and access roles.
- Domain and DNS ownership.
- Service inventory, region, environment, and renewal dates.
- Backup, export, and recovery approach.
- Handover plan for future student maintainers.

Use individual identities and least-privilege access where supported. Do not share root passwords or personal login credentials in chat.

## Environment separation

Use environments appropriate to risk:
- **Local:** developer machine and synthetic test data.
- **Preview:** pull-request review, isolated configuration where possible.
- **Staging:** production-like verification for higher-risk projects.
- **Production:** approved environment for real users and data.

Do not casually reuse production credentials or production data in local development.

## CI/CD

Automate repeatable quality checks such as formatting/linting, type checks, unit/integration tests, build, and selected browser tests. Protect deployment workflows with appropriate branch restrictions and approvals. Keep credentials in the platform's secret store, not in repository files.

## Production release

Before release:
- Confirm account and deployment owner.
- Verify environment variables without printing secret values.
- Review migration plan and backup/recovery state.
- Run appropriate tests and production build.
- Test successful and denied authorization paths.
- Check integrations, quotas, rate limits, and provider restrictions.
- Prepare rollback or mitigation steps.
- Communicate material changes to affected users.

Production deployment requires explicit human authorization.

## Monitoring and incidents

Establish a way to identify errors, important integration failures, uptime issues, and unusual usage. Use request IDs where useful. Log enough to diagnose but do not log secrets or unnecessary personal information. Assign an owner and escalation path. Document common failure recovery in `docs/RUNBOOK.md`.

For incidents: protect users and data first, contain the issue, revoke exposed credentials, preserve useful evidence, communicate with the responsible owner, restore service safely, and document follow-up actions.

## Cost ownership

Before activating a paid resource:
1. Identify a billing owner.
2. Review current provider prices, free-tier terms, credit expiry, and quotas.
3. Estimate likely usage and worst reasonable cost.
4. Configure budgets, quotas, or alerts where possible.
5. Document how to disable, export, or migrate away.

A free tier or promotional credit is not guaranteed to remain available. Do not create duplicate accounts to bypass credit restrictions. If the preferred cloud account is unavailable, use an approved fallback architecture rather than blocking development.

## Maintenance and handover

Keep dependencies and runtime versions maintained. Review access when officers or contributors leave. Remove unused environments and credentials. Check backups and restore procedures periodically for important data. Record ownership and outstanding issues before each academic-year transition.
