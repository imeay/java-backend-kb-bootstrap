# <project-name> Agent Protocol

> Purpose: repository-level `AGENTS.md` entry protocol for backend agent work. Keep only the minimum collaboration rules here; detailed facts belong in `knowledge-base/`.

## Knowledge Base Navigation

- Main entry: `knowledge-base/entry/index.md`
- Task routing: `knowledge-base/entry/task-routing.md`
- Health report: `knowledge-base/operations/health-report.md`
- Code entry map: `knowledge-base/knowledge/code-entry-map.md`
- Project facts: `knowledge-base/knowledge/project-facts.md`
- Module index: `knowledge-base/operations/module-index.md`
- Flow diagrams: `knowledge-base/diagrams/module-flow-diagrams.md`
- Dependency and impact diagrams: `knowledge-base/diagrams/dependency-and-impact-diagrams.md`

## Required Reading Before Coding

1. Read `knowledge-base/entry/index.md`.
2. Read `knowledge-base/entry/task-routing.md` for the task type.
3. Read the relevant module `main-code`, `flow-map`, and diagrams.
4. Read `knowledge-base/operations/health-report.md` and resolve blocking gaps before relying on incomplete facts.

## Project Commands

- Build: `Needs human confirmation: build command | Impact: agent may run the wrong verification | Suggested verification: README/build file`
- Test: `Needs human confirmation: test command | Impact: agent may skip required regression checks | Suggested verification: README/CI`
- Run locally: `Needs human confirmation: run command | Impact: agent may fail to reproduce behavior | Suggested verification: README/run config`

## Coding Rules

- Follow existing package boundaries and naming patterns.
- Prefer verified project conventions over generic best practices.
- Do not change database schemas, state transitions, MQ topics, scheduled jobs, or external API contracts without updating the knowledge base first.
- Keep generated knowledge-base paths relative to the repository root.

## Change-Risk Checklist

Before editing code, check whether the task touches:

- Public API/DTO.
- Business rules.
- Database tables, SQL, migrations, or mappers.
- State transitions.
- MQ, async jobs, scheduled tasks, or retries.
- External systems or callbacks.
- Cache or idempotency behavior.

## Knowledge Base Maintenance

- Update `knowledge-base/operations/changelog.md` after each bootstrap or major repair.
- If code facts and team rules conflict, record current behavior in `project-facts.md` and expected behavior in `team-conventions.md`.
- If state fields or transitions change, update `knowledge/state-transition-contract.md` before or with the implementation.
