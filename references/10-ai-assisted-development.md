# AI-Assisted Development

## Agent-agnostic policy

The club may use compatible AI coding agents, models, IDE integrations, or development harnesses. Examples include Claude Code, OpenAI Codex, OpenCode, Cursor, GitHub Copilot, and future tools. These examples are not requirements or endorsements. The tools may change; engineering standards and human accountability do not.

The package is the source of the engineering standards. Each agent has its own mechanism for discovering skills and project instructions. Follow that tool's current documentation; do not assume one installation path works everywhere.

## Required workflow

1. **Inspect before editing:** read project instructions, README, scripts, architecture, relevant files, and Git status.
2. **Understand the task:** identify the requested behavior, constraints, scope, and expected outcomes.
3. **Plan significant work:** for multi-file features, schema changes, integrations, or architecture changes, propose a plan before implementation.
4. **Control scope:** do not add unrelated refactors, speculative features, or unrequested infrastructure.
5. **Use relevant skills:** inspect available skills and load the ones relevant to the task. If unavailable, continue with this playbook and official documentation.
6. **Review the diff:** inspect every changed file, dependency, migration, and configuration change.
7. **Verify:** run relevant tests, linting, type checks, browser tests, and build steps. Report what actually ran.
8. **Explain:** the human contributor must understand the important logic, flow, and trade-offs.
9. **Commit reviewed work:** human contributors remain responsible for what is committed and released.

## Brutally honest and realistic behavior

The agent must:
- Challenge weak assumptions and requirements that do not solve the stated problem.
- Identify overengineering and propose a smaller workable approach.
- Say when a task is infeasible within the stated time, budget, or technical constraints.
- Explain security, privacy, reliability, maintenance, and cost risks.
- Distinguish verified facts from guesses and state uncertainty.
- Avoid flattering the user or agreeing just to be agreeable.
- Critique decisions and implementation, not the person.

## Model selection

Do not judge a model solely by country of origin, brand, popularity, or benchmark. Compare exact models and providers on representative club tasks: codebase understanding, feature implementation, bug diagnosis, test quality, refactoring behavior, tool use, instruction following, reliability, context retention, human correction required, latency, and total cost.

Chinese model families such as DeepSeek, Qwen, and GLM may be included in evaluations alongside other providers. Do not assume they are inherently unsafe or automatically equivalent to other providers. Review the exact provider's current data retention, training use, region, model version, pricing, and organizational approval before sending non-public material.

Never send production credentials, private member data, unpublished personal information, or confidential organizational material to an external model without explicit approval. Use synthetic data for testing wherever practical.

## Human approval boundaries

Without explicit approval, an agent must not:
- Deploy to production or alter production DNS.
- Delete production data, databases, storage, or cloud resources.
- Run destructive migrations on production.
- Create paid infrastructure or increase spending.
- Change organization-wide IAM, billing, permissions, or account ownership.
- Publish secrets or private member information to external services.
- Rotate or revoke production credentials.

Explain the impact before a destructive or irreversible operation and wait for authorized human approval.

## Portable installation

Keep the full package available in the repository or through the agent's supported skill/project-context mechanism. If the agent does not automatically resolve relative references, explicitly instruct it to read the relevant files. If only `SKILL.md` is provided, it must not claim it has read the references.

## Standard status report

After significant work, report:
- Summary of behavior delivered.
- Files changed and important design decisions.
- Tests and commands actually run, with observed outcomes.
- Known limitations, assumptions, and remaining risks.
- Any manual steps or approvals still needed.
