# Code Entry Map

## Purpose

Map task types to real code entrypoints, layers, dependencies, and evidence.

## Scope

- Public API entrypoints:
- Message consumers:
- Scheduled jobs:
- Internal event handlers:
- Core modules:

## Entry Map

| Task type | Entry point | Business layer | Data layer | External dependencies | Evidence | Notes |
|---|---|---|---|---|---|---|
| API/DTO change |  |  |  |  |  |  |
| Business rule change |  |  |  |  |  |  |
| Database/SQL change |  |  |  |  |  |  |
| MQ/async change |  |  |  |  |  |  |
| Scheduled job change |  |  |  |  |  |  |
| Bugfix/regression |  |  |  |  |  |  |

## Layering Facts

| Layer | Package/path | Responsibility | Evidence |
|---|---|---|---|
| Controller/API |  |  |  |
| Service/facade |  |  |  |
| Repository/mapper |  |  |  |
| Consumer |  |  |  |
| Job/scheduler |  |  |  |
| Client/external adapter |  |  |  |

## Needs Human Confirmation

- Needs human confirmation:  | Impact:  | Suggested verification: 

## AI Usage Notes

- Start here when locating where to edit code for a task.
- Do not infer ownership from package names alone; prefer call paths and evidence.
