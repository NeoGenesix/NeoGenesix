# CCA.io — Interaction with the NeoGenesix ecosystem

## 1. CCA.io vs Mini-CCA.io (Office)

One architectural pattern, two scales:

| | CCA.io (standalone) | Mini-CCA.io (in NeoGenesix Office) |
|---|---|---|
| Deployment | A separate middleware service | A local module inside an Office Node |
| Purpose | B2B integration with any LLM platform | The memory of a specific office |
| Data | May serve several external clients | Isolated within a single Office |

Office does NOT implement a separate memory system — it reproduces the same 4-level architecture (A-D) at a reduced scale.

## 2. CCA.io vs Archivum Prime — different nature of memory

This is the most important distinction in the ecosystem, and it is easy to confuse:

| | CCA.io | Archivum Prime |
|---|---|---|
| Nature | Working memory, **deliberately forgotten** (Lifeforce decay) | A permanent **immutable** archive |
| Retention | An explicit period for PII; operational data — as needed | No baseline period (indefinitely by default, unless the client specifies otherwise) |
| Hash-chain | Only K types with P1 | All `archive_record`s |
| Purpose | "Here and now" context for the agent | The audit trail of the entire system |

**Data flow between them:** when a K/P1 record in CCA.io reaches the `archived` state (Level D), it can be published to Archivum Prime as a full-fledged `archive_record` — CCA.io does not replace long-term archiving, it feeds it.

## 3. CCA.io → Trust Passport (NexCor)

The Kh/Kt/Kc marker of a CCA.io node is an input parameter for `trust_passport.source_confidence` when data is exported beyond the module. Kh by default gives the highest initial trust; Kt trust is calibrated dynamically based on the Kt Accuracy Score of this specific type of decision (error profiling, PRD §3.4).

The full Trust Passport schema is the reference `nexum-protocol/trust_passport.schema.json`; the source of truth is the NexCor Technical Specification §5.1.

## 4. CCA.io and the Tower

CCA.io does not communicate with the Tower directly for ordinary working memory (this would contradict the local-first principle). Interaction occurs only for K/P1 records when they participate in federated exchange between offices — and then the Tower performs the same notarial role as for the rest of the ecosystem: it certifies, it does not override (Tower Requirements Reconciliation, §0).

## 5. API contract (in brief)

CCA.io exposes a JSON API for:
- Writing a new `memory_unit` (Ingestion)
- Requesting the context layer (Retrieval, top-N relevant nodes)
- Updating status (Maintenance/Decay)
- Exporting data (right to portability, GDPR Art. 20 — see [SECURITY_GDPR.md](./SECURITY_GDPR.md))

The full OpenAPI specification is in the backlog, to be formalized together with `nexum-protocol`.
