# CCA.io — Chronicles in the Core

**Autonomous memory infrastructure for AI agents. Level 1 (Foundation) of the NeoGenesix ecosystem.**

## What it is

CCA.io is an autonomous memory middleware layer that solves the "blank slate" (tabula rasa) problem in AI agents: every new session loses all previous context. CCA.io accumulates, structures, and verifies interaction experience, presenting it to the agent as a dynamic, trusted context layer — instead of the agent starting from zero every time.

CCA.io is the first and foundational module of the **NeoGenesix** ecosystem: all other modules (NeoGenesix Office, Archivum Prime, NexCor, Tower) either use CCA.io directly or reproduce the same memory architecture locally (Mini-CCA.io inside each Office Node).

## Architecture: 4 processing levels

| Level | Name | Function |
|---|---|---|
| **A** | Ingestion Filter | Filters out noise, assesses the weight of the incoming signal (explicit / implicit / contextual) |
| **B** | Memory Graph | Converts text into typed knowledge nodes (`fact`, `agreement`, `context`, `preference`), marks the source of the decision (Kh/Kt/Kc) |
| **C** | Retrieval Engine | Two-stage search (vector + graph), forms a context layer without overloading the prompt |
| **D** | Decay & Maintenance | The Lifeforce mechanism — dynamic management of relevance, compression, forgetting |

## Key principles

- **Truth Anchors (Kh/Kt/Kc):** every key decision is marked by its source — human (Kh), system (Kt), or collective (Kc). This makes it possible to profile the reliability of each source separately.
- **Lifeforce:** data has a "life force" that grows with use and confirmation and decays when ignored — the system cleans itself without manual intervention.
- **Selective immutability:** ordinary memory is deliberately forgotten (this is a feature, not a bug); critical decisions (type K, priority P1) receive an `origin_module_id` and a hash-chain — a permanent, immutable audit trail.
- **Local-first:** local embeddings (sentence-transformers), hybrid SQLite + vector DB storage — full privacy without a mandatory cloud.

## Tech stack

| Component | Technology |
|---|---|
| Metadata and graph | SQLite |
| Vector search | ChromaDB / LanceDB |
| Embeddings | Local models (sentence-transformers) |
| Interface | JSON API |

## Documentation

- [PRD](./PRD.md) — full product and functional requirements
- [Architecture](./ARCHITECTURE.md) — detailed technical specification
- [Security and GDPR](./SECURITY_GDPR.md) — legal compliance, encryption, right to erasure
- [Integration](./INTEGRATION.md) — how CCA.io integrates with the rest of the NeoGenesix ecosystem
- [Use case scenarios](./USE_CASE_SCENARIOS.md) — examples of the system at work on real cases

## Place in the NeoGenesix roadmap

**CCA.io → Archivum Prime → NeoGenesix Office → NexCor → Tower**

## License

MIT

