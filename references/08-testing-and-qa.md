# Testing and Quality Assurance

Test effort should reflect product risk. Every project needs reliable automated checks. Projects with authentication, permissions, member information, payments, or external side effects need stronger coverage.

## Test levels

- **Unit tests:** validation, business rules, formatters, permission helpers, calculations, and isolated functions.
- **Integration tests:** database operations, API handlers, provider adapters, transactions, and service boundaries.
- **Authorization tests:** prove both allowed and denied access for important users, roles, and records.
- **End-to-end tests:** exercise critical user journeys in a real browser.
- **Manual exploratory tests:** examine accessibility, responsive layouts, real-world edge cases, and workflows not yet automated.

## Playwright

Use Playwright for end-to-end browser testing and repeatable verification of important user journeys. Prefer the Playwright Test runner for automated suites that should run in CI. Browser exploration or agent-driven interaction is useful evidence, but it is not a substitute for deterministic tests.

Prioritize journeys such as:
- Applying for membership and receiving the expected confirmation.
- An authorized officer reviewing an application.
- A member being blocked from viewing another member's private record.
- Registering for an event and checking in.
- A user without permission being denied an administrative action.

Use stable selectors such as accessible roles and labels. Avoid brittle tests based on styling classes or arbitrary sleeps. Seed deterministic test data and clean it up safely.

## Typical checks

Adapt commands to the package manager and repository scripts. A typical Next.js project might run:

```bash
npm run lint
npx tsc --noEmit
npm test
npm run build
```

Do not add placeholder scripts that always pass. Report exactly which commands ran and whether they passed.

## Test environments and data

Use synthetic test accounts and records. Do not run destructive tests against production data. Keep local, preview, staging, and production configuration separate. Use isolated test databases or schemas where possible.

## Accessibility and responsive checks

- Semantic HTML and logical heading order.
- Keyboard navigation and visible focus states.
- Labels and actionable form errors.
- Useful alternative text for informative images.
- Adequate contrast and readable typography.
- Layout checks at representative screen sizes.
- Reduced-motion behavior when animation is present.

Automated accessibility checks help find issues but do not prove an interface is fully accessible. Manually verify important interactions.

## Release quality gate

Before release, confirm acceptance criteria, lint/type/test/build results, critical browser journeys, authorization boundaries, migration behavior, environment configuration, rollback/recovery path, and known limitations. Never claim tests passed unless they were run and the output was observed.
