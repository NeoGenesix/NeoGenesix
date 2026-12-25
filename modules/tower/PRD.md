PRD: NeoGenesix Tower


**Status:** Final consolidated document — replaces "Tower Requirements v2.0" (30 requirements) and Tower Requirements Reconciliation.

---

## 1. Principle No. 1

The Tower is a service for the federation, not its owner. Every module is fully operational without the Tower. The Tower has no right to be a single point of failure, a single storage, or a mandatory intermediary.

## 2. Functional requirements (category A)

| # | Requirement |
|---|---|
| A-1 | Inter-office router: Office → Tower → Office with notarization |
| A-2 | Source verification: checking the availability and reliability of external sources, forming a Trust Passport |
| A-3 | Skill provider: accepts Skill Hunter requests, searches for and verifies APIs/scripts |
| A-4 | Federated memory index: accepts pushes of records/pointers for cross-office queries |
| A-5 | Escalation to a human: forming HITL requests through the NexCor HITL Engine (minimum L3/L4) |
| A-6 | Federation registry: the source of truth for the contact book (Tower = source of truth, NexCor = read cache) |
| A-7 | 24/7 background orchestration: triggers, schedules, automatic routing and archiving |
| A-8 | Admin panel together with the Messenger Admin |
| A-9 | **Policy proposal** (corrected from "distributor"): the Tower proposes a default only where the Constitution is silent; application is only through HITL confirmation |
| A-10 | **Binding escalation** (corrected from "conflict arbitrator"): in a conflict between offices, the Tower documents and escalates; it does not decide on the merits. 30 sec for an attempt at technical/deterministic resolution (timestamp, hash); otherwise, immediate escalation to a human |
| A-11 | Auth gateway: the Tower verifies the mTLS certificates and `office_id` of each office; it acts as a Certificate Authority or delegates to an external CA |

## 3. Architectural requirements (category B)

| # | Requirement |
|---|---|
| B-1 | The Tower = an office: Secretary + cabinet-contracts, the same pattern as NeoGenesix Office |
| B-2 | The Tower's own Constitution (immutable + variable parts) |
| B-3 | Local-first for the Tower as well: its own SQLite + hash-chain |
| B-4 | Stateless routing: the Tower does not store the contents of other people's messages (zero-knowledge relay — only metadata + hash) |
| B-5 | Protocol, not dependencies: through `nexum-protocol` schemas + `protocol_version` |
| B-6 | Graceful degradation: Tower failure → autonomous mode; return → catch-up sync (replay queued events) |
| B-7 | Resource budget: core ≤ 500MB RAM |
| B-8 | Event Sourcing for Tower decisions — see [ARCHITECTURE.md](ARCHITECTURE.md) for the full list of event types (with the corrected terminology) |
| B-9 | Snapshot policy: analogous to NexCor (500 events / 1 hour / 10 MB), possibly more often with a larger number of offices |
| B-10 | NexCor-compatible HITL: the Tower generates HITL requests through the NexCor HITL Engine and does not duplicate its own channel |

## 4. Trust and security (category C)

| # | Requirement |
|---|---|
| C-1 | Anchor hierarchy: Kt ≤ Kh always |
| C-2 | The Tower's red lines (immutable Constitution): do not modify other people's archives; do not connect a skill without Kh; do not forward between Context Zones without a command; no delete/execute in other people's offices (including skills' file_access); prohibition of emotion recognition / biometrics |
| C-3 | The minimum trust_threshold for inter-office transfers is ≥ the NexCor Office thresholds; below the threshold — escalation, not routing |
| C-4 | Audit of Tower decisions = an `archive_record` with a Trust Passport, `issuer.host_office: "tower"` |
| C-5 | Network security: WireGuard + TLS 1.3 (agreed with NexCor §6.3 — replaces the previous wording "VPS + Tailscale + SSL") |
| C-6 | Rate limiting and circulars: idempotency keys + vector clocks + timestamp validation |
| C-7 | Encryption compatibility: the Tower processes encrypted messages without having access to the DEK — notarization through a signature on the `content_hash` |
| C-8 | Certificate management: issuance/revocation of mTLS certificates for offices |
| C-9 | Crypto-shredding support: upon receiving a `PersonalDataErased` event, deletion of the corresponding DEKs from the Tower's own key cache, if present |

## 5. EU AI Act requirements (category D)

| # | Requirement |
|---|---|
| D-1 | Every autonomous Tower decision is explained (`decision_factors[]`, analogous to the NexCor Risk Score) |
| D-2 | Human oversight by default: the Tower starts in strict mode |
| D-3 | Documented source verification methodology (Art. 15) |
| D-4 | Marking `ai_generated: true` for generated texts (Art. 50(2)) |
| D-5 | Policy hierarchy documentation: Tower policy cannot override the Constitution's immutable sections (Art. 14 compliance) |
| D-6 | DPIA support: data for B2B clients — what is processed, where it is stored, who has access, retention periods |

## 6. Development order

1. **Prerequisite:** `nexum-protocol` v1.0 (7 schemas) — not part of the Tower, but the foundation for it.
2. **MVP (v1.5-minimum):** A-1 (router) + A-5 (escalation) + A-6 (registry) + A-9 (policy proposal) + A-11 (auth gateway).
3. **v1.5-full:** + A-2 (verification) + A-3 (skill provider) + A-8 (admin panel) + A-10 (binding escalation).
4. **v2.0:** + A-4 (federated index) + A-7 (full background orchestration).

**Why A-9 and A-11 are in the MVP and not later:** NexCor v2.3 (§14.3, §15.5) already expects these functions — without them, NexCor cannot fully operate in federation mode.

## 7. Acceptance criteria

- [ ] A message from Office A → Office B is delivered with a notarial record and a Trust Passport in v2.2 format
- [ ] Switching off the Tower in the middle of work does not break any module
- [ ] Switching on after a pause: catch-up sync without duplicates (idempotency keys)
- [ ] A skill request from Archivum Prime → search → Kh confirmation through HITL L3+ → the skill is in the library with a Trust Passport
- [ ] A message with trust below the threshold is NOT routed, but escalated
- [ ] No record in another office's archive is modified (hash-chain check)
- [ ] Core ≤ 500MB RAM under a load of 7 offices
- [ ] Every Tower decision has `decision_factors[]` in the audit
- [ ] Federation relay requires mTLS + `office_id` verification
- [ ] Tower policy push → HITL thresholds are updated without restarting NexCor Office
- [ ] The Tower has NO access to message DEKs (zero-knowledge relay check)
- [ ] Trust Passports with `issuer.host_office: "tower"` in NexCor v2.2 format
- [ ] Vector clocks / conflict resolution work for concurrent writes between offices

## 8. Roadmap

**CCA.io → Archivum Prime → Office → NexCor → Tower**
