# NeoGenesix Office

**An autonomous node of the NeoGenesix federated ecosystem.**

## What it is

NeoGenesix Office is not a chatbot. It is a structured environment where AI agents work under strict contracts, have their own memory and a data verification system. Each Office Node operates fully autonomously on a local device or connects to the global federation through the Tower.

It is the third module in the roadmap — it comes after CCA.io and Archivum Prime, building on the already finished memory and archiving infrastructure.

## Architecture (3 levels of stability)

1. **Level 1 (Foundation):** the immutable concepts of the Office, the Secretary, Cabinets, and the Trust Passport.
2. **Level 2 (Protocols):** REST/MCP connections, the SQLite structure, message formats.
3. **Level 3 (Dynamic):** interchangeable AI models (GPT, Claude, local ones) and skill sets.

## Key capabilities

- **Secretary-Border Guard:** the single point of entry; coordinates requests and manages access to the file system (after confirmation).
- **Cabinet-as-Contract:** agents are defined through Goal, Input, Output, and Skills — the executor is interchangeable.
- **Mini-CCA.io:** local 4D memory (the same architecture as the standalone CCA.io, at a reduced scale).
- **Trust Passport:** JSON metadata of every message (trust, freshness, priority, QC status) — the reference schema is `nexum-protocol/trust_passport.schema.json`.
- **QC Layer:** cross-model verification of critical conclusions. It reduces the risk of hallucinations; it **does not guarantee their complete absence** — the "hallucinations detected" metric exists precisely because they do happen.
- **Mini-Chronicler:** local real-time logging of cabinet events with publication to Archivum Prime — full analytics and reports are generated there, not in the Office.

## Federation

- **Autonomy:** each Office works independently, with its own Constitution.
- **Diplomacy `[DRAFT]`:** bilateral peer-to-peer contracts between offices are described in the specification but not yet implemented.
- **Tower:** a protocol notary and trust infrastructure — it certifies, coordinates, and escalates disputed questions to a human; it does not make substantive decisions instead of the offices.

## Tech stack

Two profiles depending on device resources:

| Component | Lite (~300-600MB) | Full (~1-2GB) |
|---|---|---|
| Backend | FastAPI | FastAPI |
| Short-term memory | SQLite (in-memory/WAL) | SQLite (in-memory/WAL) |
| Long-term memory | SQLite + FTS5 | LanceDB (vector search) |
| Archive | SQLite append-only | SQLite append-only + Merkle Tree |
| UI | HTMX + Alpine.js | HTMX + Alpine.js |
| QC Layer | — | Cross-model verification |

## Installation `[PLANNED]`

> This is a docs-first repository: the Office code has not been published yet. The commands below describe the planned installation once the code is released.

```bash
git clone https://github.com/NeoGenesix/NeoGenesix.git
cd NeoGenesix
pip install -e .
python scripts/init_office.py
# Fill in the Constitution questionnaire
python -m neogenesix_office.secretary.main
# Open http://localhost:8000
```

## Documentation

- [PRD](PRD.md)
- [Architecture](ARCHITECTURE.md)
- [Security and GDPR](SECURITY_GDPR.md)
- [Integration](INTEGRATION.md)
- [Use Case Scenarios](USE_CASE_SCENARIOS.md)

## Roadmap

**CCA.io → Archivum Prime → Office → NexCor → Tower**

## License

MIT
