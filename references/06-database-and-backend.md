# Database and Backend Standards

## One primary data store

Choose one primary database per application. PostgreSQL is the preferred relational database. Use Supabase or Neon according to the trade-offs in `02-technology-stack.md`. Do not combine them as competing sources of truth without an explicit architecture decision.

## Database design

- Define primary keys, foreign keys, uniqueness, and `NOT NULL` constraints based on domain rules.
- Model relationships explicitly. Use JSON columns only when the data is genuinely document-like or flexible by nature.
- Add indexes based on actual query patterns, joins, and access policies; avoid indiscriminate indexing.
- Store timestamps consistently, generally in UTC, and format for the user's locale in the interface.
- Version schema changes with migrations committed to Git.
- Plan destructive schema changes carefully. Prefer additive migrations and staged backfills for active tables.
- Define retention and deletion requirements for personal information.
- Use transactions where multiple writes must succeed or fail together.

## Supabase

Use Supabase when integrated Postgres, Auth, Storage, or Edge Functions make the project simpler.

For tables exposed through the Data API:
- Enable Row Level Security (RLS).
- Grant only required database operations.
- Write explicit policies for the required `SELECT`, `INSERT`, `UPDATE`, and `DELETE` actions.
- Test both permitted and denied access for anonymous, authenticated, and relevant role scenarios.
- Never expose a secret/service-role key to browser code. Privileged keys bypass normal RLS protections and belong only in trusted server-side environments.
- Do not trust user-editable profile metadata as the sole source of authorization.

## Neon or standalone PostgreSQL

If using Neon without Supabase Auth, select a trusted authentication provider and define how authenticated identity maps to application records and roles. Understand connection pooling and the chosen runtime's connection model. Keep credentials server-side and use migrations.

## Authentication and authorization

Authentication answers who the user is; authorization defines what the user may do. Implement both.

Define least-privilege roles based on actual workflows. Example roles might include member, volunteer, officer, and administrator, but do not copy this list without checking requirements. A person should not receive unrestricted administration merely because they hold an organizational title.

Enforce access on the server and/or database, not just by hiding buttons. Protect role changes and account lifecycle actions. Plan email verification, password reset or secure passwordless flow, account suspension, access revocation, and recovery. Do not store passwords directly or send passwords by email.

## API design

Document methods, paths, schemas, response formats, error codes, auth requirements, limits, and timeouts. Validate all untrusted input at runtime. Return safe errors without stack traces or secret values. Use bounded retries for transient failures only. Make retryable side-effect operations idempotent.

## File storage

Set allowed file types and size limits, validate uploads, use private buckets by default for member data, and create narrowly scoped access policies. Do not rely on unguessable object names as authorization. Define file retention and deletion behavior.

## Database testing

Test constraints, migrations, important queries, and access policies. For RLS, verify both the intended allowed case and a denied case. A successful query by an administrator does not prove user-level access is secure.
