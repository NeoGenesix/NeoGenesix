NeoGenesix Office — Architecture


## 1. Repository structure

```
neogenesix-office/
├── README.md
├── PRD.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── architecture/
│   │   ├── 01_federation_protocol.md      # [DRAFT]
│   │   ├── 02_trust_passport_schema.md    # [IMPLEMENTED]
│   │   ├── 03_qc_layer.md                 # [DRAFT]
│   │   ├── 04_memory_architecture.md      # [IMPLEMENTED]
│   │   ├── 05_hitl_hierarchy.md           # [IMPLEMENTED]
│   │   └── 06_mini_chronicler.md          # [PLANNED] — NOT "06_chronicler.md"
│   └── api/
│       └── openapi.yaml
│
├── neogenesix_office/
│   ├── __init__.py
│   ├── config/
│   │   ├── settings.py
│   │   └── logging.yaml
│   │
│   ├── constitution/                  # Level 1
│   │   ├── models.py
│   │   ├── generator.py
│   │   └── templates/
│   │       └── default_constitution.json
│   │
│   ├── secretary/                     # Level 2 (orchestrator)
│   │   ├── main.py
│   │   ├── router.py
│   │   ├── hitl/
│   │   │   ├── local_ui.py
│   │   │   └── adapters/
│   │   │       ├── base.py
│   │   │       └── telegram.py
│   │   └── federation/                # [DRAFT]
│   │       ├── client.py
│   │       ├── server.py
│   │       └── tower_client.py
│   │
│   ├── cabinets/                      # Level 3
│   │   ├── base.py
│   │   ├── contract.py
│   │   ├── qc.py
│   │   └── workers/
│   │       └── example_analyst.py
│   │
│   ├── memory/                        # Mini-CCA.io
│   │   ├── short_term.py
│   │   ├── long_term.py
│   │   ├── archive.py
│   │   └── trust_passport.py
│   │
│   ├── mini_chronicler/               # NOT "chronicler/" — publisher only
│   │   ├── __init__.py
│   │   ├── event_publisher.py
│   │   └── local_buffer.py
│   │
│   └── models/
│       ├── message.py
│       ├── trust_passport.py
│       └── federation.py
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
│
├── scripts/
│   ├── init_office.py
│   ├── verify_archive.py
│   └── export_reports.py
│
├── pyproject.toml
├── requirements.txt
└── docker-compose.yml
```

**Critical difference from the early drafts:** the `chronicler/` directory with `librarian.py`, `auditor.py`, and `archivist.py` has been **removed entirely**. Those functions belong exclusively to Archivum Prime. The Office contains only `mini_chronicler/` — a thin publisher without analytics.

## 2. Secretary-Border Guard — workflow

```
1. Incoming request (from a Client, another Office via the Tower, or an internal cabinet)
2. The Secretary checks the Constitution — whether this action is permitted
3. Routing to the appropriate cabinet
4. If file system access is needed — the owner's explicit confirmation (HITL)
5. The result is returned through the Secretary back to the source of the request
```

## 3. Federation client — honest implementation status

```python
"""
secretary/federation/client.py

STATUS: DRAFT (v0.1)
Implements the basic handshake with the Tower. Bilateral "diplomatic" contracts
between Offices (peer-to-peer) are described in docs/architecture/01_federation_protocol.md,
but are not yet implemented — the current version supports only
Office → Tower → Office routing without direct peer contracts.
"""
```

Status labels (`[IMPLEMENTED]/[DRAFT]/[PLANNED]`) are added at the top of every new module — this keeps the documentation and the code in sync and does not create inflated expectations.

## 4. Mini-CCA.io — the same pattern, a smaller scale

Mini-CCA.io is **not** a separate memory implementation — it is the same 4-level CCA.io pattern (Ingestion Filter → Memory Graph → Retrieval Engine → Decay & Maintenance), deployed locally for a single Office Node. The metadata format (`[P|A|T|S]`) and the Truth Anchors (Kh/Kt/Kc) are identical to the standalone CCA.io.

## 5. Mini-Chronicler — workflow

```
1. A cabinet generates an event (a completed action, an error, a decision)
2. mini_chronicler/event_publisher.py accepts the event into local_buffer
3. Periodically (or when the buffer size is reached) — a batch of events is published to the Archivum Prime API
4. No local storage beyond the buffer — the Office keeps no long-term analytics of its own
```

## 6. Tech stack

| Component | Lite | Full |
|---|---|---|
| Backend | FastAPI | FastAPI |
| Short-term memory | SQLite (WAL) | SQLite (WAL) |
| Long-term memory | SQLite + FTS5 | LanceDB |
| Archive | SQLite append-only | SQLite append-only + Merkle Tree |
| UI | HTMX + Alpine.js | HTMX + Alpine.js |
