# Architecture blueprint / 架构蓝图

Reference architecture only. The city map is a capability map, not a real deployment topology.

## System context

```mermaid
flowchart LR
 U[Users / Clients] -->|HTTPS| S[City service platform]
 S -->|Authorized API| E[External systems]
 O[Operations team] -->|Policy and operations| S
```

## Container view

```mermaid
flowchart TB
 U[Web / Mobile / API] -->|HTTPS| G[WAF / Gateway]
 G -->|Identity verification| I[Identity provider]
 G -->|HTTP / RPC| B[Business services]
 G -->|HTTP| A[AI gateway / RAG]
 B -->|SQL| DB[(Transactional database)]
 B -->|Cache lookup| R[(Cache)]
 B -->|Outbox / publish| MQ[Event broker]
 MQ -->|Consume| D[Data processing]
 D -->|Write| DW[(Warehouse / Object storage)]
 A -->|Retrieve| V[(Vector index)]
 A -->|Inference| M[Model services]
 B -. Telemetry .-> O[Metrics / Logs / Traces]
 A -. Telemetry .-> O
 D -. Telemetry .-> O
```

## Design constraints

- Prefer the simplest architecture that meets the requirements; a modular monolith can be sufficient.
- Define domain boundaries, communication contracts and failure behavior.
- Identity, secrets, least privilege and observability are cross-cutting.
- Define SLO, capacity, RTO/RPO and cost for each specific system before claiming results.
- Use real deployment and sequence diagrams in project repositories, not the metaphorical city diagram.

[ADR template](adr/0000-template.md) · [Technology radar](technology-radar.md) · [Growth criteria](growth.md)
