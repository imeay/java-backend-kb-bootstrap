# <module> Module Pack

Use this template to create the module files:

- `<module>-knowledge-summary.md`
- `<module>-tags-glossary.md`
- `<module>-table-structure.md`
- `<module>-main-code.md`
- `<module>-flow-map.md`
- `<module>-diagrams.md`

## <module>-knowledge-summary.md

### Purpose

Summarize module responsibility, main chains, key rules, risks, and verification.

### Responsibility Boundary

| Responsibility | In scope | Out of scope | Evidence |
|---|---|---|---|
|  |  |  |  |

### Main Chains

| Chain | Entry point | Key rules | Tables | External dependencies | Evidence |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

## <module>-tags-glossary.md

| Term | Type | Meaning | Search aliases | Evidence |
|---|---|---|---|---|
|  | business/table/technical/scenario |  |  |  |

## <module>-table-structure.md

| Table | Responsibility | Relation keys | State/type/amount/idempotency fields | Entity/Mapper/DDL | Evidence |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

## <module>-main-code.md

| Stage | Code path | Class/method | Responsibility | Side effects | Evidence |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

## <module>-flow-map.md

| Business phase | Entry | Service path | Data/external impact | Failure path | Evidence |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

```mermaid
flowchart TD
  A["Entry"] --> B["Service"]
  B --> C["Repository/Mapper"]
```

## <module>-diagrams.md

```mermaid
sequenceDiagram
  participant Entry
  participant Service
  participant Data
  Entry->>Service: request
  Service->>Data: persist/query
```

## Needs Human Confirmation

- Needs human confirmation:  | Impact:  | Suggested verification: 
