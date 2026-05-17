# Diagrams Template

## module-flow-diagrams.md

Purpose: global process index for selected core modules.

```mermaid
flowchart LR
  API["API/Controller"] --> Service["Service/Facade"]
  Consumer["Consumer"] --> Service
  Job["Scheduled Job"] --> Service
```

## dependency-and-impact-diagrams.md

Purpose: project-level architecture impact diagram from entrypoints to dependencies. Do not expand single business-chain details here.

```mermaid
flowchart LR
  subgraph Entrypoints
    API["Controller/API"]
    Consumer["Message Consumer"]
    Job["Scheduled Job"]
  end

  subgraph Application
    Service["Service/Facade"]
    Domain["Domain Logic"]
  end

  subgraph Dependencies
    DB["DB / Tables"]
    MQ["MQ / Topics"]
    Cache["Cache"]
    External["External Systems"]
  end

  API --> Service
  Consumer --> Service
  Job --> Service
  Service --> Domain
  Domain --> DB
  Domain --> MQ
  Domain --> Cache
  Domain --> External
```

## Evidence Rules

- Use real project node names.
- Mark incomplete nodes with `Needs human confirmation`.
- Do not invent systems or boundaries.
