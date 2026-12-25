NeoGenesix NexCor — Security and GDPR Compliance

## 1. Transport and infrastructure security

| Layer | Mechanism |
|---|---|
| Transport (federation) | mTLS + `office_id` verification — mandatory for `/api/v2/federation/*` |
| Signatures | Ed25519 (not PQC-resistant, crypto-agility is built in — see ARCHITECTURE.md) |
| Data at rest | Encryption at rest for the event store (PostgreSQL) |
| KMS | Local-first fallback for personal use — without mandatory AWS KMS/Vault |
| Access | Access audit log, basic RBAC |

## 2. GDPR

### 2.1 Storage Limitation (Art. 5(1)(e))

**Fixed:** the hardcoded "7 years by default" has been removed. The retention period is defined by the Office Constitution. Operational events without personal identifiers may be retained indefinitely under the legitimate audit interest; personal data receives a mandatory, explicitly specified period.

### 2.2 Right to erasure, to be forgotten, and to data portability

A two-layer approach, aligned with the rest of the ecosystem (see the CCA.io and Archivum Prime SECURITY_GDPR.md):

- **Crypto-shredding** — the default for long-term event records: encryption with its own key; destroying the key makes the event unreadable without breaking the event stream.
- **PII vault** — direct personal identifiers are stored separately and are actually deleted (hard delete), with password confirmation.
- **Right to data portability (Art. 20):** export of all events/messages in which the person figures as a participant, in machine-readable JSON.

**Legal correctness of crypto-shredding:** it meets the "reasonably likely" standard (GDPR Recital 26) — without the key, the data is not reasonably likely to be recoverable. It is recognized by regulators as equivalent to erasure when properly implemented.

### 2.3 Federation-specific risk

Data transmitted via `/api/v2/federation/relay` may contain personal data of another Office. mTLS protects the transport, but does not guarantee that the data at the other end is processed in accordance with the GDPR — that is the responsibility of the receiving Office, documented in its own Constitution.

## 3. What is NOT accepted without reservations

The position is identical to the rest of the ecosystem: the claim that crypto-shredding allegedly does not meet the essence of GDPR erasure is legally inaccurate. DPO/ROPA are contextual requirements, not a universal MVP blocker.

## 4. Backlog

- WebSocket contract (endpoint, frame format, reconnection logic) — not yet specified.
- Federation event types (`FederationRelayed`, `FederationReceived`, etc.) — need formalization in `nexum-protocol`.
- DPIA for B2B clients — planned, not an MVP blocker.
