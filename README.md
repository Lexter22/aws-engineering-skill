# AWS Engineering Skill

A modular, agent-agnostic engineering playbook for software projects built by **AWS Student Builder Group – PUP Biñan**.

> This is an internal student-organization engineering standard. It is not an official AWS/Amazon engineering standard or endorsement.

## Package contents

```text
aws-engineering-skill/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── references/
│   ├── 01-engineering-principles.md
│   ├── 02-technology-stack.md
│   ├── 03-architecture.md
│   ├── 04-development-workflow.md
│   ├── 05-coding-standards.md
│   ├── 06-database-and-backend.md
│   ├── 07-security.md
│   ├── 08-testing-and-qa.md
│   ├── 09-ui-ux-guidelines.md
│   ├── 10-ai-assisted-development.md
│   ├── 11-deployment-and-operations.md
│   ├── 12-email-infrastructure.md
│   └── 13-agent-skills-catalog.md
└── templates/
    ├── project-prd-template.md
    ├── architecture-decision-record.md
    ├── pull-request-template.md
    └── project-readme-template.md
```

## Quick start

1. Copy the complete `aws-engineering-skill/` directory into the project repository or make it available to the AI agent through the agent's documented project-instruction or skill mechanism.
2. Keep the directory structure intact so relative references in `SKILL.md` continue to resolve.
3. Ask the agent to read `SKILL.md`, inspect the project, and load only the references relevant to the task.
4. For a new project, start with `templates/project-prd-template.md` and `templates/architecture-decision-record.md` as needed.
5. Adapt installation only as required by the selected tool. Different AI coding agents discover and load skills differently; this package defines the engineering standard, not one universal installation command.

## Use with any compatible agent

The package does not require Claude, Codex, OpenCode, Cursor, or a specific model. Supply the package using the selected tool's supported skill, repository-instruction, or project-context mechanism. If the tool cannot follow file references automatically, explicitly instruct it to read the relevant files.

The canonical entry point is `SKILL.md`. Do not copy only that file if the task needs detailed references. A project may keep a copy of this package or maintain it as a versioned shared resource, but the team should know which version is authoritative.

## Guiding principles

- Be professionally candid, brutally honest, and realistic.
- Solve real user problems; do not choose technology for its own sake.
- Prefer the simplest complete, secure, maintainable solution.
- Use supporting skills only when relevant, available, reviewed, and compatible.
- Keep human developers accountable for code, tests, decisions, and releases.
- Design for handover to future student maintainers.

## Ownership

The Tech Lead maintains technical guidance and proposes improvements. The Founder/project sponsor owns organizational priorities, resource constraints, and material policy approvals. Updates should be proposed through pull requests and recorded in `CHANGELOG.md`.
# aws-engineering-skill
# aws-engineering-skill
# aws-engineering-skill
