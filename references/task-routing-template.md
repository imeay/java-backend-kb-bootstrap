# Task Routing

## Purpose

Tell agents which knowledge-base files to read before each common backend task type.

## Scope

- API/DTO changes.
- Business rule changes.
- Database/SQL changes.
- MQ/async changes.
- Scheduled job changes.
- Debugging and regression fixes.

## Routing Table

| Task type | Read first | Then inspect | Required checks |
|---|---|---|---|
| API/DTO change | `knowledge/code-entry-map.md` | API entrypoint, DTO, validation, service method | contract compatibility, validation, tests |
| Business rule change | `knowledge/rule-decision-table.md` | selected chain docs, service/facade, state contract | failure path, evidence, regression tests |
| Database/SQL change | module table structure | Entity/Mapper/DDL/query path | migration safety, indexes, rollback |
| MQ/async change | dependency diagram | consumer/producer, retry, idempotency | duplicate handling, failure path, observability |
| Scheduled job change | code entry map | job entrypoint, batch scope, side effects | time window, retries, impact surface |
| Debugging/regression | health report | changelog, affected module docs, tests | reproduce, isolate, verify |

## Default Reading Order

```text
entry/index.md -> operations/health-report.md -> entry/task-routing.md -> relevant module main-code/flow-map -> relevant diagrams
```

## Needs Human Confirmation

- Needs human confirmation:  | Impact:  | Suggested verification: 

## AI Usage Notes

- Use this file to avoid reading the whole knowledge base for narrow changes.
- If a task touches state, DB, MQ, external systems, or async jobs, read the impact diagrams before editing.
