# Development Workflow

Every project follows the same lifecycle. Scale documentation and ceremony to project size, but do not skip problem definition, human review, verification, or handover.

## 1. Discovery

Document:
- Problem and current process.
- Intended users and roles.
- Desired outcome and measurable success criteria.
- Scope and explicit non-goals.
- Constraints: time, budget, skills, accounts, data, and integrations.
- Risks: security, privacy, availability, cost, and dependencies.
- Long-term owner and maintenance expectation.

Do not begin from a vague one-line request. Ask focused questions when a missing answer changes architecture, scope, security, or data handling. Otherwise record a sensible assumption and proceed.

## 2. PRD and acceptance criteria

Create `docs/PRD.md` using `templates/project-prd-template.md`. Include user stories, functional and non-functional requirements, measurable outcomes, risks, assumptions, MVP boundaries, and testable acceptance criteria. Avoid vague terms such as “scalable” or “user-friendly” without observable definitions.

## 3. Architecture proposal

Before major implementation, the Tech Lead prepares:
- System context or simple architecture diagram.
- Proposed stack and reasons for significant choices.
- Data model/ERD when persistence is involved.
- API and integration contracts.
- Authentication and authorization model.
- Deployment/environment plan.
- Cost and operational ownership.
- Risks, trade-offs, and unresolved questions.

Create `docs/ARCHITECTURE.md`. Use ADRs only for decisions that are costly to reverse or materially affect security, data, architecture, or operations.

## 4. Milestone planning

Break scope into small vertical slices. Each slice needs one accountable owner, outcome, acceptance criteria, dependencies, risks, and verification expectations. Deliver the thinnest end-to-end path first.

## 5. Implementation

- Inspect the repository and preserve useful existing conventions.
- Configure linting, formatting, type checking, and testing early.
- Work on focused branches and pull requests.
- Keep changes small and reviewable.
- Validate untrusted data on the server.
- Handle loading, empty, success, and error states.
- Add migrations to source control.
- Update docs when behavior or operations change.

## 6. Review

At least one other contributor or the Tech Lead reviews each normal pull request before merge. Review correctness, authorization, data exposure, validation, errors, tests, accessibility, dependency changes, cost, migrations, and documentation. Do not approve solely because an AI agent reports success.

## 7. Verification and release

Use local, preview, staging, and production environments as appropriate to risk. Before production, verify production ownership, secrets, migrations, critical authorization cases, test/build results, backup/recovery path, rollback/mitigation plan, and user communication. Production changes require an authorized human.

## 8. Handover and maintenance

Maintain:
- `README.md`: purpose, setup, scripts, environment, and deployment summary.
- `docs/ARCHITECTURE.md`: current system design and important flows.
- `docs/RUNBOOK.md`: deploy, common failures, recovery, and account ownership.
- `.env.example`: variable names and safe placeholders only.
- Handover notes: current state, known issues, next steps, and maintainers.

A project is not complete if only one student knows how to run or deploy it.

## Pull request workflow

Use short-lived branches such as `feature/membership-application`, `fix/duplicate-email`, `chore/update-dependencies`, or `docs/deployment-guide`. Avoid direct commits to protected production branches.

Use clear commit messages, for example:

```text
feat: add membership application form
fix: prevent duplicate verification emails
refactor: isolate email provider adapter
docs: document local setup
```

Use `templates/pull-request-template.md` as the starting point for pull request descriptions.
