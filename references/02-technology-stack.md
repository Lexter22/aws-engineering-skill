# Technology Stack and Selection

The stack below is a default direction for club projects, not a requirement to use every technology in every application. Choose the smallest set that satisfies the product and operational constraints.

## Preferred defaults

| Area | Default | When to choose it |
|---|---|---|
| Language | TypeScript | Web application and service code where supported. Enable strict type checking. |
| Web framework | Next.js App Router | Public websites and full-stack web applications. |
| UI | React + Tailwind CSS | Responsive interfaces; add a component library only when it improves consistency or delivery. |
| Database | PostgreSQL | Relational data such as members, roles, registrations, projects, and events. |
| Backend platform | Supabase | When managed Postgres, Auth, Storage, and possibly Edge Functions are useful together. |
| Database alternative | Neon | When managed Postgres is wanted without Supabase's integrated backend features. Select auth and backend separately. |
| Hosting | Vercel | Practical default for Next.js, under organization-controlled ownership. |
| Source control | GitHub | Organization-owned repositories, pull requests, issues, and branch protection where available. |
| CI | GitHub Actions | Formatting, linting, type checks, tests, and build verification. |
| Browser tests | Playwright | Critical end-to-end user journeys and real browser verification. |
| Unit/integration tests | Vitest or Jest | Select one consistent runner per repository unless a reason justifies multiple. |
| Cloud functions | AWS Lambda + API Gateway | Only with approved organization-controlled AWS account, budget, IAM, and operational ownership. |
| Email | Transactional provider API or authenticated SMTP relay | Prefer API; SMTP relay is acceptable when provider terms, volume, authentication, and deliverability are suitable. |

## Choosing Supabase, Neon, or AWS

### Supabase

Choose Supabase when the application benefits from managed PostgreSQL and integrated authentication, storage, or Edge Functions. It is a practical default for membership, volunteer, and event applications.

Considerations:
- Enable and test Row Level Security for exposed tables.
- Keep privileged secret/service-role keys server-side.
- Use migrations in source control.
- Understand free-tier limits, quotas, backups, and account ownership.

### Neon

Choose Neon when the project needs managed PostgreSQL but does not need Supabase's integrated Auth, Storage, or Data API, or when there is a documented reason to separate those responsibilities.

Considerations:
- Choose a separate trusted authentication solution.
- Understand pooling and connection behavior for serverless functions.
- Keep migrations, backups, and access control under the team's ownership.

### AWS

Choose AWS services only when the organization has an approved account and can identify:
- Organization/account owner and recovery contacts.
- Billing owner, budget, quotas, and cost alerts.
- Technical administrator and least-privilege access model.
- Region, data handling, monitoring, and incident owner.
- Handover plan beyond the current student account holder.

Lambda and API Gateway can be appropriate for a small integration or event-driven task, but do not introduce them just to claim the project uses AWS. If AWS access is unavailable or unstable, proceed with the approved non-AWS design rather than blocking delivery.

Do not create duplicate personal AWS accounts to obtain additional promotional credits or bypass provider limits.

## Static site versus full-stack application

A static public website generally needs no database, authentication, or server backend. Use static generation and version-controlled content unless a real editorial workflow requires a CMS.

A membership or event application normally needs persistent data, authentication, authorization, and a clear audit trail. Use a managed backend only to the extent that the requirements need it.

## Budget-conscious selection

Before committing to a service:
1. Check the current pricing and free-tier terms from the provider's official documentation.
2. Identify what happens when promotional credits expire or quotas are exceeded.
3. Estimate realistic monthly usage.
4. Confirm the organization controls the account and recovery path.
5. Configure budgets, alerts, or hard limits where possible.
6. Record how to disable or migrate away from the service.

Do not describe a service as free based only on a time-limited promotion. Do not trade away security, privacy, backups, or maintainability for a small cost reduction.

## Dependency discipline

Prefer platform-native capabilities before adding packages. Check maintenance, license, security advisories, bundle impact, and compatibility. Do not introduce a dependency for a trivial helper function.
