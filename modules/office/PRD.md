PRD: NeoGenesix Office


**Status:** Final consolidated document (replaces documents 6 and 7 and the Office Reconciliation Addendum v1). Document 7 is archived as a historical artifact — do not use it.

---

## 1. Product overview

NeoGenesix Office is an autonomous intelligent node of the NeoGenesix federated ecosystem. A structured environment where AI agents work under contracts, have their own memory and a data verification system, with the option of fully autonomous operation or connection to the global federation.

## 2. Target audience

Solo entrepreneurs and independent professionals who need team-level operational infrastructure; developers building their own agent systems on top of a ready-made governance layer.

## 3. Functional requirements

### 3.1 Secretary-Border Guard
The single point of entry into the Office. Coordinates incoming requests and manages access to the local file system — only after the owner's explicit confirmation.

### 3.2 Cabinet-as-Contract
Each agent is defined by four elements: **Goal** (what it does), **Input** (what data it receives), **Output** (what it returns), **Skills** (which tools it is allowed to use). The executor (GPT, Claude, a local model) is interchangeable as long as it fulfills the contract.

### 3.3 Mini-CCA.io
A local implementation of CCA.io's 4-level memory architecture (Ingestion → Graph → Retrieval → Decay), scaled to the resources of a single Office Node. Not a separate system — the same pattern, at a smaller scale.

### 3.4 Mini-Chronicler
**Not** the full Chronicler. A thin local publisher: accepts cabinet events in real time → buffers them → publishes them in batches to Archivum Prime. No report generation or analytics of its own — that is exclusively a function of Archivum Prime.

### 3.5 QC Layer
Cross-model verification of critical conclusions before they enter the Trust Passport. **The wording is deliberately careful:** it reduces the risk of hallucinations; it does not promise their absence. The "hallucinations detected" metric in Archivum Prime reports exists because they do happen — the system is designed to catch them, not to deny their existence.

## 4. Federation

- **Autonomy:** each Office has its own Constitution (Level 1, immutable within the office).
- **Peer-to-peer diplomacy:** status `[DRAFT]`. The current version supports only Office → Tower → Office routing. Direct bilateral contracts between offices are not implemented.
- **Tower:** a protocol notary — it certifies, coordinates, and escalates. It does not make substantive decisions instead of the Office and does not override the Constitution (Tower Requirements Reconciliation, §0).

## 5. Technical requirements

Two stack profiles (Lite/Full) — see README.md. The full repository structure and security requirements are in ARCHITECTURE.md and SECURITY_GDPR.md.

## 6. Success criteria

- The Secretary correctly routes requests between cabinets and the federation.
- Mini-CCA.io stores and serves relevant context without loss of performance.
- Mini-Chronicler publishes events to Archivum Prime without delays that affect UX.
- The QC Layer detects and flags suspicious conclusions without blocking normal work.

## 7. Roadmap

**CCA.io → Archivum Prime → Office → NexCor → Tower**
