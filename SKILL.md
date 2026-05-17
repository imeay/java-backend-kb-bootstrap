---
name: java-backend-kb-bootstrap
description: Initialize or repair a minimal knowledge base for Java or Kotlin backend projects so agents can understand project rules, business flows, code entrypoints, state transitions, data tables, dependencies, and change risks before coding.
---

# Java Backend Knowledge Base Bootstrap

## Goal

Create a usable `knowledge-base/` with the smallest reliable workflow. The knowledge base should help agents avoid wrong assumptions about project conventions, business behavior, code entrypoints, state contracts, data ownership, and change risks.

Evidence priority:

- Verified project code facts > project documentation > industry baseline > inference.
- Record verified facts first, then add the minimum baseline guidance needed for safe coding.
- When evidence is incomplete, use the required `Needs human confirmation` format.
- Do not present inferred behavior as confirmed fact.

## Inputs

- Project root path; default to the current project root.
- `code-index=gitnexus|rg|none`; default `gitnexus`, with automatic fallback to `rg`.
- `entry-policy=auto-create|validate-only|validate-and-normalize-headings`; default `auto-create`.
- `chain-selection=auto|manual`; default `auto`, but full initialization uses `manual`.
- `top-n=5`; only used as the selected-chain limit when `chain-selection=auto`.

Parameter normalization:

- If the request says "full initialization" and also sets `chain-selection=auto`, use `manual`.
- If `code-index=none`, do not run GitNexus or `rg` indexing; only check the entry protocol and structure gaps.
- If `entry-policy=validate-only`, never create or edit `AGENTS.md`; report gaps in `operations/health-report.md`.
- If `top-n` is missing, use `5`; if `top-n<1`, normalize it to `1`.
- Explicit user parameters override the default decision table.

## Recommended Usage

```text
Quick initialization:
Use java-backend-kb-bootstrap to initialize the current project.
Behavior: generate the L1 minimum knowledge base, select chains automatically, and create or repair AGENTS.md from this skill's references/agents-protocol-template.md when entry-policy=auto-create.

Full initialization:
Use java-backend-kb-bootstrap to fully initialize the current project code-index=gitnexus chain-selection=manual.
Behavior: generate L3 candidates, wait for manual core-chain selection, then create module packs, diagrams, state/table/dependency impact docs.

Entry protocol check only:
Use java-backend-kb-bootstrap to validate the current project entry protocol entry-policy=validate-only code-index=none.
Behavior: do not index code and do not create or modify AGENTS.md; only report protocol and structure gaps.

Cross-directory execution:
Use java-backend-kb-bootstrap to initialize <project-path>.
Behavior: treat the given path as the project root.
```

## Default Decision Table

| Scenario | Level | chain-selection | code-index | Write knowledge-base | AGENTS.md behavior |
|---|---|---|---|---|---|
| New project + quick initialization | L1 | auto | gitnexus, fallback rg | yes | create and link when `entry-policy=auto-create` |
| Existing project + quick initialization | L1 | auto | gitnexus, fallback rg | yes | validate, repair, and link when allowed |
| Any project + full initialization | L3 | manual | gitnexus, fallback rg | yes | maintain when existing or auto-created |
| Existing knowledge-base repair | reuse last level; raise one level for large gaps | auto unless user requests manual | gitnexus, fallback rg | incremental repair | validate and repair when allowed |
| Entry protocol check only | L1-check | no chain selection | none | only health report and changelog, or gap report | validate only |

Knowledge base artifacts must be written only under `knowledge-base/`.
`AGENTS.md` is an entry protocol file, not a knowledge-base artifact. Create or edit it only when it already exists or `entry-policy=auto-create`.

## AGENTS.md Protocol

- The template source is this skill's own `references/agents-protocol-template.md`; do not require the target repository to contain this template.
- If the target project has no `AGENTS.md` and `entry-policy=auto-create`, create root `AGENTS.md` from the skill template, replace `<project-name>`, and fill only confirmed facts.
- If `AGENTS.md` exists, validate it against the skill template and incrementally add missing sections, missing links, and obvious placeholders without overwriting human content.
- If `entry-policy=validate-and-normalize-headings`, heading names may be normalized to the template headings while preserving existing section content.
- If `entry-policy=validate-only`, do not write `AGENTS.md`; record missing sections, heading mismatches, and missing backlinks in `operations/health-report.md`.
- `AGENTS.md` must link to `knowledge-base/entry/index.md`, `knowledge-base/entry/task-routing.md`, and `knowledge-base/operations/health-report.md`.
- `knowledge-base/entry/index.md` must link back to root `AGENTS.md` when AGENTS exists or is created.

## Depth Matrix

| Level | Use case | Required artifacts | Optional or deferrable | Exit criteria |
|---|---|---|---|---|
| L1 | Quick bootstrap, new projects, basic agent context | `entry/index.md`, `entry/task-routing.md`, `knowledge/project-facts.md`, `knowledge/code-entry-map.md`, `operations/health-report.md`, `operations/changelog.md` | module packs, module diagrams, complete state contract | An agent can find project entrypoints, run commands, major modules, and risk gaps within 30 seconds |
| L2 | Support one medium-complexity task | all L1 files + at least one complete module pack + at least one `selected=true` chain + minimal `rule-decision-table.md` | global diagrams and full dependency impact may be marked `Needs human confirmation` | One core task has entrypoints, rules, tables, impact surface, and validation guidance |
| L3 | Long-term agent context for mature projects | all L2 files + selected core chain coverage + `state-transition-contract.md` + global Mermaid diagrams + table/state/async/dependency impact | omit state or async diagrams only when not applicable and explain why | Selected chains have evidence, diagrams, impact surface, failure paths, and rollback or compensation notes |

## Output Structure

L1:

```text
knowledge-base/
|-- entry/
|   |-- index.md
|   `-- task-routing.md
|-- knowledge/
|   |-- project-facts.md
|   `-- code-entry-map.md
`-- operations/
    |-- health-report.md
    `-- changelog.md
```

L3:

```text
knowledge-base/
|-- entry/
|   |-- index.md
|   |-- task-routing.md
|   `-- execution-guide.md
|-- knowledge/
|   |-- team-conventions.md
|   |-- tech-guide.md
|   |-- business-knowledge.md
|   |-- project-facts.md
|   |-- code-entry-map.md
|   |-- rule-decision-table.md
|   |-- state-transition-contract.md
|   |-- domain-model.md
|   `-- risk-runbook.md
|-- operations/
|   |-- module-index.md
|   |-- core-chain-candidates.md
|   |-- agent-task-checklist.md
|   |-- health-report.md
|   `-- changelog.md
|-- diagrams/
|   |-- module-flow-diagrams.md
|   `-- dependency-and-impact-diagrams.md
`-- modules/
    `-- <module>/
        |-- <module>-knowledge-summary.md
        |-- <module>-tags-glossary.md
        |-- <module>-table-structure.md
        |-- <module>-main-code.md
        |-- <module>-flow-map.md
        `-- <module>-diagrams.md
```

`diagrams/dependency-and-impact-diagrams.md` is the project-level entry-to-dependency architecture impact diagram. It should show Controller/API, Consumer, Job, Service, Repository/Mapper, DB, MQ, cache, external systems, and other key dependencies.

## Minimum Content Contract

Every body file must include:

- `Purpose`: what agent decision this file supports.
- `Scope`: modules, chains, tables, or rules covered.
- `Verified code facts`: facts confirmed from code or project docs.
- `Evidence`: `path + class/method + line`; if line numbers are unstable, write `path + symbol` and mark `line pending`.
- `Needs human confirmation`: use the required format.
- `AI usage notes`: how later agents should use this file before editing code.

Required uncertainty format:

```text
Needs human confirmation: <question> | Impact: <coding risk> | Suggested verification: <file/command/person>
```

Minimum table headers:

```text
code-entry-map.md: Task type | Entry point | Business layer | Data layer | External dependencies | Evidence | Notes
rule-decision-table.md: Rule | Condition | Allow/Deny | Failure action | Evidence | Needs confirmation
state-transition-contract.md: Entity | From state | Trigger | To state | Preconditions | Effects | Idempotency scope | On failure | Evidence
health-report.md: Project status | Index strategy | To create | To update | Valid | Acceptance status | Gaps | Next steps
module-index.md: Module | Responsibility boundary | Core entrypoints | Key tables | External dependencies | Doc links | Coverage status
```

## Workflow

Use six phases: `Detection -> Selection -> Analysis -> Delta -> Creation -> Verification`.

### 1. Detection

1. Classify the project state: new initialization, documentation repair, or incremental knowledge-base update.
2. Determine `L1/L2/L3`, `chain-selection`, `code-index`, and `entry-policy` from the decision table and explicit parameters.
3. Identify entry protocol status: `AGENTS.md` is optional but must use this skill's template when created or maintained.
4. Identify code index strategy: GitNexus by default; fallback to `rg` on any command, network, indexing, query, or context failure.
5. Identify core functional modules from public API entrypoints, message consumers, scheduled jobs, state entities, key tables, and routing entrypoints.
6. Treat DTO, client, api, common, config, and util packages as supporting boundaries by default unless code shows real business ownership.
7. Extract action and entity terms from code, routes, comments, table names, enums, and docs. Do not assume a business domain in advance.

### 2. Selection

Candidate sources are public entrypoints, message consumers, and scheduled jobs. Each candidate must record score, matched dimensions, suggested module, `parallel_group`, and `selected`.

Scoring dimensions:

- State transition.
- Key resource mutation.
- Cross-system call.
- External callback, async compensation, or retry.
- Route hit frequency.
- Change heat, only when a reliable source exists.

Auto selection:

- When `chain-selection=auto`, select the highest scoring candidates up to `top-n` while satisfying coverage.
- Selected chains should cover create/start, state progress/complete, and exception rollback/compensation when present.
- If multiple primary domains are detected, select at least one chain per domain.
- Prioritize callbacks, key resource mutations, terminal states, retries/compensation, cross-system consistency, and batch jobs.

Manual selection:

- After Detection, show a numbered list and wait for the user.
- `0` means "use recommended default".
- Support comma and space separated multi-select.
- If the reply is empty, invalid, or out of range, ask once again. If the second reply is invalid, use default selection and record `fallback_reason` in `operations/core-chain-candidates.md`.

Selection records must include candidate number, score, matched dimensions, `parallel_group`, `selected`, selection source (`auto`, `manual`, or `default-fallback`), and `fallback_reason` when applicable.

### 3. Analysis

GitNexus default flow:

```bash
npx -y gitnexus@latest analyze . --skip-agents-md --skip-git --name <repo-name>
npx -y gitnexus@latest query "<business keyword or entry class>" -r <repo-name>
npx -y gitnexus@latest context <ClassOrMethodName> -r <repo-name>
```

If GitNexus fails, immediately fallback to `rg`. Record index strategy, failure reason, fallback scope, and evidence completeness impact in `operations/health-report.md`.

Evidence collection must prioritize `selected=true` chains. Non-selected candidates belong only in `operations/core-chain-candidates.md`.

Must collect:

- State enums, constants, state fields, and update methods.
- Triggers: APIs, messages, scheduled jobs, internal events.
- Side effects: DB writes, external calls, cache changes, MQ, async tasks.
- Team convention samples from code facts. L1/L2 may mark gaps; L3 should prefer real evidence.
- At least one real pagination or query scenario when the project has query entrypoints; otherwise mark it not applicable in health report.

### 4. Delta

Write planned delta only in `operations/health-report.md`:

- To create.
- To update.
- Already valid.
- Not applicable.

### 5. Creation

Create directories and files for the selected depth, then fill content from selected chains. Re-runs are incremental by default and must not overwrite valid human content.

Module pack for L2/L3:

- `<module>-knowledge-summary.md`: responsibility, main chains, key rules, risk notes.
- `<module>-tags-glossary.md`: business terms, table terms, technical terms, scenario terms, search aliases.
- `<module>-table-structure.md`: table responsibilities, relation keys, state/type/amount/idempotency fields, Entity/Mapper/DDL locations.
- `<module>-main-code.md`: paths from entrypoint to business layer, data layer, external dependencies, and async entrypoints.
- `<module>-flow-map.md`: business phase table + Mermaid code path graph.
- `<module>-diagrams.md`: at least one main success `sequenceDiagram`; add state, async, dependency, or resource impact diagrams when applicable.

Diagram responsibilities:

- `diagrams/module-flow-diagrams.md`: global process index; L3 must cover every selected core module.
- `diagrams/dependency-and-impact-diagrams.md`: project-level architecture view from entrypoints to application services to data/message/external dependencies. Do not expand single-chain details here. Prefer `flowchart` or `graph TD/LR`.
- `<module>-flow-map.md`: module phases and code path.
- `<module>-diagrams.md`: module sequence, state, async, and failure paths.
- Diagram nodes must use real project entrypoints and dependency names. If evidence is incomplete, mark `Needs human confirmation`; do not invent system boundaries.

Path rules:

- Knowledge-base body files must use paths relative to the project root.
- Do not write local absolute paths in generated knowledge-base files.

### 6. Verification

Write the final acceptance result to `operations/health-report.md`.

Structure:

- L1: all L1 core files exist.
- L2: at least one complete module pack exists.
- L3: every selected chain's module has a module pack and diagrams.

Evidence:

- L1: key project facts and entrypoints have evidence or explicit confirmation gaps.
- L2: at least one `selected=true` chain has rules, entrypoint, table/external dependency, and validation guidance.
- L3: selected chains have evidence for key rules, state transitions, key tables, async/external impact surface.

Diagram:

- L1: module diagrams are not required.
- L2: covered modules have `<module>-flow-map.md` and `<module>-diagrams.md`.
- L3: `diagrams/module-flow-diagrams.md` covers all selected core modules; each `selected=true` chain can be found in a global or module diagram.

Executable:

- L1: at least one verification command or run entrypoint.
- L2: at least one failure path and one impact-surface check.
- L3: at least one executable or explainable rollback action, covering at least one of DB, cache, MQ, external dependency, or async job.

Entry protocol:

- If `AGENTS.md` was created or maintained, it must match the skill template section skeleton and contain knowledge-base navigation links.
- If `entry-policy=validate-only`, health report must record template conformance, missing sections, and missing backlinks.
- If `AGENTS.md` is non-conformant and gaps are not reported, do not mark `PASS-L1`, `PASS-L2`, or `PASS-L3`.

Status:

- `PASS-L1`: L1 structure and entry facts are usable.
- `PASS-L2`: at least one core module can support a medium-complexity task.
- `PASS-L3`: selected core chains are suitable as long-term agent coding context.
- `PARTIAL`: structure exists but evidence or confirmation gaps remain.
- `FAIL`: core structure or key evidence is missing; do not recommend it as agent context.

## Execution Checklist

1. Normalize parameters and decide level, index strategy, entry policy, and chain selection.
2. Check target project status and whether this skill's `references/agents-protocol-template.md` exists.
3. Run Detection.
4. Run Selection.
5. Run Analysis with GitNexus or `rg` fallback.
6. Record Delta in health report.
7. Generate or repair artifacts and AGENTS links.
8. Run Verification and write status.
9. Update `operations/changelog.md`.

## Failure Rules

- If this skill's `references/agents-protocol-template.md` is missing and `AGENTS.md` must be created or maintained, mark `PARTIAL`.
- Missing `references/agents-protocol-template.md` in the target project is not a blocker; the template must be read from this skill.
- If code indexing fails and `rg` fallback is unavailable, mark `FAIL`.
- In validate-only mode, if AGENTS protocol gaps are found but not recorded in health report, the result is invalid until repaired.
- If the target project is not a Java/Kotlin backend and no recognizable entrypoint exists, mark `PARTIAL` and recommend a generic knowledge-base workflow.

## Bundled References

Use these reference templates as needed:

- `references/agents-protocol-template.md`
- `references/project-facts-template.md`
- `references/code-entry-map-template.md`
- `references/task-routing-template.md`
- `references/health-report-template.md`
- `references/core-chain-candidates-template.md`
- `references/module-pack-template.md`
- `references/diagrams-template.md`
- `references/agent-task-checklist-template.md`
- `references/changelog-template.md`
