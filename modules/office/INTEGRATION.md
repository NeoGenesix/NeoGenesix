NeoGenesix Office — Interaction with the NeoGenesix ecosystem


## 1. Office vs Mini-CCA.io vs CCA.io

The Office does not implement its own memory system — Mini-CCA.io is a local deployment of the same 4-level pattern as the standalone CCA.io. There is no divergence in logic, only in scale.

## 2. Office vs Archivum Prime — Mini-Chronicler

```
NeoGenesix Office                 Archivum Prime
┌──────────────────┐              ┌───────────────────┐
│ Mini-Chronicler  │──publishes──>│ Cabinet of        │
│ (only logs)      │   events     │ Chronicles        │
│                  │              │ (analyzes, writes │
│                  │              │  Chronicles,      │
│                  │              │  reports)         │
└──────────────────┘              └───────────────────┘
```

The Office never generates its own "Cabinet Chronicles" — that is an exclusive function of Archivum Prime. The Office is responsible only for the timely and complete publication of raw events.

## 3. Office and the Tower

The Secretary-Border Guard is the point of contact with the Tower for federation requests. The Tower performs a notarial role: it certifies the authenticity of inter-office messages, routes them, and escalates disputed questions to a human. It does **not** override a specific Office's Constitution — any wording along the lines of "the Tower configures the office's thresholds" is outdated and incorrect (Tower Requirements Reconciliation, §0).

## 4. Office and Skill Hunter (Archivum Prime)

When a cabinet lacks a tool, the request goes through the Secretary to Skill Hunter in Archivum Prime — the Office does not keep its own skill library; it uses the shared federative one.

## 5. Trust Passport

Every message from a cabinet contains a Trust Passport following the reference schema `nexum-protocol/trust_passport.schema.json` (NexCor Technical Specification §5.1). The Office does not create its own variation of the schema.

## 6. API contract (in brief)

- REST/MCP endpoints for the internal interaction of cabinets with the Secretary.
- Federation endpoints (`federation/client.py`, `server.py`) — status `[DRAFT]`, only Office↔Tower↔Office routing.
- Publication of events to Archivum Prime via `mini_chronicler/event_publisher.py`.

The full OpenAPI specification is `docs/api/openapi.yaml`; its currency status corresponds to the `[IMPLEMENTED]/[DRAFT]/[PLANNED]` labels in each section of `docs/architecture/`.
