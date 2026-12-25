# NeoGenesix — A Modular Federation for Personal AI

**A personal operating system for AI. Autonomous. Immutable. Orchestrated.**

> **Status: docs-first / concept & specification.** This repository publishes the
> consolidated design documentation of the NeoGenesix ecosystem: five module
> documentation sets (README / PRD / Architecture / Security & GDPR /
> Integration / Use Case Scenarios each). Implementation code is not published
> yet; sections marked `[DRAFT]` or `[PLANNED]` describe intended behaviour,
> not shipped software.

---

## 1. Vision and problem

NeoGenesix turns one person — a solo entrepreneur or an independent
professional — into an operationally complete "corporation" without hiring a
single employee. The problem it solves: today, a person who actively uses AI
works with fragmented tools — separate chats, separate agents, zero memory
between sessions, zero audit of decisions. NeoGenesix turns this chaos into a
single, transparent, self-governing system with predictable behaviour and a
complete journal of decisions.

## 2. Architectural principles (shared by all five modules)

### 2.1 Cabinets, not roles
Every module is structured as an office: a Secretary (coordinator) plus
cabinets, each with its own contract (Goal / Input / Output / Skills /
Memory). The executor (Claude, GPT, a local model) is interchangeable as long
as it honours the contract. No module is implemented as "one agent with
several functions" — this is deliberately avoided at all five levels.

### 2.2 The Constitution is the owner's absolute will
Every office has its own Constitution (Level 1, the immutable foundation). No
other module, including the Tower, has the right to override what the
Constitution has already defined.

### 2.3 Local-first + federation
Every module has its own local immutable layer (where applicable) and works
fully without the Tower — that is the normal mode, not an emergency.
Federation is synchronisation and coordination on top of autonomous units,
not a centralised dependency.

### 2.4 The Tower is a notary, not a judge
The most important principle of the ecosystem: the Tower certifies,
coordinates, and escalates disputed questions to the human. The Tower
**never** overrides the Constitution, never decides on the merits in place of
the human, and has no access to the contents of other offices' encrypted
messages (zero-knowledge relay).

### 2.5 Three levels of stability
A unified model for every module: **Level 1 (Foundation)** — immutable
concepts; **Level 2 (Protocols)** — formats, schemas, connections, changing
slowly; **Level 3 (Dynamic)** — specific models, skills, tuning parameters,
changing often.

## 3. The five modules

| Module | Role | One line | Roadmap position |
|---|---|---|---|
| [**CCA.io**](modules/cca-io/README.md) | Memory foundation | Working memory that learns and forgets — Ingestion → Graph → Retrieval → Decay | 1 |
| [**Archivum Prime**](modules/archivum-prime/README.md) | Competence centre | Immutable archive, skill management, business analytics | 2 |
| [**Office**](modules/office/README.md) | Work environment | Autonomous node where agents execute contracts in cabinets | 3 |
| [**NexCor**](modules/nexcor/README.md) | Communication core | Messenger, HITL system, Trust Passport, Event Sourcing | 4 |
| [**Tower**](modules/tower/README.md) | Global orchestration | Notary of the federation — coordinates, does not rule | 5 |

**Why this order:** each next module builds on the ready infrastructure of
the previous ones, but none depends on modules later in the list for its
basic operation (the local-first principle also applies to the development
order).

Each module folder contains its full documentation set:
`README.md`, `PRD.md`, `ARCHITECTURE.md`, `SECURITY_GDPR.md`,
`INTEGRATION.md`, `USE_CASE_SCENARIOS.md`.

## 4. Shared protocol (`nexum-protocol`)

A prerequisite, not part of any single module. Seven schemas:

| Schema | Purpose | Reference source |
|---|---|---|
| `trust_passport.schema.json` | The universal currency of trust of the ecosystem | NexCor Technical Specification §5.1 |
| `message_envelope.schema.json` | Event types, `[from/to/via]` | NexCor §10.3 |
| `hitl_request.schema.json` | 4-level HITL system + office channels | NexCor §4 |
| `policy_hierarchy.md` | Constitution → (if silent) → Tower proposal confirmed via HITL | Tower Requirements Reconciliation, §0 |
| `contact_card.schema.json` | Federation peers (contact book) | Tower A-6 |
| `chronicle.schema.json` | Unified format of the Cabinet Chronicles | Archivum Prime §4.2 |
| `gdpr_delete.schema.json` / `gdpr_export.schema.json` | Crypto-shredding, PII vault, right to portability | Section 6 below |

## 5. A distinctive trust model

**Trust Passport** is the single currency of trust for the whole ecosystem:
every message, every archive record, every federation relay carries the same
schema (source, freshness, priority, QC status).

**Truth anchors (Kh/Kt/Kc)** from CCA.io feed
`trust_passport.source_confidence` when data is exported beyond a module —
the source of a decision (human / system / collective) influences the initial
trust, which is then calibrated by the source's historical accuracy
(Kt Accuracy Score).

**HITL — 4 levels**, with separated System SLA and Human Response SLA
(Notification → Approval → Intervention → Escalation), an Undo Window at
levels 2–3, and an **explicit owner choice** on three things:
`auto_trust_enabled` (the adaptive-trust switch), `l4_timeout_policy` (three
behaviour options when the human is unavailable), and the retention period
set through the Constitution questionnaire.

## 6. A distinctive security and legal position (GDPR)

One approach for all five modules, detailed in each module's
`SECURITY_GDPR.md`:

1. **Crypto-shredding** — the standard deletion mechanism for
   immutable/long-term records. Legally sound under the "reasonably likely"
   standard (GDPR Recital 26) — it does not require physical
   indestructibility, only making reasonably likely re-identification
   impossible.
2. **PII vault** — direct personal identifiers are isolated from hash-chain
   structures and support true hard-delete with password confirmation.
3. **Storage limitation is separated:** operational data without PII may be
   kept indefinitely (legitimate interest of audit); personal data receives a
   mandatory, explicitly set term through the Constitution.
4. **Right to data portability (Art. 20)** — export in a machine-readable
   format, end to end across all modules.
5. **The Tower supports crypto-shredding end to end:** a
   `PersonalDataErased` event from any module forces the Tower to clear its
   own key cache.
6. DPO/ROPA/DPIA are contextual requirements, in the backlog for B2B
   scaling, not a blocker for the personal-use MVP.

**A principle applied throughout:** no legal-compliance assessment from an
external agent is accepted into the documentation without independent
verification — and, conversely, well-founded objections (such as the
PII/operational-data separation) are accepted even when they contradict the
initial draft decision.

## 7. Branding and naming

- **Ecosystem:** NeoGenesix™ (renamed from the project's earlier working
  name because of a trademark conflict with existing companies).
- **Modules:** without any prefix — CCA.io, Archivum Prime, Office, NexCor,
  Tower.
- **Naming convention:** "NeoGenesix: [Module]" when listing modules together
  (lists, roadmaps); "NeoGenesix [Module]" when a module document describes
  it as a standalone product (README/PRD headings).
- Name protection: GitHub organisation, npm organisation, domain, common-law
  trademark (™) through real use — formal USPTO/EUIPO registration is
  deferred until scaling. [PLANNED]

## 8. End-to-end scenario: all five modules together

**Situation:** a new counterparty interacts with the "Deep Treasury" office
through the federation for the first time.

1. **CCA.io (Mini-CCA.io in Office):** the first interaction is recorded as a
   `memory_unit`, type `Kh` (a human confirmed the deal), priority P1.
2. **Office:** the "Risk Manager" cabinet executes the deal-analysis
   contract; Mini-Chronicler logs the event in real time.
3. **Archivum Prime:** the Cabinet of Chronicles receives the event from
   Mini-Chronicler and later includes it in the weekly Cabinet Chronicle;
   Skill Hunter checks whether a new tool is needed to analyse this type of
   counterparty.
4. **NexCor:** the deal message receives a Trust Passport, passes the QC
   Layer (MVP mode), and generates a level-2 HITL (Approval) for owner
   confirmation.
5. **Tower:** if the counterparty has interacted with another federation
   office before, the Tower certifies this through the federation registry
   (A-6) without revealing the content of past interactions — only the fact
   that a connection exists.
6. If a month later the counterparty files a personal-data deletion request,
   the PII vault (CCA.io / Archivum Prime / NexCor) deletes the direct
   identifiers; `archive_record`s remain immutable but no longer tied to a
   specific person; the Tower receives `PersonalDataErased` and clears its
   key cache.

**Result:** none of the five modules is redundant or duplicating — each is
responsible for its own level (memory → archive → execution → communication
→ coordination), and the Trust Passport and the Constitution bind everything
into a single, predictable system.

## 9. Release roadmap

**CCA.io → Archivum Prime → Office → NexCor → Tower**

The order is chosen by the principle of minimal dependencies: each module may
ship earlier than the one nominally "above" it in the list if it does not
depend on it for basic (autonomous) operation.

## 10. Module documentation

Each module has its own set: README, PRD, Architecture, Security & GDPR,
Integration, Use Case Scenarios. This document is the entry point explaining
how the five sets relate to one another without duplicating their content.

## License

MIT — see [LICENSE](LICENSE).
