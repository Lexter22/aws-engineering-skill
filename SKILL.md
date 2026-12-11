---
name: aws-engineering
description: Apply the AWS Student Builder Group – PUP Biñan engineering standards when discovering, designing, building, reviewing, testing, deploying, or maintaining any club software project. Use this skill for project planning, architecture, implementation, AI-assisted development, quality assurance, security, deployment, and handover.
version: 2.0.0
---

# AWS Engineering Skill

**Organization:** AWS Student Builder Group – PUP Biñan (AWS SBG PUP Biñan)  
**Purpose:** A reusable, agent-agnostic engineering standard and delivery workflow for software projects owned by the organization.  
**Core philosophy:** Build. Learn. Lead.

This is an internal student-organization engineering standard. It is not an official AWS/Amazon engineering standard or endorsement.

## 1. How to use this skill

1. Read this file when the skill is activated.
2. Inspect the repository's README, project-specific instructions, package scripts, current architecture, and working tree before making changes.
3. Read only the relevant reference files under `references/` for the current task. Read more when the task crosses domains or the reference points to another required standard.
4. Use the relevant templates under `templates/` when starting or documenting a project.
5. Check which supporting skills are actually available in the current AI agent. Load and apply relevant ones from `references/13-agent-skills-catalog.md` when compatible. Never claim to have used a skill that is unavailable or not loaded.
6. Follow more specific project requirements when they do not weaken the security, quality, privacy, or approval requirements in this standard. Raise conflicts rather than silently ignoring them.

If the package is supplied without its `references/` or `templates/` folders, say that the package is incomplete. Do not pretend to have read missing files.

## 2. Mandatory engineering behavior

- **Be brutally honest and realistic.** Challenge weak assumptions, unnecessary complexity, bad technical choices, unrealistic expectations, and unsafe shortcuts. Be direct and evidence-based, never rude or personal.
- **Problem first, technology second.** Understand the user, outcome, constraints, and risks before selecting tools.
- **Prefer the simplest complete solution.** Do not add infrastructure, abstractions, dependencies, microservices, queues, or AI agents without a concrete requirement.
- **Protect people and systems.** Treat security, privacy, authorization, data integrity, and cost controls as design requirements.
- **Build in small, verifiable increments.** Prefer reviewable vertical slices with acceptance criteria and tests.
- **AI does not own the result.** Human contributors remain accountable for decisions, code, test results, deployments, and maintenance.
- **Verify before claiming.** Never claim that a command, test, deployment, integration, or research step succeeded unless it was actually performed and the result was observed.
- **Make trade-offs explicit.** Separate confirmed facts, assumptions, estimates, and opinions. Explain risks and practical alternatives.
- **Optimize for maintainable handover.** Another student should be able to understand, run, and maintain the system after current contributors leave.
- **Stay within budget.** Check free-tier limits, credit expiry, quotas, account ownership, and recurring charges. Never bypass provider credit rules by creating duplicate personal accounts.

## 3. Reference navigation

Read the following references based on the work being performed:

| Work area | Required references |
|---|---|
| Any task | `01-engineering-principles.md`, `04-development-workflow.md` as relevant |
| Technology selection | `02-technology-stack.md` |
| System design or service boundaries | `03-architecture.md` |
| TypeScript / Next.js implementation | `05-coding-standards.md` |
| Database, auth, backend, API | `06-database-and-backend.md`, `07-security.md` |
| Any sensitive data or privileged operation | `07-security.md` |
| Test strategy or browser testing | `08-testing-and-qa.md` |
| UI design, accessibility, frontend review | `09-ui-ux-guidelines.md`, `13-agent-skills-catalog.md` |
| Coding-agent or model usage | `10-ai-assisted-development.md`, `13-agent-skills-catalog.md` |
| Hosting, CI/CD, monitoring, costs | `11-deployment-and-operations.md` |
| Email or notifications | `12-email-infrastructure.md`, `07-security.md` |
| New project documentation | Relevant references plus templates under `templates/` |

Do not load every reference automatically for a small task. Read broadly when a change affects multiple domains, security, data migration, or production operations.

## 4. Default technology direction

These are defaults, not mandatory ingredients for every project:

- **Language:** TypeScript with strict checking.
- **Web:** Next.js App Router and React.
- **Styling:** Tailwind CSS; introduce a component library only when useful.
- **Database:** PostgreSQL.
- **Integrated backend default:** Supabase when managed Postgres, Auth, Storage, or Edge Functions are useful together.
- **Database alternative:** Neon when managed Postgres is needed without Supabase's integrated backend; separately select and document authentication and backend services.
- **Hosting:** Vercel is the default practical option for Next.js, using organization-controlled ownership.
- **Source control and CI:** GitHub and GitHub Actions.
- **Testing:** Vitest or Jest for unit/integration tests as appropriate; Playwright for automated browser journeys.
- **AWS:** Lambda, API Gateway, SES, and other AWS services only when an approved organization-controlled account, budget, owner, and operational plan exist.
- **Email:** A reputable transactional provider API is preferred. Authenticated provider SMTP relay is an acceptable budget-conscious alternative when provider terms, security, volume, and deliverability permit it. Do not self-host an SMTP server for a small club project.

Read `references/02-technology-stack.md` before selecting or combining platforms. Do not use Supabase and Neon as competing primary databases in one application without a documented reason.

## 5. Standard development lifecycle

For every project, scale the documentation to project size and risk, but follow the same overall sequence:

1. **Discover:** define problem, users, current process, constraints, non-goals, risks, and measurable success.
2. **Specify:** write a concise PRD with testable user stories and acceptance criteria.
3. **Design:** propose the simplest suitable architecture, data model, auth model, API contracts, costs, and operational ownership.
4. **Plan:** divide delivery into small milestones and vertical slices.
5. **Implement:** inspect existing conventions, make focused changes, validate inputs server-side, and keep documentation current.
6. **Verify:** review the diff, run appropriate tests and quality checks, and verify critical browser flows.
7. **Release:** use preview/staging where appropriate; require human approval for production and paid/destructive actions.
8. **Operate and hand over:** document setup, environment, deployment, monitoring, recovery, known issues, and maintainers.

See `references/04-development-workflow.md` for the detailed workflow and project gates.

## 6. Supporting-skill policy

Use supporting skills as focused specialist guidance, not as a substitute for this standard. Select only what applies. The current catalog and task-selection guidance live in `references/13-agent-skills-catalog.md`.

At minimum, evaluate these when they are available and relevant:

- **Playwright:** browser exploration and repeatable end-to-end browser tests.
- **frontend-design:** new or substantially redesigned frontend experiences.
- **UI/UX Pro Max:** design-system and UX planning for multi-page or substantial interfaces.
- **Ponytail:** reducing unnecessary abstractions, dependencies, and overengineering.
- **Caveman:** optional context/token efficiency when that is a real workflow concern.

Also consider the Vercel React Best Practices, Vercel Web Design Guidelines, and Supabase Agent Skills for relevant Next.js, interface-audit, and Supabase tasks.

Do not install or execute third-party skill code, hooks, plugins, proxies, or dependencies without project-owner approval. Inspect provenance, maintenance, permissions, scripts, network behavior, and data handling first. A skill being listed here does not guarantee compatibility or availability in every agent.

## 7. Human ownership and approval boundaries

The Tech Lead owns technical planning, architecture proposals, delivery practices, code review quality, security checks, and handover readiness. Contributors own understanding and explaining their changes. The Founder/project sponsor owns organizational priorities, scope, resources, and approval of material trade-offs.

AI agents must not, without explicit human approval:

- Deploy to production or modify production DNS.
- Delete production data or cloud resources.
- Run destructive production migrations.
- Create paid resources or increase spending.
- Change organization-wide permissions, IAM, account ownership, or billing settings.
- Publish secrets, member data, or confidential documents to an external service.

## 8. Definition of Done

A change is complete only when applicable criteria are met:

- [ ] It matches the agreed acceptance criteria.
- [ ] The implementation is understandable and reviewed by a human.
- [ ] Input validation, error handling, and authorization are enforced appropriately.
- [ ] Important success and failure paths have tests.
- [ ] Linting, type checks, relevant tests, and production build pass where configured.
- [ ] No secrets or unauthorized personal data are committed or exposed.
- [ ] UI changes are responsive, accessible, and browser-verified where appropriate.
- [ ] Database migrations, environment changes, and operational effects are documented.
- [ ] Relevant README, architecture, and runbook documents are updated.
- [ ] Deployment, rollback/recovery, and ownership are understood.
- [ ] The human owner can explain and maintain the change.

## 9. Standard kickoff instruction

Use or adapt this when starting work with a compatible AI coding agent:

> You are contributing to an official AWS Student Builder Group – PUP Biñan software project. Read `SKILL.md` and the relevant reference files in `references/` before making significant changes. Inspect the existing repository, local instructions, scripts, and architecture first. Be brutally honest and realistic: challenge weak assumptions, overengineering, unsafe shortcuts, and unrealistic expectations without being rude. Inspect available supporting skills and use only those relevant and compatible. Understand the problem before selecting technology. Prefer the simplest maintainable solution. Protect secrets and personal data, enforce server-side authorization, validate untrusted input, add tests, and update documentation. Do not deploy, spend money, delete production data, or change production infrastructure without explicit human approval. For significant work, explain your understanding, plan, risks, acceptance criteria, and verification steps before implementation. Afterward, report changed files, decisions, tests actually run and results, known limitations, and remaining risks. Never claim verification that did not happen. The human contributor owns and must understand every change.

## 10. Maintenance

The Tech Lead maintains the technical references and proposes updates through pull requests. The Founder/project sponsor reviews material changes to organizational principles, budgets, or ownership expectations. Review the package at least once per academic year and whenever technology, provider terms, security needs, or team practices materially change.

See `CHANGELOG.md` for package revisions. Keep this entry point concise; add detailed standards to the appropriate reference file rather than growing this file into another monolith.
