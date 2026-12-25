# CCA.io — Architecture


## 1. Place in the NeoGenesix ecosystem

CCA.io is Level 1 (Foundation) of the entire ecosystem. It is not a single centralized database, but a **memory architectural pattern** that is reproduced at several levels:

- **CCA.io (standalone module):** a full-fledged B2B middleware implementation for external integration.
- **Mini-CCA.io (inside NeoGenesix Office):** a local implementation of the same pattern (4 levels A-D, the same metadata format), scaled to the resources of a single Office Node.

Both are the same architecture, at a different deployment scale. This is consistent with the general NeoGenesix principle of "local-first + federation", approved for Archivum Prime: each module keeps its own memory layer without depending on a centralized service for basic operation.

## 2. Three levels of stability

| Level | What it contains | Stability |
|---|---|---|
| **Level 1 — Foundation** | The Memory Unit concept, the `[P\|A\|T\|S]` metadata standard, Truth Anchors (Kh/Kt/Kc) | Immutable |
| **Level 2 — Protocols** | The SQLite schema, the JSON API format, SQLite ↔ Vector DB synchronization via a shared `id` | Changes slowly |
| **Level 3 — Dynamic** | The specific vector DB (Chroma/LanceDB), the embeddings model, tuning of Lifeforce coefficients | Changes frequently |

## 3. Data schema

```sql
CREATE TABLE memory_units (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    origin_module_id TEXT NOT NULL,
    priority TEXT CHECK(priority IN ('P1', 'P2', 'P3', 'P4', 'P5')),
    age_category TEXT CHECK(age_category IN ('A1', 'A2', 'A3', 'A4')),
    type TEXT CHECK(type IN ('Kh', 'Kt', 'Kc', 'R', 'Q', 'A', 'E', 'N')),
    status TEXT CHECK(status IN ('raw', 'compressed', 'archived')),
    address_from TEXT,
    address_to TEXT,
    address_via TEXT,
    lifeforce REAL DEFAULT 0.5,
    confidence REAL DEFAULT 0.0,
    pinned BOOLEAN DEFAULT FALSE,
    content TEXT,
    context_zone TEXT,
    hash_chain TEXT,      -- NULL, except type IN ('Kh','Kt','Kc') AND priority = 'P1'
    prev_hash TEXT,        -- same constraint
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Why the hash-chain is not for all records:** CCA.io is working memory that is forgotten by design (Lifeforce decay). Hashing every P5 log would contradict the very purpose of the forgetting mechanism. The hash-chain is applied selectively — only where the specification already promises permanence (K types, P1): this is a technical guarantee of an already declared property, not a new requirement.

## 4. SQLite ↔ Vector DB relationship

Synchronization via a shared `id`:
1. **Ingestion:** a record is created in SQLite → `last_insert_rowid()` → with this ID, the text is sent to the vector DB for embedding.
2. **Retrieval:** vector search returns a list of IDs of the most relevant nodes → enrichment in SQLite (checking `lifeforce > 0.3`, `pinned`, related nodes via the graph).
3. **Maintenance:** a status change (for example, `archived`) is made only in SQLite; the vector DB does not need updating — filtering by status happens at the SQLite query stage.

## 5. Kh vs Kt conflict resolution algorithm

1. **Detection (Level B):** a new node logically contradicts an existing one → a conflict node is created, the old one is not automatically deleted.
2. **Parallel storage:** the old Kt record receives a conflict marker, the new Kh record receives `P1`, `confidence = 1.0`.
3. **Verification (Level D):** at the next reference to the topic — a mandatory dialogue with the human: "Earlier the system determined X, you indicated Y — which is current?"
4. **Finalization:** Kt is archived (`archived`, lifeforce -0.5), Kh becomes the truth anchor (lifeforce +0.2). The conflict is logged in the Kt error profile for future trust calibration.

## 6. Tech stack

| Component | Technology | Rationale |
|---|---|---|
| Metadata + graph | SQLite | Fast filtering by P/A/T/S tags, zero infrastructure |
| Vector search | ChromaDB / LanceDB | Local, without dependence on a cloud API |
| Embeddings | sentence-transformers (locally) | Privacy — no data goes to an external API for vector generation |
