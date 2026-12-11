# Architecture Guidelines

## Start with constraints

Before drawing a system diagram, establish users, workflows, data sensitivity, expected load, integrations, availability needs, budget, account ownership, team capability, and likely maintenance horizon.

## Architecture defaults by project type

### Static or content-focused website

Use Next.js with static generation where possible. Keep content in code or simple content files when developers are the only editors. Introduce a CMS only when non-developer publishing is a genuine requirement. Do not add a database or authentication by default.

### Authenticated member application

Use a Next.js application with one primary database/backend, clear authentication and authorization, server-side validation, and database-level controls where available. Start as a modular monolith unless separate deployment or ownership boundaries are necessary.

### Reusable backend capability

Begin with a route handler, function, or small server-side module if that is sufficient. Extract a standalone service when there are multiple real consumers, an independent security or deployment boundary, a different scaling profile, or a clear operational owner.

### AI-enabled application

Start with a narrow measurable use case. Prefer deterministic workflows or retrieval-augmented generation (RAG) before autonomous agents. Define an evaluation set, failure behavior, privacy boundary, and cost expectation before launch.

## Default web application flow

```text
Browser
  |
  v
Next.js application
  |-- Server Components / pages
  |-- Route Handlers or Server Actions for server-side operations
  |-- Auth/session verification
  |-- Server-side business logic
  |
  +--> Primary PostgreSQL platform
  +--> Approved external services (email, storage, AI, etc.)
```

Keep privileged access and provider secrets on the server. The browser must not be able to bypass authorization by calling a different route or manipulating UI state.

## Define boundaries

For each subsystem, identify:
- Responsibility and explicit non-responsibilities.
- Data it owns and source of truth.
- Inputs, outputs, and failure behavior.
- Authentication and authorization requirements.
- External dependencies and timeouts.
- Logging and observability requirements.
- Owner and deployment lifecycle.

Avoid two systems being authoritative for the same data without a clear synchronization model.

## API and integration contracts

Document methods, paths, request/response schemas, status codes, authentication, rate limits, timeouts, retry behavior, and idempotency. Validate all untrusted inputs server-side. Keep error responses stable and safe; do not leak stack traces or secrets.

## Asynchronous processing

Use a queue or event system only when a requirement justifies asynchronous execution, buffering, fan-out, or durable retries. Define idempotency, retry limits, dead-letter handling where applicable, monitoring, and operational ownership. Do not add queues solely because the system might grow someday.

## Architecture documentation

Keep `docs/ARCHITECTURE.md` current enough for a new contributor to understand the system. Record expensive-to-reverse decisions in an ADR using `templates/architecture-decision-record.md`.
