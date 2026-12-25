# PRD: CCA.io — Chronicles in the Core

**Status:** Final consolidated document (replaces all previous drafts and addenda)
**Module:** Level 1 (Foundation) of the NeoGenesix ecosystem

---

## 1. Product overview and vision

CCA.io is an autonomous middleware solution that creates an architectural memory layer for AI agents. Not just storage — a dynamic gateway where data circulates between working, session, and deep memory, enabling the transition from a "blank slate" to institutional memory.

## 2. Problem and target audience

**Problem:** LLM agents lose context between sessions, hallucinate due to a lack of facts, and require repeated explanations. This creates two barriers: fragmentation of experience and the inability to delegate complex multi-step tasks.

**Audience:** developers of AI agents, business automation platforms, decision support systems (including DeFi/Enterprise use cases) where transparency and audit are critical.

## 3. Functional requirements

### 3.1 Level A — Ingestion Filter
Signal assessment: explicit ("remember this", confidence 1.0), implicit (patterns), contextual (a topic recurs across 3+ sessions → priority is raised automatically).

### 3.2 Level B — Memory Graph
Node types: `fact`, `agreement`, `context`, `preference`. Mandatory marking of Truth Anchors: **Kh** (human), **Kt** (system), **Kc** (collective/cabinet).

### 3.3 Level C — Retrieval Engine
Two-stage search: broad retrieval (vector + graph) → ranking (`Score = Relevance × Recency_Decay`) → top-N nodes into the prompt.

### 3.4 Level D — Decay & Maintenance
The Lifeforce mechanism (0.0–1.0): use +0.1, confirmation +0.2, being ignored -0.05, 30 days of silence -0.1, refutation -0.5. `pinned = true` — stable, does not decay.

**Conflict management:** if a new fact contradicts an existing one, a conflict node is created rather than a silent overwrite. The next iteration initiates a verification dialogue with the human; after confirmation, the outdated node is archived (Kt receives -0.5 lifeforce, the error profile is updated), and the new one receives High Confidence.

## 4. Data model and consolidation rules

**Metadata standard:** `[Priority (P1–P5) | Age (A1–A4) | Type (K/R/Q/A/E/N) | Status]`

**Lifeforce consolidation rules** *(formerly the "Storekeeper rules"; the name was removed from CCA.io so as not to conflict with the Storekeeper role inside Archivum Prime)*:
- Time rule: transition to compression at `A2`.
- Priority rule: `P1` is never compressed below a readable state.
- Type rule: `K` (decisions) and `A` (answers) always migrate to long-term memory.

**Addressing:** `[from/to/via]`, split into separate columns (`address_from`, `address_to`, `address_via`) for efficient filtering.

**Federated identification:** all records receive an `origin_module_id`. **Only** type K records with priority P1 additionally receive a `hash_chain` / `prev_hash` — an immutable chain within the owning module. The rest of memory (P2–P5, non-K types) deliberately remains mutable — this corresponds to the very essence of the Lifeforce mechanism (data is meant to be forgotten).

## 5. Relationship of Kh/Kt/Kc to the Trust Passport

Kh/Kt/Kc is the source of a specific memory node inside CCA.io. When data is exported beyond the module (to Archivum Prime for archiving, to NexCor for inter-office exchange), the source type becomes an input parameter for calculating `trust_passport.source_confidence` (full schema — NexCor Technical Specification, §5.1, official reference `nexum-protocol/trust_passport.schema.json`).

## 6. KPIs

| Category | Metric |
|---|---|
| Context quality | Context Hit Rate, Hallucination Reduction Rate, Kt Accuracy Score |
| Data management | Memory Noise Reduction, Lifeforce Health Distribution, Compression Ratio |
| Audit | Audit Traceability Score, Conflict Resolution Efficiency, Pinned Data Stability |
| Performance | Retrieval Latency, Ingestion Friction |

## 7. Technical requirements and security

Full specification — [SECURITY_GDPR.md](./SECURITY_GDPR.md). In brief: hybrid storage (SQLite + Vector DB), local embeddings, encryption at rest, isolated Context Zones, a two-layer approach to the right to erasure (crypto-shredding + a separate PII vault).

## 8. Roadmap

**CCA.io → Archivum Prime → NeoGenesix Office → NexCor → Tower** (the official NeoGenesix release order, DECISIONS.md).
