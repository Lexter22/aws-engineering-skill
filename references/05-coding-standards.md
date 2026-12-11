# Coding Standards

These conventions are defaults for TypeScript and Next.js repositories. Existing codebases may use a different convention; preserve consistency unless there is a reason to migrate.

## TypeScript

- Enable `strict` mode for new projects.
- Avoid `any`; use `unknown` plus validation or narrowing when the type is not known.
- Avoid unsafe assertions and compiler suppressions. Explain any necessary exception.
- Define domain types near the feature that owns them; share types only when multiple consumers need the same contract.
- Use schema validation for untrusted external inputs. TypeScript types disappear at runtime and are not validation.

## Next.js and React

- Prefer the App Router for new Next.js projects unless the repository has a justified alternative.
- Prefer Server Components by default. Use Client Components only for interaction, browser APIs, or client state that requires them.
- Keep secrets and privileged integrations in server-only code.
- Keep business rules testable and avoid burying complex domain logic in presentation components.
- Use Server Actions or Route Handlers intentionally; apply authentication, authorization, and validation to every privileged operation.
- Avoid unnecessary global state and client-side data fetching when server rendering is sufficient.

## Structure

A small project may start with:

```text
project-name/
├── app/
├── components/
├── features/
├── lib/
├── types/
├── public/
├── tests/
├── docs/
├── .env.example
└── README.md
```

Do not create every folder if it has no meaningful content. Group feature-specific code together when that improves discoverability. For projects using Supabase CLI, keep migrations and database tests under the repository's agreed Supabase structure.

## Readability

- Choose names that communicate intent.
- Keep functions focused and avoid unnecessary nesting.
- Prefer readable code over clever shortcuts.
- Avoid speculative generic abstractions; wait for a second genuine use case unless an abstraction is required for safety or testability.
- Handle errors intentionally. Do not swallow errors or show raw internal exceptions to users.
- Remove dead code and unused dependencies.

## Dependencies

Before adding a dependency, consider whether the platform already provides the capability. Check maintenance activity, license, security advisories, package size, compatibility, and transitive dependencies. Pin versions through the package manager and commit the lockfile.

## Formatting and static checks

Use one formatter and linter configuration per repository. Run the configured lint, type-check, test, and build scripts before requesting review. Document commands in `README.md`.

## Environment configuration

Keep local secrets out of Git. Track `.env.example` with variable names and non-secret placeholders only. Do not place private keys or credentials in source, browser bundles, screenshots, issue descriptions, or test fixtures.
