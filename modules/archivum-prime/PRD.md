**Status:** Final consolidated document (replaces the README/PRD drafts and Reconciliation Addendum v1–v4)
**Module:** Second on the roadmap of the NeoGenesix ecosystem

---

## 1. Product overview

Archivum Prime is the competence and experience center of the NeoGenesix ecosystem. It combines tool (skill) management, immutable recording of experience, and business analytics generation. It turns technical AI work logs into structured knowledge capital.

## 2. Product goals

- **Autonomy:** full-fledged operation outside the federation, with no mandatory dependence on the Tower or a centralized CCA.io.
- **Verification:** every record has a Trust Passport to eliminate hallucinations.
- **Actionability:** automatic search for and connection of skills for agents.
- **Transparency:** technical logs → readable "Cabinet Chronicles" for business analysis.

## 3. Structure and functional requirements

### 3.1 Secretary — "Chronicler"
The module's coordinating role. Receives incoming events, routes them to the appropriate cabinet, returns the result to the Tower/Client. **This is not a separate cabinet, but an orchestration role** — analogous to the Secretary-Border Guard in NeoGenesix Office.

### 3.2 Skill Hunter Cabinet
- Detecting tool deficits in the working cabinets of other offices.
- System mode: a request to the Tower to search for/verify APIs/scripts.
- Autonomous mode: a request to the Client via the chat context window.

### 3.3 Chronicle Cabinet
- Writing the "Cabinet Chronicles" (weekly and monthly) — introduction, statistics (requests/hallucinations/sources), recommendations.
- Analyzing patterns across offices, generating optimized office templates where still needed.
- **Historical note:** this function was previously split between the separate "Librarian" and "Architect" roles. The Architect function (generating office templates from scratch) lost most of its relevance after NeoGenesix Office moved to a self-constituting questionnaire at creation time — the remaining useful parts were folded into the Chronicle Cabinet; there is no longer a separate role.

### 3.4 Storekeeper (internal role, not a cabinet)
Technical director of memory:
- **4D addressing:** the Chronicler's navigation through the Archive's "Cabinets" and "Shelves".
- **Data metabolism:** compression, aging, deletion — **exclusively for working (short-term) memory**.
- **Categorical prohibition:** deleting, modifying, or compressing an `archive_record`. Aging is implemented as an additional marker record (`type: staleness_marked`), not by changing the original.

## 4. Data structure

### 4.1 Archive record (`archive_record`)
```
- id (UUID)
- origin_module_id
- type (inter_office / tower_decision / skill_call)
- trust_passport (JSON — see NexCor Technical Specification §5.1, the reference schema)
- reaction (recipient's action)
- hash_chain / prev_hash (all records, no exceptions)
- created_at (immutable timestamp)
```

### 4.2 Cabinet chronicle (derived entity)
```
library_chronicle:
├── id
├── title
├── room_id
├── content          # written by the Chronicle Cabinet
├── recommendations
└── stats
```
Derived from `archive_record` — a readable projection, not the primary source of truth. Unlike `archive_record`, it can be regenerated.

## 5. Data storage: local-first + federation

Every module of the ecosystem (Archivum Prime included) has its **own local immutable layer**, rather than depending on a centralized CCA.io API. Autonomous mode = this office's local memory. System mode (via the Tower) = federated synchronization of pointers, not a single point of writing. `origin_module_id` determines the hash-chain owner; the Tower never recomputes someone else's chain, it only references it.

## 6. Retention

No baseline retention period for operational `archive_record`s (immutable by default, matching the very nature of an archive). **Exception — personal data (PII):** a retention period is mandatory, with no "indefinitely" (see SECURITY_GDPR.md, aligned with the GDPR Art. 5 storage limitation). The specific retention period for PII is set via the Constitution's intake questionnaire.

## 7. Success criteria

- The module finds and connects a skill at the request of an autonomous office.
- The Chronicle Cabinet generates a valid JSON report based on a week's activity.
- No `archive_record` can be changed after creation.
- The Storekeeper never touches archive records — only working memory.

## 8. Roadmap

**CCA.io → Archivum Prime → Office → NexCor → Tower**
