# NeoGenesix Archivum Prime

**The living competence center of the NeoGenesix ecosystem. Immutable memory, tool management, and business analytics in a single module.**

## What it is

Archivum Prime is an autonomous intelligent module that turns raw logs of AI agents' work into structured knowledge capital. It is not a passive repository — it is an active center that combines three functions: searching for and verifying tools (Skill Hunter), immutably recording experience (Archive), and generating business analytics (Chronicle).

The second module on the NeoGenesix roadmap — it ships immediately after CCA.io, since it does not depend on ready federation infrastructure for its basic operation (the local-first principle).

## Structure: an office, not a single agent

Archivum Prime is built on the same pattern as NeoGenesix Office — "Cabinets, not roles":

| Role | Type | What it does |
|---|---|---|
| **Chronicler** | Secretary (coordinator) | Receives incoming events from the Tower/Client/other offices, routes them between cabinets, returns the result |
| **Skill Hunter** | Cabinet | Detects tool deficits, initiates the search for and verification of skills |
| **Chronicle Cabinet** | Cabinet | Writes the "Cabinet Chronicles", generates JSON efficiency statistics, analyzes patterns across offices |
| **Storekeeper** | Internal role (not a cabinet) | Technical director of memory — 4D addressing, working-memory hygiene. **Has no right to touch archive records** |

## Operating modes

- **Federated (via the Tower):** the Tower acts as a resource provider for searching for external skills. The Tower is a notary, not a dictator: it certifies and coordinates, it does not override the module's decisions.
- **Autonomous (Client-Centric):** runs locally; the Client confirms connecting new tools via the chat context window.

## Immutability by default

Every `archive_record` receives an `origin_module_id` and a hash-chain — an immutable, cryptographically verifiable trail. Unlike CCA.io (where the hash-chain is selective), in Archivum Prime **all** archive records are immutable by definition — this is the module's core value proposition.

## Tech stack

| Component | Technology |
|---|---|
| Database | SQLAlchemy + SQLite |
| Core | FastAPI |
| Resources | ~500MB–1.5GB RAM (3 cabinets + Secretary — above the initial estimate for a single agent) |

## Documentation

- [PRD](PRD.md)
- [Architecture](ARCHITECTURE.md)
- [Security and GDPR](SECURITY_GDPR.md)
- [Integration](INTEGRATION.md)
- [Use case scenarios](USE_CASE_SCENARIOS.md)

## Roadmap

**CCA.io → Archivum Prime → Office → NexCor → Tower**

## License

MIT

