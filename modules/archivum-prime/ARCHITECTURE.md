NeoGenesix Archivum Prime — Architecture


## 1. The module as an office, not as an agent

Archivum Prime is structurally identical to the NeoGenesix Office pattern: a Secretary (Chronicler) + cabinets, each with its own contract (Goal/Input/Output/Skills/Memory). This is a deliberate architectural decision — to avoid "one agent with three functions", which complicates prompt engineering and footprint estimation.

```
                     ┌──────────────┐
                     │  Chronicler  │  ← Secretary/coordinator
                     │   (routes)   │
                     └──────┬───────┘
                ┌───────────┼───────────┐
                ▼                       ▼
        ┌───────────────┐      ┌─────────────────┐
        │  Skill Hunter │      │ Chronicle       │
        │   (cabinet)   │      │ Cabinet         │
        └───────────────┘      └─────────────────┘

        The Storekeeper is an internal role, working ACROSS the whole module,
        is not a separate cabinet, and takes no part in routing.
```

## 2. Three levels of stability (inherited from the overall NeoGenesix architecture)

| Level | Content |
|---|---|
| Level 1 (Foundation) | The concept of Archivum Prime, the Secretary, cabinets, Trust Passport, immutable `archive_record` |
| Level 2 (Protocols) | REST/MCP connections, SQLite schema, `[from/to/via]` format |
| Level 3 (Dynamic) | Specific AI models in the cabinets, sets of available skills |

## 3. The Storekeeper's boundary — critical for archive integrity

| Layer | Storekeeper's rights |
|---|---|
| Working memory (short-term, cabinet cache) | Full: compression, aging, deletion |
| Archive memory (`archive_record`) | **Everything is prohibited.** Aging = a new additional marker record; the original is unchanged |

This delimitation is what distinguishes Archivum Prime from CCA.io: CCA.io deliberately forgets data (Lifeforce decay is applied broadly), Archivum Prime deliberately forgets nothing in the archive layer. The Storekeeper as a role exists in both, but with opposite mandates.

## 4. Local-first storage with federation

```
[Autonomous mode]
Archivum Prime ──> its own local SQLite + hash-chain
                   (does not depend on an external CCA.io API)

[System mode, via the Tower]
Archivum Prime ──push (index/pointers)──> Tower (federated index)
The Tower NEVER recomputes someone else's hash-chain, it only references it
```

Every `archive_record` contains an `origin_module_id` — the owner module computes its hash-chain locally and independently. This allows Archivum Prime to function fully even with the Tower completely switched off (a normal degradation mode, not an emergency — aligned with the principle of Tower Requirements Reconciliation §0).

## 5. Skill Hunter — workflow

```
1. An agent's cabinet signals a tool deficit
2. Skill Hunter receives the request via the Chronicler
3a. System mode: request to the Tower → the Tower searches for and verifies an external API/script
3b. Autonomous mode: request to the Client via the chat context window
4. The verified skill is registered in the tool library
5. Skill usage is logged as an archive_record (type: skill_call)
```

## 6. Chronicle Cabinet — workflow

```
1. Reads archive_records for a period (week/month) for a specific office
2. Groups by room_id, computes statistics (requests, hallucinations, sources)
3. Generates a library_chronicle (a derived entity, NOT an archive_record)
4. As needed — analyzes patterns across several offices for recommendations
```

## 7. Footprint (needs recalculation — open item)

The initial estimate of ~500MB–1GB was calculated for one agent with three functions. The real structure (Secretary + 2 cabinets + the Storekeeper's internal role) requires a separate recalculation — approximately **500MB–1.5GB**, depending on whether the cabinets use a shared LLM-call context or separate ones. The exact figure will be confirmed after the first implementation.
