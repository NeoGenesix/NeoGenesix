NeoGenesix Archivum Prime — Interaction with the NeoGenesix ecosystem


## 1. Archivum Prime vs CCA.io — a source, not a replacement

Archivum Prime does not duplicate CCA.io and does not depend on it as a service. When a K/P1 record in CCA.io reaches the `archived` state (Level D decay), it **may** be published into Archivum Prime as a full-fledged `archive_record` — CCA.io feeds Archivum Prime with long-term decisions, but each module has its own independent immutable layer (the local-first principle, not a centralized dependency).

## 2. Archivum Prime vs NeoGenesix Office — Mini-Chronicler

Office does **not** contain a full version of the Chronicler or the Chronicle Cabinet. Instead there is a thin **Mini-Chronicler**: a local publisher that passes a cabinet's raw events to Archivum Prime in real time, with no analytics of its own. All generation of the "Cabinet Chronicles" and statistics happens exclusively in Archivum Prime.

```
NeoGenesix Office                     Archivum Prime
┌─────────────────┐              ┌──────────────────┐
│ Mini-Chronicler │──publishes─> │ Chronicle Cabinet│
│ (only logs,     │   events     │ (analyzes, writes│
│  does not       │              │  Chronicles)     │
│  analyze)       │              └──────────────────┘
└─────────────────┘
```

## 3. Archivum Prime and the Tower

The Tower acts as a resource provider for Skill Hunter (searching for/verifying external tools in system mode) and as a federated indexer for `archive_record`s when they take part in inter-office exchange. The Tower is a notary: it certifies authenticity, coordinates, and escalates disputed questions to a human. It never overrides or deletes any module's archive records.

## 4. Trust Passport

Archivum Prime has no trust schema of its own — it uses the reference schema `nexum-protocol/trust_passport.schema.json` (source of truth: NexCor Technical Specification §5.1). Every `archive_record` contains a full Trust Passport recording the source, freshness, priority, and QC status at the moment of archiving.

## 5. Skill Hunter and external cabinets

Any cabinet of any office in the ecosystem (not only NeoGenesix Office) can send a skill search request via Archivum Prime's Chronicler. This makes Archivum Prime a shared tool library for the whole federation, not one office's private resource.

## 6. API contract (in brief)

- Writing a new `archive_record` (from any owner module)
- Requesting a `library_chronicle` by period/office
- Registering/searching for a skill via Skill Hunter
- Verifying a specific record's hash-chain (integrity check)
- Exporting PII-related data (right to portability, see SECURITY_GDPR.md)

The full OpenAPI specification is in the `nexum-protocol` backlog.
